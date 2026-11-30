## Day11 早上 Linux安全加固基础
1. SSH加固：禁止root登录、关闭密码登录，优先密钥认证；修改默认端口可选
2. 账号安全：锁定闲置账号，管控sudo权限
3. 防火墙遵循最小放行原则，不需要的端口一律关闭
4. fail2ban 用来拦截ssh暴力破解，保护服务器
## Day11 下午 LAMP 环境搭建
1. LAMP：Linux + Apache + MySQL + PHP，动态网站环境
2. Apache 适合传统动态站点；Nginx 高并发、反向代理更强
3. 常用命令：a2ensite 启用站点，a2dissite 关闭站点
4. 站点目录 /var/www/html，测试 phpinfo 验证 php 环境正常
## Day11 晚上 LAMP虚拟主机与权限
1. Apache 虚拟主机放在 sites-available，a2ensite 启用、a2dissite 停用
2. Apache 运行用户 www-data，网站目录归属这个用户，权限推荐目录755、文件644
3. AllowOverride All 开启 .htaccess 支持，是 Apache 特色
4. 对比：Nginx 无 .htaccess，规则直接写配置文件
