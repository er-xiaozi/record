## SPDK学习

### 1. 挂载硬盘

1. 查看硬盘信息

   ```
   lsblk
   ```

2. (可选）对新硬盘进行分区

   ```
   sudo fdisk /dev/nvme0n1
   ```

3. 格式化硬盘（如果未格式化）创建文件系统

   ```
   sudo mkfs.ext4 /dev/nvme0n1
   ```

4. 创建挂载点并挂载硬盘

   **挂载硬盘分区到该目录**假设你要挂载的分区是 `/dev/sdb1`，挂载到 `/mnt/mydisk`：

   ```
   sudo mount /dev/sdb1 /mnt/mydisk
   ```

5. **验证是否挂载成功**

   ```
   df -h
   ```

### 2. SPDK安装



### 3. SPDK操作





