前提：

- git init 命令创建本地仓库

- 会在当前目录下面产生出 .git隐藏目录，用来跟踪和管理版本库，切勿乱动

- 项目目录一般都是子目录存在，不能脱离.git目录控制的层级
- svn里面没有暂存区的概念，所以git在操作上多一步：git add


文件修改

git add

git diff

git status

git commit -m

git log

Y

N

可以对比文件做了哪些修改

可以看出哪些文件被修改
Changes not staged for commit

无日志

Y

Y

已经提交暂存区，无法diff

已经在暂存区,文件状态是modified，等待提交

N

无日志

Y

Y

Y

有日志

N

工作区是干净的

Y

Y

工作区是干净的

Y

有日志

新增文件或目录

N

untracked file or files

新文件或目录

Y

new files changes to be committed

N

注意事项：

- git commit -m : m参数是强制的，也就是说每次必须写注释才能提交成功
- （千万别Google告诉我-m可以不填，我会很生气，切记~！）

- 当要做add或者commit的时候，良好的习惯是先git status和diff下看下目前文件的状态

- 当git log时候，出现下面信息：

commit f5c918ddcc2e4e7925c240af39591222236c186e
Author: htang <hu.tang@yeepay.com>
Date:   Sun Nov 1 19:46:45 2015 +0800

- git reset —hard HEAD^: 直接回滚到上一个版本，但是git log也同样会回滚
- git reset —hard 版本号，版本号是一个SHA1散列值，如上面：f5c918........

- 滚来滚去，可能忘记自己到底想回哪个朝代，那么git reflog就是：放大招，如下：

tanghudeMacBook-Pro:demo1 htang$ git reflog
1ec8625 HEAD@{0}: commit: 添加句号
f5c918d HEAD@{1}: reset: moving to f5c918d
cc4e1c6 HEAD@{2}: reset: moving to cc4e1c69898c2f9
bf173bb HEAD@{3}: reset: moving to HEAD^
f5c918d HEAD@{4}: commit: 4行
bf173bb HEAD@{5}: commit: 插入第三行
00297af HEAD@{6}: commit: 插入第二行
cc4e1c6 HEAD@{7}: commit (initial): 初始化

- git add . 可以把当前目录的修改都提交到缓存区

- 如果想单独提交，则 git add 文件名1 文件名2 （文件名可以多个）
- git diff：同样把当前目录的修改全部对比

- 如果想单独diff，则 git diff 文件名