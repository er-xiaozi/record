`epoll`实现。

在原有的项目中，`tcp_server_entry`是一个典型的**“一个线程处理一个连接”**的模型（通过`naccept`阻塞，然后进入内层循环处理单个`connfd`）。这种模型的缺点是无法高效地同时处理大量并发连接。

新加入的`epoll`机制，就是为了解决这个问题，将服务器模型升级为**I/O多路复用**模型，实现**“一个线程（或少量线程）处理大量连接”**，这在高性能网络服务器中是标准做法。

这套`epoll`实现模仿了Linux内核的`epoll`接口（`epoll_create`, `epoll_ctl`, `epoll_wait`），但在用户态协议栈的上下文中实现。

---

### 1. 核心数据结构

`epoll`的核心是`struct eventpoll`，它管理着所有被监控的socket。

```c
struct eventpoll {
	int fd;
	ep_rb_tree rbr;	// 红黑树，用于快速查找socket
	int rbcnt;
	
	LIST_HEAD( ,epitem) rdlist;	// 就绪链表，存放已就绪的socket
	int rdnum;

	int waiting; // 标记是否有线程在epoll_wait上等待

	// 用于线程同步的锁和条件变量
	pthread_mutex_t mtx;     // 用于保护红黑树
	pthread_spinlock_t lock; // 用于保护就绪链表 (自旋锁，适用短时临界区)
	pthread_cond_t cond;     // 用于阻塞和唤醒epoll_wait
	pthread_mutex_t cdmtx;   // 与cond配合使用的互斥锁
};
```
*   **红黑树 (`rbr`)**: 存放了所有通过`epoll_ctl`添加进来的socket（由`struct epitem`表示）。使用红黑树的目的是为了能通过socket描述符`sockfd`进行高效的查找、添加和删除（时间复杂度O(logN)）。
*   **就绪链表 (`rdlist`)**: 这是性能的关键。当某个socket上有事件发生时（比如收到了新数据），它会被从红黑树中找到，并**加入到这个链表中**。`epoll_wait`函数实际上就是从这个链表里取元素，而不是去遍历所有的socket。

---

### 2. epoll API 的用户态实现

*   **`epoll_create(size)`**:
    *   创建一个`eventpoll`实例。
    *   初始化里面的红黑树、就绪链表以及各种锁和条件变量。
    *   它本身也会占用一个文件描述符`epfd`，并将其与创建的`eventpoll`结构体关联起来。

*   **`epoll_ctl(epid, op, sockid, ev)`**:
    *   `op`可以是`EPOLL_CTL_ADD`, `EPOLL_CTL_DEL`, `EPOLL_CTL_MOD`。
    *   **ADD**: 创建一个新的`epitem`，包含`sockid`和我们感兴趣的事件`ev`，然后将其插入到`eventpoll`的红黑树中。
    *   **DEL**: 从红黑树中找到并移除对应的`epitem`。
    *   **MOD**: 找到`epitem`并修改其关注的事件。

*   **`epoll_wait(epfd, events, maxevents, timeout)`**:
    *   这是I/O多路复用的核心。
    *   **检查就绪链表**: 它首先检查`ep->rdlist`是否为空。
    *   **阻塞等待**: 如果链表为空，意味着当前没有就绪的socket。这时，它会调用`pthread_cond_wait`或`pthread_cond_timedwait`使当前线程（应用线程）进入睡眠，等待事件发生。
    *   **被唤醒**: 当有事件发生时，协议栈的某个地方会调用`pthread_cond_signal`来唤醒它。
    *   **拷贝就绪事件**: 线程被唤醒后，它会遍历`rdlist`，将就绪的`epitem`中的事件信息拷贝到用户提供的`events`数组中，并从链表中移除这些`epitem`。
    *   **返回**: 返回就绪事件的数量。

---

### 3. Epoll 与协议栈的联动 (关键部分)

`epoll`机制本身只是一个框架，它必须和底层的协议栈紧密结合才能工作。这个结合点就是`epoll_event_callback`函数。

**思考一个问题**：`epoll_wait`是如何知道一个socket上有事件发生的呢？

答案是：**数据包处理线程 (`pkt_process`)** 在处理数据包时，会主动通知`epoll`。

我们来看代码中的修改点：

**a. 新连接建立时 (三次握手完成)**

在 `ng_tcp_handle_syn_rcvd` 函数中，当连接状态变为`ESTABLISHED`后，增加了以下代码：
```c
#if ENABLE_EPOLL
			struct ng_tcp_table *table = tcpInstance();
			epoll_event_callback(table->ep, stream->fd, EPOLLIN);
#endif
```
*   这里的`stream`是监听socket的TCB，而`stream->fd`是**监听socket的文件描述符`listenfd`**。
*   `epoll_event_callback`被调用，事件是`EPOLLIN`。
*   **作用**: 这段代码通知`epoll`实例：“监听socket `listenfd` 上有可读事件了”。在`epoll`的语境下，监听socket的“可读”事件意味着有一个新的、已完成握手的连接等待被`accept`。

