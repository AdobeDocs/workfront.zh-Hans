---
title: Adobe Workfront Planning对象限制概述
description: Adobe Workfront Planning对实例中可创建的对象数量存在限制。 设置对象限制以提高产品性能并增强您对Workfront规划的体验。
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 2a640cd5-f4a8-4ff3-81b6-32f85f6e4535
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/WmG-52JaTKD-0-bH2qKniwUBrpGyOKz5jJ3s9nwd12A'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: f8667931-f646-4dd3-af2a-b9d0cb8098ad
    internal-label: Taxonomy
source-git-commit: fa658b5cb085e16da5c92763a0b5d5dcc778ea13
workflow-type: tm+mt
source-wordcount: '653'
ht-degree: 3%
---
<!--keep the 30 connection limit in yellow till Jan 2026-->

# Adobe Workfront Planning对象限制概述

<span class="preview">此页面上高亮显示的信息引用了尚未公开的功能。 它仅在“预览”环境中对所有客户可用。 在发布到Preview后，每月还可在生产环境中为启用快速发布的客户提供相同的功能。</span>

<span class="preview">有关快速发布的信息，请参阅[为您的组织启用或禁用快速发布](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>

{{planning-important-intro}}


Adobe Workfront Planning对实例中可创建的对象数量存在限制。 设置对象限制以提高产品性能并增强您对Workfront规划的体验。

下表显示了可在Workfront Planning中创建的对象数限制。 这些限制可能会有变化。

| Adobe Workfront Planning对象 | 限制 |
|-------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------:|
| 一个Workfront实例的工作区数 | 无限制* |
| 一个工作区的部分数 | 50 |
| 一个工作区的记录类型数 | 100（这包括来自所有部分的记录类型以及在使用工作区模板时创建的记录类型） |
| 生产环境中一种记录类型的记录数 | 25,000 |
| <span class="preview">预览中一种记录类型的记录数</span> | <span class="preview">计划Select： 25,000 <br>计划Prime： 50,000 <br>计划Ultimate： 100,000</span> |
| 一个工作区的记录数 | 计划Select： 25,000 <br>计划Prime： 500,000 <br>计划Ultimate： 1,000,000 |
| Workfront Planning的一个实例的总记录数 | 计划Select：500,000 <br>计划Prime：2,000,000 <br>计划Ultimate：无限制 |
| 一种记录类型或分类的字段数 | 500 |
| 单行文本字段的字符数 | 1,000 个字符 |
| 段落字段的字符数 | 10,000 个字符 |
| 一种记录类型的段落字段数 | 20个段落字段 |
| 可用于在记录类型表中导入信息的文件大小 | 1MB |
| 可用于通过API在记录类型表中导入信息的文件大小 | 1.5兆字节 |
| 发出API请求的速率 | 每分钟200个请求 |
| 一个用户可以为一个记录类型创建的视图数 | 100 |
| 可导入以创建记录类型的Excel文件的CSV大小 | 5MB |
| 在CSV或Excel文件中可导入以创建记录类型的行数 | 25,000 |
| 在CSV或Excel文件中可导入以创建记录类型的列数 | 500 |
| 使用CX Enterprise Coworker创建记录时可以在CSV或Excel文件中导入的行数 | 多于10,000 |
| 一种记录类型的公式字段数 | 20 |
| 一种记录类型的连接字段数 | 30 |
| 公式字段表达式中的字符数 | 50,000 |
| 可与Planning对象共享的实体（用户、角色、团队、公司、组）的数量 | 100 |
| 一次可以批量共享的记录数 | 100 |
| 层次结构中的记录类型数 | 4 |
| 工作区中的层级数 | 5 |
| 层次结构内与子记录类型的一个记录连接的父记录类型中的记录数 | 10 |
| 在多选连接类型中连接到一个记录的记录数，这些记录之间未配置层次结构 | 500 |
| <span class="preview">每个记录类型的查找字段数</span> | 40 |
| <span class="preview">每个记录类型的长文本查找字段数</span> | 5 |
| <span class="preview">单个长文本查找字段单元格的值中的字符数（在表格视图中）</span> | 50,000个字符 |
| <span class="preview">全局记录类型可以导入到</span>中的工作区数 | 100 |
| <span class="preview">全局记录类型可以具有</span>的字段数 | 主原始工作区中的<span class="preview">500 <br>所有其他辅助工作区中的100个本地字段</span> |



*我们建议不要有太多工作区，因为它们可能会变得难以管理，并且您的工作流可能过于分散。

有关Workfront Planning定价和打包的信息，请联系您的客户经理。

<!--
****************KEEP THIS COMMENTED OUT:

**This functionality has been temporarily removed and it will be available at a later date.**********************
-->


<!--
OLD limitations (before GA:)

|       Adobe Workfront Planning  object                                                          |                                                        Limit                                                    |
|-------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------:|
|     Number of Workspaces for one Workfront instance                                      |   1,000                                                                                                         |
|     Number of sections for one workspace                                      |   50                                                                                                         |
|     Number of Record Types for one workspace                                            |   1,000 (this includes record types from all sections and those that are created when using a workspace template)  |
|     Number of records for one record type                                               |   50,000                                                                                                        |
|     Number of fields for one record type or taxonomy                            |   500                                                                                                           |
|     Number of characters for a text field                                                               |   1,000 characters                                                                                              |
|     Size of file that you can paste in a record type table                    |   1MB                                                                                                           |
|     Size of file that you can import through the API for a record type table  |   1.5MB                                                                                                         |
|     The rate at which API requests can be made                                    |   200 requests per minute                                                                                       |
| Number of views one user can create for one record type | 100 |

-->
<!--| Size of CSV of Excel file you can import* | 5MB |-->

<!--
[!IMPORTANT]
>
>*This functionality has been temporarily removed and it will be available at a later date.
-->
