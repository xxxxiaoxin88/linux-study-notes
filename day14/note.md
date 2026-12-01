## Day14 早上 Ansible 清单与变量
1. inventory 主机清单，支持分组、子组，可直接在清单定义变量
2. host_vars：单主机专属变量；group_vars：组内共享变量
3. 变量优先级：host_vars > 清单主机变量 > group_vars > defaults
4. 魔法变量：inventory_hostname、group_names、hostvars、groups
5. 静态清单：固定IP；动态清单：脚本实时获取主机，适合云环境
## Day14 下午 Ansible 过滤器、循环、lookup
1. Jinja2过滤器：| 管道调用，常用 upper、lower、default、split、unique、to_json
2. loop 是新版推荐循环，替代旧的 with_items；loop_control 可以拿到下标
3. lookup插件：在控制本机读取文件、环境变量，不会去远端主机读取
4. jinja2模板支持 {% for %} {% if %} 循环和判断，用来动态生成配置文件
