## 外部提交 `Pull requests` 的`Commit` 格式:


第三方或者个人(包含内部人员),  提交贡献, 需要同样的遵循内部 `commit` 规范.

***注：由于gerrit的格式原因，一个pull requests仅对应一次commit, 如果你有多个commit需要提交，请创建多个pull request, 而不是放到一个pull request中***
<br>

### 标准:

```bash
title（必写, 不可为空: 简单概述标题）

Description（必写, 不可为空: 详细说明）

Log: (必写, 可为空（强烈不推荐为空）：会被内部 crp 系统所使用到，不知如何填写,就重复写一遍 title 的内容)
Bug: (可选, 可为空: 对应 bug 连接)
Issue: (可选, 可为空: 修复的 issuse 链接)
Task: (可选, 可为空: 任务链接, 外部人员无)
```

<br>

### 例子: 

 [see link](https://github.com/linuxdeepin/dtkgui/commit/de1f742edefee47963515acf63721ffb53193a8b) 

```bash
fix: Fix default display right angle

A call to `FETCH_PROPERTY("DTK/WindowRadius", windowRadius)` will return -1 by default, resulting in the right angle parameter. So the cup is fixed here.

Log:
```

<br>

> PS: 上面是一个最简单的提交示范, 注意
>
> 1. 其中空行必不可少(`标题` `详细描述`  `Log:` 之间都要有空行)
> 2. `Log:`  此行的英文首字母需大写, 且英文冒号必不可少, 后面内容可不写



若是不按照此规范提交, 会被判断为减分 -2, 从而导致无法被合并;  对于缺少的如下部分, 会由机器人自动填充.

```bash
Change-Id: I4988af2bdd0a57ae99d9c5562fe8ba6808de8700
Reviewed-on: http://gerrit.uniontech.com/c/dtkgui/+/7769
Reviewed-by: <mailman@uniontech.com>
Reviewed-by: xxx <xxx@uniontech.com>
Tested-by: <mailman@uniontech.com>
```

<br>

update: 2020-10-19