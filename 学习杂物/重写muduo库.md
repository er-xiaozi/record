## 重写muduo库

### 一、IO的阻塞 非阻塞

ssize_t recv(int sockfd, void *buf, size_t len ,int flage);

int size = recv(sockfd,buf,1024,0);

如果是阻塞状态，在数据没有就绪的时候，recv()会阻塞当前线程

如果是非阻塞状态recv() 会有返回值

size ==-1&&errno=EAGAIN    非阻塞返回

size == 0  对端关闭连接 非阻塞返回

size>0

**数据准备**：阻塞 非阻塞

阻塞：调用IO方法的线程进入阻塞状态

非阻塞：不会改变线程的状态，通过返回值判断

**数据读写**：**IO的同步和异步** 

IO同步：应用层调同步IO接口从内核接收缓冲区中取事件 （recv() ,send()）

IO异步：应用程序请求内核将数据放入buf中  （sockfd buf sigio信号） buf中的数据准备好了以后操作系统**通知**应用程序（aio_read(), aio_write()）

Node.js 基于异步非阻塞模式下的高性能服务器

在处理IO的时候，阻塞和非阻塞都是同步IO, 只有调用了特殊的API的时候才是异步IO

### 二、linux上的五种IO模型

#### 1、阻塞 blocking

等待

#### 2、非阻塞

轮询

#### 3、IO复用

进程阻塞于select/poll/epoll等待套接字变为可读

数据准备好了以后，返回可读fd, 使用read()方法，阻塞于read()

**先调用可复用的io接口，当返回fd时，再调用read()方法**

#### 4、信号驱动 signal-driven

应用程序注册sigio信号处理程序，然后进程继续执行（异步），数据准备好了以后，应用拷贝数据read()(同步)   不需要用户不断轮询检查

#### 5、异步

aio_read()  aio_write()





