---
title: "jj 的 megamerge 章鱼合并工作流"
date: 2026-11-24T08:45:00+08:00
draft: false
description: "翻译自 Isaac Corbrey：用一个 octopus merge 把所有在做的分支合到一起，减少冲突，降低切换任务的成本"
toc: true
tocOpen: false
tags: ["jj"]
math: false
---

megamerge 是 jj 的一种工作流。
我是从 **Isaac Corbrey** 的这篇博客中了解到的。

**原文地址：[Jujutsu megamerges for fun and profit](https://isaaccorbrey.com/notes/jujutsu-megamerges-for-fun-and-profit/)。**

这篇文章介绍我对该工作流的理解，以及一些实际操作。

> 感谢 [c妹](https://github.com/Star0x00) 分享 Isaac 的帖子，让我朝 jj 糕手的方向又前进了一步。
我就说水群能学到新东西。

## 多分支场景

megamerge 只适用于多分支场景。

假设你在一个项目中同时做 3 件事：

- 开发新特性
- 修复某个 bug
- 审查某个 PR

为了区分这些工作场景，我们往往会新建 3 个分支（jj 意义上的分支，并不一定需要设置 bookmark）来各司其职。例如：

{{< ansi "log/log1.ansi" >}}

这样做的痛点有：

- 做不同的工作时，需要频繁在多个分支间切换。
- 冲突可能越积越多，直到最后合并时才不得不一次性解决。
- 一些临时工作也需要额外管理。

所以 megamerge 从另一个角度来解决这些痛点。

## 章鱼合并

我们把有 3 个或更多父提交的 merge commit 称为 octopus merge（章鱼合并）。

> 非正式称呼。

以上述 3 个分支为例，执行 `jj new k z v` 就能进行章鱼合并。
我们可以手动给合并后得到的空 change 加上“megamerge”这个描述。例如：

{{< ansi "log/log2.ansi" >}}

在这个合并过程中，可能会发生冲突。
如果合并前各个分支上已经积累了大量 change，冲突就可能更难解决。例如：

{{< ansi "log/log3.ansi" >}}

而 megamerge 的核心思想，**应该**就是利用 octopus merge 将多个独立工作分支的 tip 汇集到一个共同的 merge change 中，并始终在这个 megamerge 上方的 working copy 中进行开发。

当产生新的修改时，再根据修改所属的任务，将其整理回对应的工作分支。这样既能在一个统一的工作环境中协同开发，又能保持各个任务的提交历史相互独立。

> 为什么要加“应该”呢？因为这是我的个人观点。:)

## megamerge

假设我们已经知道接下来要开发新特性、修 bug 和审查 PR。
还是上面 3 个分支的例子。

趁着还没动手，我们可以先创建一个章鱼合并的 change，写好描述，暂时不改动任何文件。例如：

{{< ansi "log/log4.ansi" >}}

然后我们只需要在 megamerge change 之后，也就是当前名为 `zw` 的 change 上做我们的修改。

假设我先修 bug，修到一半，想把目前的修改合并到 `v` 这个 change 中。
这时只需要执行 `jj squash -t v`。

{{< ansi "log/log5.ansi" >}}

接着，我又开发了一部分新特性，想把这些修改合并到 `k` 这个 change 中。
同样，执行 `jj squash -t k`。

{{< ansi "log/log6.ansi" >}}

冲突了！很合理。

megamerge 工作流不会消除冲突，但能让你及时发现冲突，不必等到最后合并各个分支时再一次性解决。
趁着还记得刚刚改了什么，解决这些小冲突就容易多了。

> 当然，只要你愿意，也可以不管，在 jj 中，冲突是一等公民。
> 你完全可以把它晾在一边，心情好的时候再解决。:)

解决一下，恢复正常，又可以愉快地开发了。

{{< ansi "log/log7.ansi" >}}

接下来再做一点审查 PR 的工作。完成后执行 `jj squash -t z`。

{{< ansi "log/log8.ansi" >}}

至此，3 条分支上的工作都有了进展。回顾一下：

- 我们没有频繁地切换 change 或分支。
- 每次改动引起的冲突都能及时发现，解决起来也更容易。

**megamerge 的基本理念已经实现。**

