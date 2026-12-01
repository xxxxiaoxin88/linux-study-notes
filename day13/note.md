## Day13 早上 Ansible循环、handlers、roles
1. with_items 循环，item接收列表元素，批量执行任务
2. handlers触发器：只有任务发生变更(changed)才执行，notify触发
3. roles：标准化目录拆分剧本，实现任务复用
4. roles目录：tasks、handlers、vars、templates、files、defaults
## Day13 下午 Ansible Role
1. Role 是 ansible 代码复用的标准目录结构，用来拆分任务、模板、变量、触发器
2. 目录：defaults、vars、tasks、handlers、templates、files、meta
3. 变量优先级：vars > defaults
4. ansible-galaxy 是公共角色仓库，可以直接下载别人写好的角色
5. 调用方式：playbook 里 roles: 列表引入角色
## Day13 晚上 Ansible 高级语法
1. tags：给任务打标签，可以选择性执行部分任务，--tags、--skip-tags
2. block / rescue / always：异常捕获，block主逻辑，rescue捕获错误，always必然执行
3. until / wait_for：轮询等待服务、端口就绪，适合服务启动后等待
4. delegate_to：委托到指定主机执行任务，常用 delegate_to: localhost 在控制机本地操作
