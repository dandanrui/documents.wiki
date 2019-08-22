co = checkout // 切换分支，或去到特定的commit

ss = status

cm = commit -m

br = branch

bm = branch -m  // 修改当前分支的名称

bd = branch -D  // 删除某个分支

cb = checkout -b    // 新建一个和当前分支一样的分支，并切换过去

df = diff

ls = log --stat // 查看每次提交修改了哪些文件， git ls -n， 只看最近的n次提交

lp = log -p // 查看每次提交修改了那些行,git lp -n， 只看最近n次提交

plo = pull origin

pho = push origin
 ———————————————— 
git 别名的配置:
配置 GIt 别名是使用 git config --global alias 命令来配置，比如 我想用 st 代表 status，name我们可以这样设置。
git config --global alias.st status
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.st status
git config --global alias.pl  pull --rebase
git config --global alias.lg "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %C(bold blue)%s%Creset %Cgreen(%cr) <%an>%Creset' --abbrev-commit --date=relative"
git config --global alias.lga "log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %C(bold blue)%s%Creset %Cgreen(%cr) <%an>%Creset' --abbrev-commit --date=relative --author xujun"
git config --global alias.last "log -1"
 ———————————————— 
因此在配置别名的时候，如果指定 --system ，将会对所有的用户生效。
指定 --global 的时候，会对当前用户生效。 没有指定 --system 或者 --global 的时候，只在当前仓库生效