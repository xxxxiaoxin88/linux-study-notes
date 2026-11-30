## Day12 早上 Ansible入门
1. Ansible：自动化运维工具，基于SSH，被控端无需安装客户端
2. inventory 主机清单：管理主机、分组，路径 /etc/ansible/hosts
3. ad-hoc：临时单行命令；command 不支持管道，shell支持管道
4. 前提：控制节点到被控节点配置SSH密钥免密
## Day12 下午 Ansible Playbook
1. Playbook 使用YAML编写，缩进为空格，后缀yml
2. hosts 指定目标主机组，tasks 放任务列表
3. apt安装软件、file管理目录、copy分发文件、service管理服务
4. --syntax-check 语法校验；--check 模拟运行，不修改机器
## Day12 晚上 Ansible变量、模板、条件
1. vars 定义变量，{{ 变量名 }} 调用变量
2. template模块加载jinja2模板，支持填充变量
3. gather_facts=true 收集被控主机系统信息
4. when 条件判断，满足条件才执行任务
5. 综合剧本：变量+模板+条件，实现可复用自动化部署
