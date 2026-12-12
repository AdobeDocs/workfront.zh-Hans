---
title: Workfront规划字段概述
description: 您可以在Adobe Workfront Planning中添加反映组织生命周期的新字段。 字段是记录类型的属性。
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: a1ad5ada-5010-4dec-934e-a49a3e28aa5f
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/jiru3zJiLp4ucCSjSRkDC-9OFRYvFVtqKz6-uPFNHOc'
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
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '542'
ht-degree: 2%
---
# Workfront Planning字段概述

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->


{{planning-important-intro}}

您可以在Adobe Workfront Planning中添加反映组织生命周期的新字段。 字段是记录类型的属性。


## 关于Adobe Workfront Planning字段的注意事项

* 您只能从记录类型页面的表视图创建字段。 字段在表格视图中显示为列。 与记录类型关联的所有字段也会显示在记录页面中。

  有关管理表列（或记录字段）的信息，请参阅[管理表视图](/help/quicksilver/planning/views/manage-the-table-view.md)。

  有关管理字段的信息，另请参阅以下文章：

  * [编辑字段设置](/help/quicksilver/planning/fields/edit-fields.md)
  * [删除字段](/help/quicksilver/planning/fields/delete-fields.md)

* 字段名称对于记录类型是唯一的。

<!--
<div class="preview">

* Field names have the following restrictions: 

    * They cannot contain brackets, parentheses, colons, braces.
    * They cannot contain formula expressions. For information, see [Formula fields](/help/quicksilver/planning/fields/formula-fields.md).

</div>
-->

* 与记录类型关联的字段可用于与该类型的所有记录相关联。<!--will this change and will the fields be available for other record types, too?! Also, the next bullet might need to change too if this one changes -->

* 无法将与记录类型关联的字段添加到其他记录类型。<!-- this will change when they open the Field library tab when creating a field-->

* 添加到全局记录类型的字段会自动添加到先前在其中导入该记录类型的辅助工作区。

<div class="preview">

* 添加到记录类型的辅助工作区的字段仅存在于辅助工作区中。 它们不会添加到全局记录类型的主工作区。

</div>

* 您可以通过以下方式手动或自动创建字段：

  * 手动：

    * 在记录类型页面的表视图中添加列时。 表的列是与记录类型关联的字段。 它们是显示在记录页面上的相同字段。

      您无法从记录的页面创建字段。

    * 连接记录类型时。 在两种记录类型之间添加新连接，或者从其它应用程序添加记录类型和对象类型时，可以创建链接记录字段。

      有关连接记录类型的详细信息，请参阅[连接记录类型](/help/quicksilver/planning/architecture/connect-record-types.md)。

    * 从Workfront导入现有字段时。

      有关信息，请参阅[从Adobe Workfront导入字段](/help/quicksilver/planning/fields/import-fields-from-workfront.md)。


  * 自动：

    * 在创建记录类型时：

      * 名称
      * 描述
      * 开始日期
      * 结束日期
      * 状态。 记录状态的默认值是：
        * 开发
        * 计划
        * 活动
        * 已完成
        * 暂停

      您可以添加更多值或重命名现有值。

    * 从模板创建工作区时。

      有关信息，请参阅[创建工作区](/help/quicksilver/planning/architecture/create-workspaces.md)。

    * 使用Excel或CSV文件导入记录类型时。

      有关详细信息，请参阅[创建记录类型](/help/quicksilver/planning/architecture/create-record-types.md)。

* 无法从Workfront访问Workfront Planning字段。

* 仅当将记录类型与Workfront对象类型连接并添加来自Workfront对象的链接或查找字段时，才能从Workfront Planning访问Workfront对象的字段。 有关信息，请参阅[连接记录类型](/help/quicksilver/planning/architecture/connect-record-types.md)。

* 如果您拥有工作区的“管理”权限以及该字段所属的记录类型，则可以查看和更新您或任何其他用户创建的字段的设置。

* 一个记录类型最多可以有500个字段。

* 字段名称最多可包含250个字符。

* 删除记录类型或工作区时，与其关联的所有字段以及字段值也会被删除，并且无法恢复。<!-- this might change with a possible recycle bin solution?!-->
* 当您删除属于公式表达式一部分的字段时，公式字段会发生变化。
* 当更改公式表达式并且该公式字段在其他公式字段中被引用时，其他公式也会受到影响。
