---
title: 使用CX Enterprise Coworker从Airtable迁移到Workfront Planning
description: 您可以使用Adobe CX Enterprise Coworker将Airtable基地移动到Adobe Workfront Planning中。 同事会读取您的客户群，建议其结构如何映射到Planning，构建匹配的工作区，并将您的数据加载到其中。 您可以在制定计划之前审核并批准每个更改。
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-14T20:15:30.359Z'
TQID: 'https://experienceleague.adobe.com/sbbvb1V9vuwmJI88eASryDKMy2m-e48IY34u8K5qFiI'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: 9e23143e-3f4f-5cbb-821d-095a63bee200
    internal-label: Strategic Planning
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 4957f3f7f5c299a052244809ed80d805a24c2a99
workflow-type: tm+mt
source-wordcount: '1043'
ht-degree: 0%
---

# 使用CX Enterprise Coworker从Airtable迁移到Workfront Planning

<!-- add to TOC and miniTOC-->
<!--below - from Claude, not edited yet, as of D ec 18, 2026-->

## 概述

您可以使用适用于Adobe Workfront的Airtable迁移插件将Airtable基地移入Adobe CX Enterprise Coworker计划。 同事会读取您的客户群，建议其结构如何映射到Planning，构建匹配的工作区，并将您的数据加载到其中。 您可以在制定计划之前审核并批准每个更改。

同事按如下方式将Airtable内容转换为Planning：

* **基础：**&#x200B;成为Planning工作区。
* **表：**&#x200B;成为记录类型。
* **字段：**&#x200B;成为匹配记录类型上的字段。 单选字段保留其原始选项。 日期变为日期字段，预算变为货币字段，估计小时数变为数字字段，长文本字段（例如“目标”保持长文本）。
* **记录：**&#x200B;已加载到匹配的记录类型中。
* **链接的记录：**&#x200B;成为Planning连接。 Airtable将每个链接存储在两个表中，因此Co-worker会创建每个关系一次，并跳过重复的反向字段。

Co-worker按以下顺序加载数据：工作区、记录类型和字段、记录，然后是连接。 完成后，它会比较每个表的记录数并抽查记录。

同事对您的Airtable基础具有只读访问权限。 它不会更改或删除Airtable中的任何内容。

本文中的示例迁移了一个春季产品发布库，该库具有四个表（团队、渠道、营销活动和交付项）和33条记录。

### 访问权限要求

* Workfront管理员必须完成本文中的一次性设置。
* 您需要一个Airtable帐户，该帐户可以访问要迁移的基础并创建个人访问令牌。
* 您需要在Workfront Planning中创建工作区的权限。

### 限制

* Airtable是唯一受支持的源。 从monday.com进行的迁移将很快被列出。
* 同事不会单独对Airtable进行逐笔记录的比较。 迁移完成后，请查看您的数据。
* 如果同事无法通过“可空运项”设置确定货币代码，则货币字段会使用USD。

## 完成一次性设置

在首次迁移之前，请完成这两个步骤。 您不需要在以后的迁移中重复这些步骤。

### 允许写入工具

管理员为每个Workfront实例完成此步骤一次。 如果没有写入工具，同事可以读取Workfront，但无法创建任何内容。

1. 在Workfront中，转到&#x200B;**设置** > **系统** > **首选项**。
2. 在&#x200B;**Co-worker &amp; MCP首选项**&#x200B;部分中，打开&#x200B;**写入MCP工具**。
3. 选择&#x200B;**保存**。

### 安装Airtable迁移插件

每个用户安装插件一次。 或者，管理员可以为整个组织安装一次。

1. 在Workfront中，打开应用程序切换器，然后选择&#x200B;**同事**。
2. 转到&#x200B;**自定义项** > **插件**。
3. 搜索&#x200B;**Airtable**。
4. 安装&#x200B;**可空运迁移**&#x200B;插件。 安装后，其卡会显示&#x200B;**删除**&#x200B;按钮。
5. （可选）要为整个组织安装此插件，管理员选择页面顶部的&#x200B;**组织**&#x200B;选项卡，并将它安装在该页面而不是&#x200B;**用户**&#x200B;选项卡上。

