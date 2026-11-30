# 整体结构

Swarm Classic 通过命令行启动集群管理器。[cli/manage.go](../cli/manage_go.md) 的笔记摘录了 `manage` 命令的实现，[cli/flags.go](../cli/flags_go.md) 列出命令参数。

按调用职责查阅目录时，可从 [API](../api/README.md)、[集群](../cluster/README.md)、[节点发现](../discovery/README.md) 和[调度](../scheduler/README.md)进入。各目录下的文件索引见[章节目录](../SUMMARY.md)。
