1.时光穿梭
创建仓库（repository）
mkdir leangit
初始化仓库（把这个目录变成Git可以管理的仓库）

创建文件
vi test.txt
添加文件（把文件修改添加到暂存区）
git add test.txt
git status（查看仓库状态）

状态：untracked 代表该文件未被添加过


没有添加要提交的更改：说明test.txt还没有被添加，要先使用git add test.txt添加到缓存区后才能提交到本地仓库


缓存区中可以提交的更改：说明test.txt已经被提交过了，可以提交到本地仓库了



当前没有需要提交的修改，而且，工作目录是干净（working tree clean）





git diff（顾名思义就是查看difference）


git diff HEAD -- filename（查看工作区和版本库里面最新版本的区别）



git commit -m 'XXX'（把暂存区的所有内容提交到本地仓库的当前分支）

一个文件被更改，增加了一行，删除了一行

git log（查看提交到本地仓库的记录）


git log --prety=oneline//美化log展示，只展示commit id（版本号）和提交的备注

回退到过去的版本

HEAD代表当前版本（dc16054），上一个版本就是HEAD^（c53041b），上上一个版本就是HEAD^^，当然往上100个版本写100个^比较容易数不过来，所以写成HEAD~100。
回退到过去版本后，当前版本git log也会消失


回退到c53041b后又想回退到dc16054




git reflog（记录每次命令）

忘记了版本号回退到过去的版本



git chekout   -- filename 丢弃工作区的修改
git reset HEAD filename撤销暂存区的修改（unstage）
git rm（删除文件）



二.github创建远程仓库：

ssh-keygen -t rsa -C "liujinyu@shiguangjk.com"       创建ssh-key


cd /home/rong/.ssh 查看是否有id_rsa（私钥）  id_rsa.pub（公钥）两个文件

github平台增加SSH Key(公钥)

github创建远程仓库并初始化

初始化仓库后会自动创建README.md文件




关联远程仓库
git remote add origin git@github.com:cherry-github/learngit.git
拉取远程仓库代码
 git clone git@github.com:cherry-github/gittest.git

创建+切换分支

git checkout -b dev或者git switch -c dev



 git branch 列出本地仓库所有分支 当前分支以*标注


git merge 用于合并指定分支到当前分支
git merge dev //把dev分支的工作成果合并到master分支上 注意到上面的Fast-forward信息，Git告诉我们，这次合并是“快进模式”，也就是直接把master指向dev的当前提交，所以合并速度非常快


删除分支
git branch -d dev

解决冲突


保留你想要的内容，保存->add->commit

git log --pretty=oneline --graph   分支合并图


git remote add origin git@server-name:path/repo-name.git  本地内容推送到远程

我们第一次推送master分支时，加上了-u参数，Git不但会把本地的master分支内容推送的远程新的master分支，还会把本地的master分支和远程的master分支关联起来，在以后的推送或者拉取时就可以简化命令。




git stash     将所有未提交的修改（工作区和暂存区）保存至堆栈中，用于后续恢复当前工作目录。
git stash list        显示Git栈内的所有备份，可以利用这个列表来决定从那个地方恢复。
git stash pop      从Git栈中读取最近一次保存的内容，恢复工作区的相关内容，恢复的同时把stash内容也删了
git stash clear     清空Git栈
git stash show    查看堆栈中最新保存的stash和当前目录的差异。
git stash apply    从Git栈中读取最近一次保存的内容，恢复工作区的相关内容，stash内容并不删除
git stash drop   删除statsh内容

三.个性化设置


git config --global color.ui true git显示颜色


git config --global alias.st status  设置别名：git st=git status

配置Git的时候，加上--global是针对当前用户起作用的，如果不加，那只针对当前的仓库起作用。

配置文件放哪了？

每个仓库的Git配置文件都放在.git/config文件中

用户git配置在主目录下的 .gitconfig



