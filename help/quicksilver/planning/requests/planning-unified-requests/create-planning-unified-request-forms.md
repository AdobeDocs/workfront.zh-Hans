---
title: 创建Adobe Workfront Planning统一请求Forms
description: 统一请求是Workfront Planning中的单个请求表单体验。 使用它来收集工作请求，将它们路由到正确的位置，并控制谁可以查看、共享每个请求并对其执行操作。
author: Alina
feature: Workfront Planning
role: User
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T16:16:12.330Z'
TQID: 'https://experienceleague.adobe.com/NIO9f8e9U7PgCBZ-jItYK-mo4LtyJLM-voXD8tKyTDs'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4cf202e9fcb76213cce2c7d3bc1f2db38149ac92
workflow-type: tm+mt
source-wordcount: '977'
ht-degree: 5%
---

# 创建Adobe Workfront Planning统一请求表单

<!--add to minitoc for parent folder-->
<!--add to TOC-->

<span class="preview">此页面上的信息引用了尚未公开的功能。 它仅在“预览”环境中对所有客户可用。 在发布到“预览”版之后，启用了“快速发布”的客户的生产环境中每月还会提供相同的功能。</span>

<span class="preview">有关快速发布的信息，请参阅[为您的组织启用或禁用快速发布](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>

{{planning-important-intro}}

创建请求表单，以收集请求并根据路由设置创建项目、任务或问题。 有关后台，请参阅[Adobe Workfront Planning统一请求概述](/help/quicksilver/planning/requests/planning-unified-requests/planning-unified-requests-overview.md)。

## 访问权限要求

您需要以下任一项：

- 系统管理员访问权限
- 具有创建表单权限的标准许可证（对于Planning，管理对记录类型的访问）

轻量级/团队级和自由级用户无法创建表单。

## 开始之前

- 确定表单用于哪个模块：工作流或计划。
- 决定提交的请求应创建的内容：项目、任务或问题。
- 如果表单创建任务或问题，请确定目标项目。
- 如果计划公开共享表单，请勿使用计算字段、查找、本机字段引用、连接字段或专用字段。 请参阅共享表单(#4-share-the-form)。

## &#x200B;1. 创建表单

1. 启动新的请求表单。
2. Select该模块： **工作流**&#x200B;或&#x200B;**计划**。

   您在此处选择模块，而不是对象类型。 在布线设置中选择对象类型。
3. 命名表单。

## &#x200B;2. 添加和配置字段

1. 在接收表单生成器中，向表单添加字段。 要创建新字段，请使用生成器中的字段创建选项。 新字段也会添加到自定义表单生成器的字段库中。
2. 打开每个字段的设置以进行配置，例如标签和所需状态。
3. 避免使用以下不支持的字段类型：Planning连接、汇总、单行汇总和文档。

### 添加逻辑（可选）

使用逻辑生成器在不编写表达式的情况下添加条件。

| 逻辑类型 | 如何设置 |
| --- | --- |
| 验证 | 定义条件并输入不符合条件时显示的错误消息 |
| 可编辑性 | 在满足条件时，选择&#x200B;**可编辑**&#x200B;或&#x200B;**只读** |
| 默认值 | 为字段类型提供的默认值选项中的Select |
| 格式设置 | 选择颜色状态（“负值”、“正值”、“信息性”、“注意”）和文本样式（“粗体”、“斜体”、“下划线”） |
| 显示/跳过 | 定义显示或跳过字段的条件 |

选择、日期和预输入字段支持逻辑。

## &#x200B;3. 设置对象创建和布线

1. 转到&#x200B;**对象创建和路由→设置**。
2. 在&#x200B;**操作**&#x200B;下拉列表中，选择下列选项之一。 下面的设置取决于您的选择。

### 创建单个项目

| 设置 | 注释 |
| --- | --- |
| 项目模板 | 用于创建项目的模板 |
| 自定义表单 | 要附加的自定义表单 |
| 项目所有者 | 新项目的所有者 |
| 模块选取器 | Select工作流程或计划 |

- 如果您在模块选择器中选择&#x200B;**工作流**，则可以选择设置&#x200B;**Portfolio**&#x200B;和&#x200B;**程序**。
- 如果选择&#x200B;**计划**，则必须设置&#x200B;**Workspace**、**记录类型**、**记录**&#x200B;和&#x200B;**项目连接字段**。

### 创建单个任务

| 设置 | 注释 |
| --- | --- |
| 目标项目 | 必需 |
| 被分派人 | |
| 自定义表单 | |
| 优先级 | |
| 父任务 | |

### 创建一个问题

| 设置 | 注释 |
| --- | --- |
| 目标项目 | 必需 |
| 问题类型 | |
| 被分派人 | |
| 自定义表单 | |
| 优先级 | |

> **注意：**&#x200B;在“创建单个任务”和“创建单个问题”之间切换操作会刻意保留兼容的共享字段（父项目、任务接受者、优先级），并仅清除目标对象类型无效的字段。<!--from Clint G in slack: https://workfront.slack.com/archives/C0CSDVBLXV3/p1797287893591089-->

<!--
Old, not accurate: 
Changing the **Action** clears any fields you already configured and shows only the fields for the new selection. Choose the action before you fill in the other settings.
-->

## &#x200B;4. 共享表单

决定谁可以提交表单。

- **内部共享：**&#x200B;与特定用户、团队、角色、组或公司共享。 此项始终可用。
- **公共链接（工作流表单）：**&#x200B;在“共享”对话框中打开公共链接（“具有链接的任何人”）选项，然后保存。 如果未显示公共选项，则不会为您的环境启用它。

### 修复“无法共享”或“无法保存”消息

如果表单包含外部用户无法使用的字段，则Workfront会阻止公共共享或保存。 消息将列出字段名称。

- **共享：**“不能公开共享表单，因为它包含以下对外部用户不可用的字段：{fields}。 请删除这些字段并重试。”
- **保存已公开的表单：** “您无法保存或发布该表单，因为它已公开共享，并且包含以下外部用户不可用的字段：{fields}。 请删除这些字段并重试。”

要修复此问题，请删除列出的字段，然后重新共享或保存。 仅限管理员部分内的字段计为受限制字段，即使字段本身未标记为私有。

## &#x200B;5. 设置请求权限

1. 选择提交者在其请求中收到的默认权限：
   - **视图：**&#x200B;可以查看和评论
   - **Contribute：**&#x200B;可以查看、编辑和评论
   - **管理：** Contribute允许的所有内容，以及删除
2. （可选）添加批准者。 通过表单提交的每个请求都将交给他们进行审批。

## &#x200B;6. 发布表单

1. 查看字段、逻辑、路由和共享设置。
2. 发布表单。

必须先发布，然后才能共享表单以进行提交。

## &#x200B;7. 验证表单

1. 以提交者身份打开表单并提交测试请求。
2. 确认创建了正确的项目、任务或问题。
3. 在提交的请求列表中，确认请求以预期状态出现。

## 故障排除

| 问题 | 可能的原因和修复 |
| --- | --- |
| 公共共享选项缺失 | 您的环境未启用公共共享 |
| 无法保存表单 | 该表单已公开共享，并包含外部用户无法使用的字段。 删除列出的字段 |
| 路由字段消失 | 您已更改&#x200B;**操作**。 重新配置新选择的字段 |
| 字段类型不可用 | 不支持Planning连接、汇总、单行汇总和文档 |
| 提交者找不到表单 | 轻量级/团队和免费用户只能找到与其共享的表单。 外部用户只能通过公共链接提交 |


