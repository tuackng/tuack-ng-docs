---
title: FAQ
description: Tuack-NG 使用时的常见问题。
---

本章记录了一些用户可能遇到的常见问题与解决方法。欢迎为这个页面做贡献。

## 收到错误“配置文件版本过低，可能是 Tuack 的配置文件。请迁移到 Tuack-NG 配置文件格式再使用。”？

- 您可能错误地修改了配置文件的 `version` 字段到 `2` 以下。Tuack-NG 为了防止误加载 Tuack 的配置文件会提前失败。请您纠正这个错误。
- 您可能尝试使用 Tuack-NG 加载 Tuack 的配置文件。您必须迁移后才能使用。关于自动迁移的进一步指引，参见 [从 Tuack 迁移](../special/migrate-tuack/overview)。

## 生成数据时“标程未生成输出”/测试时标程没有输出？

- 检查您的标程是否使用了文件 IO。除非您显式在比赛/比赛日层级关闭了文件 IO，否则在生成数据和测试时默认开启文件 IO。
  详见：[测试配置 - 文件 IO](../test/config#文件-io)
- 检查您的标程中的文件 IO 是否写错了目标文件。

## 我想关掉文件读写，使用标准输入输出？

见 [工程配置文件](../project/config) 下的 `file-io` 相关配置。

## 我想配置 Special Judge？

见 [测试配置 - SPJ](../test/config#spj)。

## 我可以不使用 Special Judge 吗？

可以，见 [测试配置 - SPJ](../test/config#spj)，移除 `checker` 字段，或设为 `null` 即可。

事实上，使用 [`gen problem`](../gen/overview#gen-problem) 生成的默认工程就没开 SPJ。

在不使用 Special Judge 的情况下，会使用 Tuack-NG 自带的 Checker。该 Checker 和 CCF 赛事的默认配置一致（全文比较（过滤行末空格及文末换行））
