Docker Swarm 源码分析
============
这份 2015 年的笔记分析独立运行的 Swarm Classic 集群管理器。[上游源码](https://github.com/docker-archive/classicswarm)已归档。下方的 V0.1 是笔记修订号，原文未注明上游提交。

从[整体结构](overview/README.md)或[章节目录](SUMMARY.md)进入。使用 Docker Engine 内置的集群功能，请参阅 [Swarm mode 文档](https://docs.docker.com/engine/swarm/)。

本书源码在 Github 上维护，欢迎参与：[https://github.com/yeasy/Docker_Swarm_code](https://github.com/yeasy/Docker_Swarm_code)。

感谢所有的 [贡献者](https://github.com/yeasy/Docker_Swarm_code/graphs/contributors)。

## 更新历史:
* V0.1: 2015-06-17
	* 完成基本结构。


## 参加步骤
* 在 GitHub 上 `fork` 到自己的仓库，如 `user/Docker_Swarm_code`，然后 `clone` 到本地，并设置用户信息。
```
$ git clone git@github.com:user/Docker_Swarm_code.git
$ cd Docker_Swarm_code
$ git config user.name "User"
$ git config user.email user@email.com
```

* 修改代码后提交，并推送到自己的仓库。
```
$ #do some change on the content
$ git commit -am "Fix issue #1: change helo to hello"
$ git push
```

* 在 GitHub 网站上提交 pull request。
* 定期使用项目仓库内容更新自己仓库内容。
```
$ git remote add upstream https://github.com/yeasy/Docker_Swarm_code
$ git fetch upstream
$ git checkout master
$ git rebase upstream/master
$ git push -f origin master
```
