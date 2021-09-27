## 网络
| 编号 |  探针 |  功能 | 备注 |
|------|-------|-------|------|
|1|kretprobe:inet_csk_accept|追踪TCP套接字accept()操作||
|2|kprobe:tcp_connect|追踪所有的TCP连接操作||
|3|kprobe:tcp_drop|追踪TCP丢包详情||
|4|kprobe:tcp_set_state|追踪TCP连接生命周期详情||
|5|kprobe:tcp_retransmit_skb|追踪TCP重传||
|6|kprobe:tcp_v4_syn_recv_sock </br> kprobe:tcp_v6_syn_recv_sock|以柱状图的形式显示TCP SYN backlog||


## 系统
| 编号 |  探针 |  功能 | 备注 |
|------|-------|-------|------|
|1|uretprobe:/bin/bash:readline|打印从所有运行shell输入的bash命令||
|2|tracepoint:syscalls:sys_enter_execve|追踪通过exec()系统调用产生新进程||
|3|tracepoint:syscalls:sys_enter_kill </br> tracepoint:syscalls:sys_exit_kill|追踪kill()系统调用||
|4|tracepoint:syscalls:sys_enter_nanosleep|跟踪应用程序通过nanosleep(2)系统调用休眠||
|5|tracepoint:syscalls:sys_enter_open </br> tracepoint:syscalls:sys_enter_openat </br> tracepoint:syscalls:sys_exit_open </br> tracepoint:syscalls:sys_exit_openat|追踪全系统范围内的open()系统调用，并打印详细信息||
|6|tracepoint:sched:sched_process_fork|追踪新进程产生速率||
|7|tracepoint:syscalls:sys_enter_statfs </br> tracepoint:syscalls:sys_enter_statx </br> tracepoint:syscalls:sys_enter_newstat </br> tracepoint:syscalls:sys_enter_newlstat </br> tracepoint:syscalls:sys_exit_statfs </br> tracepoint:syscalls:sys_exit_statx </br> tracepoint:syscalls:sys_exit_newstat </br> tracepoint:syscalls:sys_exit_newlstat|追踪系统范围内的不同stat()系统调用||
|8|kprobe:swap_readpage|按进程计算交换次数，以显示哪个进程受到交换的影响||
|9|tracepoint:syscalls:sys_enter_sync </br> tracepoint:syscalls:sys_enter_syncfs </br> tracepoint:syscalls:sys_enter_fsync </br> tracepoint:syscalls:sys_enter_fdatasync </br> tracepoint:syscalls:sys_enter_sync_file_range </br> tracepoint:syscalls:sys_enter_msync|追踪sync相关的各种系统调用||
|10|tracepoint:raw_syscalls:sys_enter|对系统调用进行追踪计数，并打印前10个系统调用id和前10个生成系统调用的进程名的摘要||
|11|uprobe:/lib/x86_64-linux-gnu/libpthread.so.0:pthread_create|追踪新线程||
|12|kprobe:xfs_file_read_iter </br> kprobe:xfs_file_write_iter </br> kprobe:xfs_file_open </br> kprobe:xfs_file_fsync </br> kretprobe:xfs_file_read_iter </br> kretprobe:xfs_file_write_iter </br> kretprobe:xfs_file_open </br> kretprobe:xfs_file_fsync </br> |追踪XFS的读、写、打开和fsync，并将它们的延迟汇总为一个2次方直方图||

## 安全
| 编号 |  探针 |  功能 | 备注 |
|------|-------|-------|------|
|1|kprobe:cap_capable|追踪capabilitiy的使用||
|2|kprobe:oom_kill_process|追踪OOM killer||
|3|tracepoint:syscalls:sys_enter_setuid </br> tracepoint:syscalls:sys_enter_setfsuid </br> tracepoint:syscalls:sys_enter_setresuid </br> tracepoint:syscalls:sys_exit_setuid </br> tracepoint:syscalls:sys_exit_setfsuid </br> tracepoint:syscalls:sys_exit_setresuid|跟踪通过setuid系统调用实现特权升级||