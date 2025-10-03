## # Git学习笔记

***

##  Git

### 第一部分:啥是git

* _Git概述_

1.Git是分布式的版本控制系统，工作时不需考虑网络问题

2.免费开源，速度快，功能强大

* _安装_

官网下载安装完成后，在bash中输入git -v验证

    * _使用方式_

命令行，图像化界面（GUI），IDE插件/扩展

### 第二部分：具体操作

##### 1,配置邮箱和用户名

##### 2.创建仓库

* 方法一：本地

mkdir learn-git

cd learn-git------创建根目录,进入目录

git init (名称）------创建仓库

ls----查看根目录下是否具有叫.git的目录

ls -a----显示所有文件（隐藏文件）

cd .git-----进入.git

ls -al----列出文件

***

* 远程克隆

git clone (仓库地址)

***

##### 3.工作区域和文件状态（5#）

本地数据分为：工作区（.git），暂存区，本地仓库

git add :工作到暂存

git commit :暂存到本地

git文件：未跟踪，未修改，已修改，已暂存，已提交

![git文件]<a href="https://imgse.com/i/pVWO6ld"><img src="https://s21.ax1x.com/2025/09/14/pVWO6ld.jpg" alt="pVWO6ld.jpg" border="0" />



## 补充一些命令

## [![pVhlTAI.png](https://s21.ax1x.com/2025/09/17/pVhlTAI.png)  ](https://imgse.com/i/pVhlTAI))

##### 4.添加和提交文件

git add*.文件类型-------批量添加

git add .-------把当前文件夹下的所有文件都添加到暂存区里

git log--------查看提交记录

git status-------查看仓库状态

git commit------提交到仓库（手动）或者在后面打 -m

第一行是提交信息

这里千万注意，要在ESC推出插入模式，返回命令行模式后，手动打出冒号，才能进入视频中的底行模式

：wq退出

##### 5.git reset回退版本

撤销修改内容

有三种模式

* git reset --soft:回退到上一版本，保留工作区，暂存区内容
* git reset --hard:回退到某一版本，丢弃工作区，暂存区内容
* git reset --mixed:回退到某一版本，丢弃工作区，保留暂存区内容（默认）

-rf：强行迭代的意思

##### 6.使用git diff查看差异

 默认是比较工作区和暂存区的差异

* vi (filename):打开或新建文件，并将光标置于第一行，注意git bush需要先按i进入插入模式，插入后按ESC退出，最后按：wq保存退出

git diff HEAD比较工作区与版本库

git diff --cached

git diff --staged  比较暂存区与版本库 

git diff 后加上两个版本的提交id就能比较两个版本之间的差异

* HEAD:指向当前分支的最新提交节点

可以用提交ID和HEAD比较

比较当前版本和上一版本：git diff HEAD~  HEAD

HEAD~:表示当前版本（用^也可以）

~之后加具体数字表示HEAD之前的具体版本

git diff HEAD~  HEAD之后也可以加具体的文件名，此时仅比较该文件的差异

git diff 分支名  分支名     ：比较分支间的差异

##### 7.使用rm命令 （Linux）

windows直接拖到回收站

##### 8.用.gitigonre忽略文件（不必放在版本库中的文件）

--cached:暂存区

* .gitignore文件的匹配规则

  

###### 1.空行或者以#开头的行会被git忽略，一般空行用于可读性的分隔，#一般用作注释

###### 2.用标准的Blob模式匹配，例如：

“*”  统配任意字符

“？” 匹配单个字符

"[]"表示匹配列表中的单个字符，eg[abc]:a/b/c

###### 3."**"表示匹配任意的中间目录     ##加上就是目录下所有子目录

###### 4.[]可以使用短中线链接

###### 5."!"表示取反

一般形式  filename/*.类型

* github上有忽略各种格式文件的模板

##### 7.远程仓库（终于刷到了awa）

ssh密钥生成：ssh-keygen -t rsa -b 4096

-t:指定协议

-b:生成的文件大小

___

若之前配置过ssh密钥

则需要输入一个新的文件名，h回车后输入密码

test：私钥文件·

test.pub：公钥文件

打开test.pub后复制内容回到Github

点击settings

add ssh这里添加密钥

***

git clone 地址------远程克隆仓库

##### 8.关联本地仓库和远程仓库

命令：git pull-----remote到local

​		    git push

















