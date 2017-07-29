## Git开发分支约定
[[/images/gitflow.png]]
>**Master分支**：  
用于版本发布，每一个节点都应该是可发布版本；  
每次合并到master时，都应添加tag标签作为版本号；  
严禁从develop分支或feature分支直接合并到master分支；  
**Develop分支**：  
作为开发的主分支始终存在；  
**Release分支**：  
发布新版本前的准备分支，从develop分支创建，创建后develop的更新不再合并到此release分支中，
该分枝只进行bug修复和文档修改，待版本稳定后，将该分支合并到master和develop分支，并删除该分支；  
**Feature分支**：  
功能开发分支，从develop分支创建，主要是在本地开发使用的分支，开发周期不宜过长，应尽早处理与服务器的冲突；  
功能完成后，合并到develop分支，并删除该分支；  
**Hotfix分支**：  
生产环境紧急bug修复分支，从master分支创建，完成bug修改后，合并到master和develop分支，并删除该分支；  
  
##克隆远程仓库-命令模式
0. 在[github.com](http://github.com/it-hengdao/cultivation)上fork此库  
1. 从服务器上克隆项目到本地  
  `git clone git@github.com:yourAccount/cultivation.git`
 
2. 此时本地只能看到master分支，还需要创建远程分支到本地  
  `git checkout -b develop origin/develop`  
3. 本地完成开发后，将本地修改推送到远程服务器  
  `git push origin develop`  
  如果有冲突，需要先将服务器内容拉到本地  
  `git pull`  
  如果当前分支没有关联到远程分支，需要先关联  
  `git branch --set-upstream develop origin/develop`  
  `git pull`  
**补充：**
  需要从it-hengdao拉取最新更新时，首先在本地关联远程库  
  `git remote add it-hengdao git@github.com:it-hengdao/cultivation.git`  
  从it-hengdao的develop分支拉取更新  
  `git fetch it-hengdao develop:tempBranch`  
  查看两个库间的差异  
  `git diff tempBranch`  
  合并分支  
  `git merge tempBranch`  
  删除临时分支  
  `git branch -d tempBranch`  
4. 分支合并，需要添加--no-ff参数，便于以后查看历史分支情况  
  `git checkout develop`  #切换到develop分支  
  `git merge --no-ff -m 'comment' feature`  #将feature分支合并到develop分支  
5. 版本发布前，需要给master分支添加标签  
  `git tag v0.1`  
（如果第一个任务的代码已完成push，但是依然在进行code review，有再进行多次修改的可能，而你已经开始进行下一个任务，为避免代码修改和书写的混淆，你需要拉出一条分支来进行新任务）

## Idea中环境配置
打开IDEA，点击configure配置->settings->Maven，修改Maven home directory和User setting file为自己的apache-maven安装目录，如图所示：

[[/images/idea-configuration.png]]

打开自己的setting文件，选择用Notepad++编辑，在mirrors中间插入代码段

```
<mirror>
      <id>nexus</id>
      <mirrorOf>*</mirrorOf>
      <url>http://www.balancerprovider.com/nexus/content/groups/public</url>
</mirror>
```

如图所示：

[[/images/mirror-correct.png]]

同时，将<localRepository>/path/to/local/repo</localRepository>代码段拷贝并放于注释之外，并将/path/to/local/repo的路径改为settings->Maven中的Local repository中的路径，修改后如图所示：

[[/images/localrepository-correct.png]]

打开fie->project structure->project SDK 将jdk路径读入，如图所示：

[[/images/idea-jdk-configuration.png]]

## Idea中设置使用github
### idea设置
打开Settings界面，在Git设置页面中配置git.exe文件路径  
[[/images/idea-settings-git.png]]  
打开Settings界面，在Github设置页面中配置github.com的用户名和密码  
[[/images/idea-settings-github.png]]  
### 克隆远程库到本地
VCS->Checkout from version control->GitHub，在打开页面中设置URL为https://github.com/wjbsh/cultivation.git，
或者你账户fork的库，设置好路径、名称，点击“Clone”  
[[/images/idea-checkout-github.png]]  
当前操作结果等效于命令模式中的操作1，当前工程中也只有master分支  
### 克隆develop分支  
VCS->Git->Branches...，打开页面如下图，选择origin/develop->Checkout as new local branch  
[[/images/idea-git-branches.png]]  
当前操作结果等效于命令模式中的操作2  
idea中的操作与git命令模式一致，其他操作请自行脑补！(￣▽￣)
## wiki中本地图片的上传
1、克隆远程库到本地：

`$  git clone git@github.com:it-hengdao/cultivation.wiki.git`

2、在本地cultivation.wiki\img目录下添加新的图片文件  
3、将git的工作目录调整到cultivation.wiki下  
4、将images添加到工作空间

`$ git add images`

5、提交到远程库

`$ git commit -m "update picture"`

`$ git pull origin master`

6、在wiki中通过相对路径来访问已经上传的图片

##相关资源
Git入门教程：  
[廖雪峰-Git教程](http://www.liaoxuefeng.com/wiki/0013739516305929606dd18361248578c67b8067c8c017b000)  
[git - 简明指南](http://rogerdudler.github.io/git-guide/index.zh.html)  