## 额外操作

一条分支上可以有多个 change。想给某条分支添加新的 change 也很简单。

和之前一样，我们依然在当前 working copy 上完成任务（例如我们开发了新特性 2）。

{{< ansi "log/log9.ansi" >}}

现在要做的就是把 `w` 这个 change 插入 `k` 和 `x` 之间，让它成为新特性分支上的第 2 个 change。

只需要执行 `jj rebase -r w -B x -A k`。其中 `-B` 表示在指定的 change 之前，`-A` 表示在指定的 change 之后。

{{< ansi "log/log10.ansi" >}}

更多的新特性呢？

{{< ansi "log/log11.ansi" >}}

只消执行 `jj rebase -r n::y -B x -A w`。

{{< ansi "log/log12.ansi" >}}

如果我有一些临时任务，想开启一个新的分支呢？

{{< ansi "log/log13.ansi" >}}

只消执行 `jj rebase -r n -B x -A lw`。

{{< ansi "log/log14.ansi" >}}

## 自定义命令

为了方便新建分支，Isaac 定义了几个实用的命令，省得每次都手敲一大串参数：

- `jj stack`：将指定的 change 或提交栈 rebase 到 trunk 与 megamerge 之间，使其纳入 megamerge 的集成环境。
- `jj stage`：自动选取 megamerge 上方的所有非空 change，并将它们纳入 megamerge。
- `jj restack`：将所有相关的可修改提交重新 rebase 到最新的 trunk 上，同时简化冗余的 parent 关系。

在你的 jj 配置文件中加入：

```toml
[revset-aliases]
"closest_merge(to)" = "heads(::to & merges())"

[aliases]
# `jj stack <revset>` to include specific revs
stack = ["rebase", "--after", "trunk()", "--before", "closest_merge(@)", "--revision"]

# `jj stage` to include the whole stack after the megamerge
stage = ["stack", "closest_merge(@)+:: ~ empty()"]

# `jj restack` to rebase your changes onto `trunk()`
restack = ["rebase", "--onto", "trunk()", "--source", "roots(trunk()..) & mutable()", "--simplify-parents"]
```

### 自定义函数 `closest_merge`

```toml
[revset-aliases]
"closest_merge(to)" = "heads(::to & merges())"
```

定义一个名为 `closest_merge` 的 revset 函数，接收一个参数 `to`。

- `::to` 选择 `to` 及其所有祖先。
- `merges()` 选择所有具有多个 parent 的 merge commits。
- `&` 取交集。
- `heads()` 从结果中选出没有其他结果作为后代的提交。

总结：找到指定 change 的祖先中最近的 merge commit，通常就是 megamerge。

### stack

```toml
stack = [
    "rebase",
    "--after", "trunk()",
    "--before", "closest_merge(@)",
    "--revision"
]
```

- `--revision` 指定需要 rebase 的 change
- `--after trunk()` 将其放在 trunk 之后
- `--before closest_merge(@)` 将其放在 megamerge 之前

总结：将指定的 change 或提交栈重新安排到 trunk 与 megamerge 之间，使其成为 megamerge 的组成部分。

### stage

```toml
stage = [
    "stack",
    "closest_merge(@)+:: ~ empty()"
]
```

- `closest_merge(@)+` 找到当前 megamerge 的子提交
- `::` 选择这些子提交及其所有后代
- `~ empty()` 排除空提交

总结：选取 megamerge 上方的所有非空提交，然后将它们重新安排到 trunk 与 megamerge 之间。

### restack

```toml
restack = [
    "rebase",
    "--onto", "trunk()",
    "--source", "roots(trunk()..) & mutable()",
    "--simplify-parents"
]
```

- `--onto trunk()` 指定新的 rebase 基底为 trunk，也就是最新的主分支。
- `trunk()..` 选择不属于 trunk 及其祖先链的提交。
- `roots()` 从这些提交中选出最靠近 trunk 的根提交。
- `mutable()` 只保留允许修改的提交。
- `--simplify-parents` 简化 rebase 后的 parent 关系，去除冗余的 parent，避免提交图中保留不必要的依赖关系。

总结：将自己的可修改提交栈重新 rebase 到最新的 trunk 上，并简化 parent 关系。
