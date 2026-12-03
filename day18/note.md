## Day18早上 LVS四层负载均衡
1. LVS四层负载，基于IP+端口；Nginx七层，解析HTTP协议
2. 三种模式：NAT、DR（常用，响应直回）、TUN隧道跨机房
3. 调度算法：rr轮询、wrr加权轮询、wlc加权最少连接
4. ipvsadm：-A添加集群，-a加后端RS，-g DR模式，-w权重
5. 规则可以保存、加载，-C清空全部规则
## Day18下午 LVS-DR部署、ARP抑制
1. DR模式：请求走调度器，后端RS直接回包给客户端，性能最好
2. VIP同时配置在Director和所有RS，RS的VIP必须绑定lo回环网卡
3. arp_ignore=1、arp_announce=2：抑制ARP，防止VIP地址冲突
4. ipvsadm -Ln --stats 查看连接统计
5. 坑点：RS网关不用指向LVS；掩码使用255.255.255.255
## Day18晚上 Keepalived+LVS高可用
1. Keepalived基于VRRP协议，实现VIP漂移、LVS规则管理、后端健康检查
2. 主节点state MASTER priority 100；备节点BACKUP priority 90，优先级低
3. virtual_router_id 主备一致，同网段不能冲突
4. TCP_CHECK健康检测：RS端口不通自动剔除，恢复后自动加回
5. 故障切换：主keepalived停止，VIP自动飘到备调度器，实现高可用
6. RS侧ARP抑制、lo绑定VIP配置和纯LVS-DR保持不变