**b. 收到数据时**

在 `ng_tcp_handle_established` 函数中，当收到`PSH`包（即带有应用数据）时，增加了：
```c
#if ENABLE_EPOLL
		struct ng_tcp_table *table = tcpInstance();
		epoll_event_callback(table->ep, stream->fd, EPOLLIN);
#endif
```
*   这里的`stream`是已连接socket的TCB，`stream->fd`是`connfd`。
*   **作用**: 通知`epoll`实例：“连接socket `connfd` 上有数据可读了”。

**c. 收到FIN时**

在 `ng_tcp_handle_established` 处理`FIN`包的逻辑中也增加了同样的回调。收到`FIN`也算是一种“可读”事件，应用调用`nrecv`会返回0。

---

### 4. `epoll_event_callback` 函数解析

```c
int epoll_event_callback(struct eventpoll *ep, int sockid, uint32_t event)
{
	// 1. 在红黑树中查找对应的epitem
	struct epitem tmp;
	tmp.sockfd = sockid;
	struct epitem *epi = RB_FIND(_epoll_rb_socket, &ep->rbr, &tmp);
	if (!epi) return ...;

	// 2. 如果已经在就绪链表里了，只更新事件类型，直接返回
	if (epi->rdy) {
		epi->event.events |= event;
		return 1;
	} 

	// 3. 如果不在就绪链表里，则加入
	pthread_spin_lock(&ep->lock);
	epi->rdy = 1; // 标记为已就绪
	LIST_INSERT_HEAD(&ep->rdlist, epi, rdlink); // 插入链表头
	ep->rdnum ++;
	pthread_spin_unlock(&ep->lock);

	// 4. 唤醒正在epoll_wait中睡眠的应用线程
	pthread_mutex_lock(&ep->cdmtx);
	pthread_cond_signal(&ep->cond);
	pthread_mutex_unlock(&ep->cdmtx);
	
	return 0;
}
```
这个函数是连接协议栈和`epoll`框架的桥梁。每当协议栈层面发生了一个应用层感兴趣的事件，就会调用这个函数，将对应的socket放入就绪队列，并唤醒`epoll_wait`。

---

### 5. 新的服务器工作流程 `tcp_server_entry`

```c
static int tcp_server_entry(...)  {
	// 1. 创建监听socket
	int listenfd = nsocket(...);
	nbind(listenfd, ...);
	nlisten(listenfd, ...);
	
	// 2. 创建epoll实例
	int epfd = epoll_create(1);

	// 3. 将监听socket加入epoll监控
	struct epoll_event ev;
	ev.events = EPOLLIN;
	ev.data.fd = listenfd;
	epoll_ctl(epfd, EPOLL_CTL_ADD, listenfd, &ev);

	// 4. 进入主事件循环
	while(1){
		// 阻塞等待事件发生
		int nready = epoll_wait(epfd, events, 128, -1);
		
		for(int i = 0; i < nready; i++) {
			if(listenfd == events[i].data.fd) { // 是监听socket的事件
				// 接受新连接
				int connfd = naccept(listenfd, ...);
				// 将新连接也加入epoll监控
				ev.events = EPOLLIN;
				ev.data.fd = connfd;
				epoll_ctl(epfd, EPOLL_CTL_ADD, connfd, &ev);

			} else { // 是已连接socket的事件
				int connfd = events[i].data.fd;			
				int n = nrecv(connfd, buff, ...); 
				if (n > 0) {
					nsend(connfd, buff, n, 0); // 回显数据
				} else { // n <= 0, 表示连接关闭或出错
					// 从epoll中移除，并关闭socket
					epoll_ctl(epfd, EPOLL_CTL_DEL, connfd, NULL);
					nclose(connfd);
				} 
			}
		}
	}
}
```

这个流程完全就是标准的`epoll`服务器模型：
1.  创建一个`epoll`实例。
2.  把`listenfd`放进去，只关心`EPOLLIN`事件。
3.  循环调用`epoll_wait`。
4.  如果`epoll_wait`返回的事件是`listenfd`的，就调用`naccept`处理新连接，并把新`connfd`也加到`epoll`里。
5.  如果事件是`connfd`的，就调用`nrecv`读数据，处理完后再用`nsend`写回去。
6.  如果`nrecv`返回0或-1，说明连接断开，就从`epoll`里删除并调用`nclose`关闭它。

### 总结

通过添加`epoll`机制，这个DPDK项目从一个简单的、一次只能处理一个连接的阻塞模型，**演变成了一个高性能、事件驱动的I/O多路复用服务器模型**。它通过在协议栈的关键路径（如握手成功、收到数据）上设置回调函数，实现了底层协议事件到上层`epoll`事件的通知，从而让单个应用线程能够高效地管理和响应成百上千个并发连接。这是一个质的飞跃。