## 迁移Airtable基础

### 步骤1：开始迁移

1. 在Workfront Planning中，转到&#x200B;**工作区**&#x200B;页面并选择&#x200B;**创建工作区**。
2. Select **迁移数据**。
3. 在&#x200B;**从其他工具**&#x200B;中迁移数据，选择&#x200B;**Airtable**，然后选择&#x200B;**开始**。

Co-worker将在页面旁边的面板中打开。

### 步骤2：连接Airtable

同事需要个人访问令牌，以使其对您的基础具有只读访问权限。

1. 在&#x200B;**连接Airtable**&#x200B;对话框中，选择&#x200B;**在Airtable中创建令牌**。 将在新选项卡中打开Airtable生成器中心。
2. 在生成器中心中，选择&#x200B;**创建令牌**。
3. 在&#x200B;**名称**&#x200B;字段中，输入令牌的名称，例如`Workfront Planning read access`。
4. 在&#x200B;**Access**&#x200B;下，选择&#x200B;**添加基值**&#x200B;并仅添加要迁移的基值。
5. 在&#x200B;**作用域**&#x200B;下，选择&#x200B;**添加作用域**&#x200B;并添加这两个作用域：
   * `data.records:read`以读取您的记录
   * `schema.bases:read`以读取您的基结构
6. Select **创建令牌**&#x200B;并复制令牌。
7. 返回Workfront，将该令牌粘贴到&#x200B;**个人访问令牌**&#x200B;字段中，然后选择&#x200B;**连接并启动**。

Co-worker将令牌保存在您的Co-worker密钥中，并开始读取您的基础。

### 第3步：复查计划

同事列出您的可空运基地，对表格进行盘点和记录盘点，然后提出计划。 在示例中，它找到了所有四个表和33条记录。

在更改任何内容之前，Co-worker会总结它将如何将您的基础映射到Planning，并询问从何处加载数据。

1. 查看建议的表、字段和链接映射。
2. 在&#x200B;**Workspace**&#x200B;问题中，选择以下选项之一：
   * **新工作区：**&#x200B;创建一个以您的基础名称命名的工作区，并使用如下所示的映射。
   * **现有工作区：**&#x200B;将数据加载到您命名的工作区。
   * **更改映射：**&#x200B;允许您首先描述对映射的更改。
3. Select **提交**。

您也可以键入澄清问题或告诉同事在消息框中执行其他操作。

### 第4步：批准更改

在您提交答案后，同事将构建工作区。 对于每个新的更改类型（例如，创建记录类型和创建记录），它都会询问一次权限。

1. 当&#x200B;**同事需要您的权限才能执行以下操作**&#x200B;信息卡出现时，请查看操作。
2. Select选中复选标记可批准，选择X可拒绝。
3. 对出现的每个信息卡重复执行上述操作，直到同事完成操作。

如果某个步骤失败，则同事将重试该步骤。 在示例中，日期字段的格式失败，Co-worker重试了它们以及连接字段。

## 验证结果

迁移完成后，同事会报告移动的内容。 摘要中包括一个表格，该表格将每个Airtable表格的记录数量与Planning中创建的记录数量进行比较，并附注说明字段和链接是如何映射的。

1. 在摘要中，选择&#x200B;**打开工作区**。
2. 打开每个记录类型并确认记录、字段值和连接看起来正确。 例如，在“促销活动”记录类型中，检查状态、预算、目标、启动日期、所有者、渠道和可交付成果。
3. 将计数与您的Airtable基数进行比较。 在示例中，团队有6条记录，即渠道7、营销活动5和可交付成果15，并且所有这些记录均已创建。

您的Airtable基地现已准备就绪，可在Workfront中进行规划。
