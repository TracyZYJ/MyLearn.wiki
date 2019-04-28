# **Git的特点：**

`1`最优的存储能力

`2`非凡的性能

`3`开源的

`4`很容易做备份

`5`支持离线操作

`6`很容易定制工作流程
***
# **内容与顺序：**

Git

GitHub

GitLab（有社区版）

***

# **下载：**

Git网址：https://git-scm.com/book/zh/v2
***
# **配置user信息：**

`1`配置user.name

       $ git config --global user.name 'your_name'

`2`配置user.emal

       $ git config --global user.email 'your_email@domain.com'

`3`查看Git所有配置

       $ git config --list

`4`编辑配置文件：

       $ git config --global --edit

***

# **创建Git仓库**

## 1.两种常见方式：

`1`用Git之前已经有项目代码

       $ cd 项目代码所在的文件夹

       $ git init

`2`用Git之前还没有项目代码

       $ cd 某个文件夹

       $ git init your_project  #会在当前路径下创建和项目名称同名的文件夹

       $ cd your_project

## 2.给仓库上传文件基本命令

`1`建立跟踪文件

       $ git commit -m 'Add readme'

当新加入的文件没有提示没有被Git管控的时候要先进行

       $ git commit

敲回车后，会出现类似于vim的编辑模式，可以直接进行提交说明

`2`Git管控文件

       $ git add readme

`3`查看Git状态

       $ git status #查看Git的状态,从中可以看见该文件已经存在于暂存区

`4`查看日志：

       $ git log

`5`查看远程仓库：

       $ git remote -v

       origin	https://github.com/TracyZYJ/MyLearn.git (fetch)

       origin	https://github.com/TracyZYJ/MyLearn.git (push)

不加参数是列出已经存在的远程分支，加参数是列出详细信息，在每一个名字后面列出其远程url。

`6`添加Git已经跟踪过的文件

       $ git add -u

参数-u代表的是update，将工作空间被修改和被删除的文件添加到暂存区(不包含没有纳入Git管理的新增文件)

`7`把项目文件添加到GitHub中

       $ git push origin

`8`查看当前Git的所有分支

        $ git branch -v 

## 3.往仓库里添加文件

`1`上传文件流程

![](https://github.com/TracyZYJ/MyLearn/blob/master/images/2.png)

`2`查看Git的版本历史

（1）查看所有历史

       $ git log --all


（2）测试

       $ as飞机啊of就爱飞机啊案发后案件繁爱喝酒佛iajkefaeaejqiwejfqpe安慰法及其泡温泉票起违反敬爱为可减轻全微分急切网借款方请评委气温将俏皮可见其配偶期刊