---
title: 层次结构和痕迹导航概述
description: 作为工作区管理员，您可以在Adobe Workfront Planning中的连接的记录类型和其他对象类型之间定义灵活但结构化的层次结构。 层级是记录类型之间或记录类型与Workfront项目之间的连接。
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: de066d44-d214-47cc-8483-37c2623585ea
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/5fAVg3RVgnHdJraHxLwM-u4rrUwzou9wDzR6KUKW1xY'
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
source-wordcount: '1130'
ht-degree: 0%
---
# 层次结构和痕迹导航概述

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

作为工作区管理员，您可以在Adobe Workfront Planning中的连接的记录类型和其他对象类型之间定义灵活但结构化的层次结构。

层级是记录类型之间或记录类型与Workfront项目之间的连接。

有关创建层次结构的信息，请参阅[创建工作区层次结构](/help/quicksilver/planning/architecture/create-workspace-hierarchies.md)。

以下是在工作区中使用层次结构的好处：

* 组织工作，以反映您的团队实际计划、操作和交付的方式。
* 供用户通过参考一组痕迹导航来了解他们的位置、记录类型如何连接以及策略如何进入执行流程，这些痕迹导航指示他们在系统中的位置。
* 提供更好的导航，并在所有工作流中创建清晰度和连续性。
* 定义适合您组织工作方式的流，支持所有工作阶段的灵活性和一致性。

## 使用层级时的注意事项

* 您最多可以为一个工作区创建5个层次结构。
* 在一个层次结构中最多可以连接4个记录和对象类型。
* 记录类型之间的连接进一步传输到这些类型记录之间的连接。 您可以在它们的痕迹导航<!--<span class="preview">or the hierarchy map tab</span>-->中查看记录连接。
* 在工作区层次结构中，只能连接以下对象类型：
  * 记录属于您正在构建层次的工作区的类型。
  * Workfront项目。 无法将Workfront项目添加为其他记录类型的父项。 它们始终是层级中的最后一个对象类型。
* 您不能在层次结构中添加以下对象类型：
  * 来自其他工作区的记录类型，即使它们设置为可连接或全局记录类型也是如此。 仅当全局记录类型已添加到构建层次的工作区时，您才可以将全局记录类型添加到层次。
  * 所有其他Workfront对象。
  * Adobe Experience Manager Assets或内容片段。
* 层次结构可以同时包括Planning记录类型和Workfront项目。

  例如，您可以将Campaign记录类型与Planning Tactics和Workfront Projects作为同一工作区层次结构中的子项。

* 如果所选记录类型之间已经存在连接，则系统将重用现有连接。
* 如果不存在连接，Workfront将在层次结构设置中创建一个。
* 对于要包含在层次结构中的记录和对象类型，必须为连接的字段打开&#x200B;**在链接的记录类型上创建对应的字段**&#x200B;设置。
* 如果记录类型是层次结构的一部分，则无法删除该记录类型。
* 如果连接字段中引用的记录类型是层次结构的一部分，则无法删除该字段。 必须先从层次结构中删除记录类型或删除层次结构，然后才能删除记录类型。
* 您可以从连接的记录类型中删除查找字段。 无法恢复字段中的信息。
* 以下是层次结构设置的规则：
  * 在给定工作区中，记录类型只能有一个父记录类型。

    例如，策略记录类型不能同时将“营销活动”和“目标”记录类型作为同一工作区中的父级。
  * 记录类型可以是多个层次结构中的父级。

    例如，一个工作区中可以有三个不同的层次结构，每个层次结构都可以将促销活动作为其父记录类型。
  * 当您将一个记录连接到多个或多个或多个记录类型时，可以将一个记录连接到多个相同类型的父记录。

    例如，策略A可以同时属于促销活动X和促销活动Y。
  * 记录类型一次只能连接到一个子记录类型。 子记录类型也可以是另一个记录类型的父记录类型。

    例如，一个Campaign记录类型只能是同一层级(Tactics)中一个其他记录类型的父级，而Tactics又可以是Programs的父级，后者可以是Projects的父级。
  * 记录类型不能是同一工作区中一个层次结构的父级和另一个层次结构的子级。
  * 将全局记录类型添加到多个工作区后，它们可能会显示在多个层次结构内的多个工作区中。

    例如，如果促销活动是全局记录类型，并且是Workspace 1中层次结构的一部分，则它可作为现有记录类型添加到Workspace 2，并且可以是该处的层次结构的一部分。 但是，只有在Workspace 1中指定为全局记录类型，但未将其添加到Workspace 2时，它才能成为Workspace 2中层级的一部分。
  * 如果连接的记录类型是层次结构的一部分，则可从子记录类型将一个记录连接到父记录类型的多达10个记录。

    例如，如果您在作为父项的营销活动和作为子项的角色之间创建层次结构，则可以将同一角色连接到最多10个营销活动。
  * 如果您的组织购买了Adobe GenStudio for Performance Marketing包，则存在以下情况：

    * 您无法从Planning记录类型连接到GenStudio记录类型。
    * 您可以在GenStudio工作区中连接GenStudio记录类型。
    * 您可以将GenStudio Brands连接到GenStudio记录类型和Planning记录类型。
    * 您不能在层次结构中包含GenStudio Brands。

## 查看痕迹导航时的注意事项

在记录类型之间创建层级时，这些记录类型会为属于这些记录类型的记录生成痕迹导航。

例如，如果您创建一个层次结构并将促销活动与战术连接，然后与活动连接，则当您导航到层次结构中连接的任何类型的记录时，可以查看该记录在该层次结构中的位置。 如果记录显示在多个工作区中，则您可以查看每个工作区中的路径，在痕迹导航中以工作区名称开头。

![痕迹导航](assets/breadcrumbs-on-activities-planning-only.png)

<!--
<div class="preview">

In addition, you can view connections between records in the hierarchy map on the Connections tab of a record. For information, see [Manage the record page](/help/quicksilver/planning/records/manage-the-record-page.md). 

</div>

-->

请考虑以下事项：

* 痕迹导航显示在记录的预览区域中，以及记录的详细信息页面中。
* 如果记录类型属于多个层次结构，则可以从记录页面上的记录痕迹导航在层次结构之间切换。
* 如果层次结构中的记录类型具有多个记录，则可以从痕迹导航中选择记录。
* 如果您的公司同时购买了Workfront和Planning软件包，则痕迹导航可以在Workfront和Planning中使用。

  例如，在查看与Planning营销活动和战术以及Workfront项目组合和项目群相关的项目时，您可以从痕迹导航在Planning和Workfront对象类型之间切换。

  有关详细信息，请参阅[创建工作区层次结构](/help/quicksilver/planning/architecture/create-workspace-hierarchies.md)。
* 编辑记录时，更改将显示在所有工作区和记录所属的所有层次结构中。
