## Day17早上 系统监控sar、iostat、vmstat
1. sysstat包提供这三个工具，apt install sysstat -y
2. vmstat：全局监控，r就绪队列、si/so内存交换、bi/bo磁盘块读写
3. iostat -x：磁盘IO，await是IO等待时间，%util磁盘繁忙度
4. sar：支持CPU、内存、磁盘、网络，可保存历史监控日志
5. 排查思路：vmstat先定位大类瓶颈，iostat深挖磁盘，sar回看历史
## Day17下午 ss、netstat、tcpdump网络排查
1. ss：现代连接查看工具，替代netstat，-antp查看tcp+进程
2. 连接状态：LISTEN监听、ESTABLISHED通信中、TIME-WAIT等待回收
3. tcpdump抓包：-i指定网卡，port过滤端口，-w保存pcap包文件
4. -nn 不解析域名和端口，抓包输出更快；pcap文件可用wireshark打开分析
5. 配套：ip route路由、nslookup DNS、traceroute路由追踪
## Day17晚上 服务器综合故障排查
1. 排查流程：负载 → CPU → 内存 → 磁盘空间 → inode → 磁盘IO → 网络 → 日志
2. 负载高不一定是CPU瓶颈，有可能是IO阻塞、内存swap导致等待
3. dmesg 查看内核报错，syslog查看系统日志
4. 工具组合：vmstat快速定位大类，iostat查IO，ss查连接，tcpdump抓包
