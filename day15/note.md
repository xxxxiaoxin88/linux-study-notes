## Day15 早上 Git 分支与合并
1. git branch 查看分支；git checkout -b xxx 创建并切换分支
2. git merge 合并分支，分 fast-forward 快进合并、普通合并
3. 冲突：同一文件同一位置两边都修改，需要手动编辑文件，删除冲突标记
4. 冲突解决流程：编辑文件 → git add → git commit
5. git log --oneline --graph 可视化查看分支提交记录
## Day15下午 Git标签、远程、rebase、cherry-pick
1. tag：版本标记，-a 附注标签，需要push --tags推送到远程
2. remote：管理远程仓库地址，fetch只拉不合并，pull=fetch+merge
3. rebase变基：整理提交线，公共分支禁止rebase
4. cherry-pick：单独选取某一条提交记录
## Day15晚上 Git stash、reset、.gitignore、reflog
1. git stash：临时存放未提交修改，适合临时切分支，pop取出并删除记录，apply只取出
2. git reset：版本回退
--soft：回退commit，改动留在暂存区
--mixed：默认，改动留在工作区
--hard：丢弃改动，高危，公共分支慎用
3. .gitignore：配置忽略不需要git管理的文件、目录
4. git reflog：记录HEAD所有操作，找回被reset丢失的提交
