---
content-type: overview;how-to-procedural
product-area: projects
keywords: analytics，量度，项目，任务，被分派人，完成，状态，超期，即将到来
navigation-topic: manage-projects
title: 了解项目量度
description: 项目量度可让您可视化项目中所发生的情况，从而快速评估项目的需求和状态。 了解如何解释项目左侧面板中的量度区域。
author: Alina
feature: Work Management
exl-id: 54c2a59d-9f6b-4126-9526-5169aeda8517
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/ebZ7z4dnpQUN0i0zbEuyqx0tZBbDfTJWgqw743E2a2U
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: be65ef36-43e4-48e1-a062-caa3778e15be
    internal-label: Agile
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fc4a98977aa187128daed5091bce6982d5978c32
workflow-type: tm+mt
source-wordcount: '1248'
ht-degree: 2%
---
# 了解项目量度

项目量度以图表格式为您提供有关项目执行情况的常规视图。

## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 包</td> 
   <td> <p>“任一”</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront许可证</td> 
   <td> <p>浅色或更高</p>
   <p>审核或更高</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">访问级别配置</td> 
   <td> <p>查看对项目的访问权限</p>  </td> 
  </tr> 
  <tr> 
   <td role="rowheader">对象权限</td> 
   <td> <p>查看项目的权限</p> </td> 
  </tr> 
 </tbody> 
</table>

*有关详细信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Workfront plan</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Workfront license*</td> 
   <td> <p>New: Light or higher </p>
   <p>Current: Review or higher </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configuration</td> 
   <td> <p>View access to Projects</p>  </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>View permissions to a project</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## 先决条件

要从项目的左侧面板访问量度区域，您必须：

* 在布局模板的项目区域中启用左侧面板选项量度。

  要了解Workfront管理员或组管理员如何使用布局模板自定义左侧面板，请参阅[使用布局模板自定义左侧面板](../../../administration-and-setup/customize-workfront/use-layout-templates/customize-left-panel.md)。

## 项目量度区域概述

项目量度可让您可视化项目中所发生的情况，从而快速评估项目的需求和状态。

![项目量度](assets/project-metrics-full-screen-350x238.png)

在量度区域中，您可以查看项目的整体运行状况以及：

* 工作处于活动状态或已停止的位置
* 有分配给他们的未结工作项
* 逾期或接近计划完成日期的任务或问题的详细信息

已完成、未完成和超期任务、任务条形图、圆环图、被分配人条形图，以及单击这些任务时打开的列表。

<!--old: You can also drill in to each chart to look more closely at tasks or issues in a specific category.-->

若要了解有关查看这些任务或问题的详细信息，请参阅[查看量度详细信息](#view-metrics-details)。

<!--
this was deprecated: 
>[!TIP]
>
>To see metrics at a higher level for a group of projects within a program, portfolio, etc., navigate to the Enhanced analytics area.  
>To learn more about Enhanced analytics, see [Enhanced analytics overview](../../../enhanced-analytics/enhanced-analytics-overview.md).
-->

## 项目KPI

关键绩效指标(KPI)显示在量度区域的顶部。

![项目量度](assets/project-metrics-kpis-350x52.png)

这些KPI可划分为以下类别：

| KPI类别 | 定义 |
|---|---|
| 已完成的任务 | **已完成任务**&#x200B;显示处于完成状态的任务数。 此数字还包括具有相当于完成的自定义状态的任务。 |
| 未完成的任务 | **未完成任务**&#x200B;显示未处于“完成”或“已关闭”状态或等同于“完成”状态的任务数。 |
| 逾期任务 | **超期任务**&#x200B;显示已超过计划完成日期且未处于“完成”或“已关闭”状态，或等同于“完成”或“已关闭”状态的任务数。 |
| 任务总数 | **任务总数**&#x200B;显示项目中没有子任务的任务数。 不计入父级任务。<!--old: shows the total number of tasks in the project--> |

>[!TIP]
>
>要显示特定KPI的工作项列表，请单击该KPI。 在该列表中，您可以单击特定工作项以在新选项卡中查看更多详细信息。\
>![已完成的任务](assets/completed-tasks-dialog-350x75.png)\
>有关详细信息，请参阅[查看量度详细信息](#view-metrics-details)。

## 任务或问题条形图

在项目KPI下方显示的条形图中，您可以查看项目中工作项的状态或优先级。 默认情况下，选择任务视图。

在此图表中选择状态后，您可以查看项目中任务或问题的所有状态。 每个状态都分组到图表中的一个条形中。 所有默认系统状态和自定义状态都将显示在此图表中。

![任务问题（按状态）](assets/project-metrics-task-issue-by-status-350x120.png)

在此图表中选择优先级后，您可以查看项目中任务或问题的所有优先级。

![按优先级列出的任务和问题](assets/project-metrics-task-issue-by-priority-350x121.png)

>[!TIP]
>
>要显示具有特定状态或优先级的工作项列表，请单击图表中的条形。 在该列表中，您可以单击特定工作项以在新选项卡中查看更多详细信息。\
>![已完成的任务框](assets/completed-tasks-dialog-350x75.png)\
>有关详细信息，请参阅[查看量度详细信息](#view-metrics-details)。

## 圆环图

使用位于项目KPI下方的圆环图，可以查看项目中已完成工作项与未完成工作项的比率。

![按完成状态列出的任务或问题](assets/tasks-issues-by-complete-status-350x250.png)

在图表上方的下拉菜单中，可以选择以下对象：

| 对象 | 描述 |
|---|---|
| 所有任务 | 选择&#x200B;**任务**&#x200B;显示项目中无子任务<!--old: shows you the total number of tasks in the project-->的任务数，以及已完成和未完成任务之间的比率。 不计入父级任务。 |
| 所有问题 | 选择&#x200B;**问题**&#x200B;会显示项目中的问题总数以及已完成问题与未完成问题之间的比率。 |

>[!TIP]
>
>要显示已完成或未完成的工作项列表，请单击圆环图中的该部分。 在该列表中，您可以单击特定工作项以在新选项卡中查看更多详细信息。\
>![已完成的任务框](assets/completed-tasks-dialog-350x75.png)\
>有关详细信息，请参阅[查看量度详细信息](#view-metrics-details)。

## 被分派人条形图

被分派人条形图显示分配给项目中每个人的任务数。 此数字会因您从下拉菜单中选择的类别而异。

![被分派人的任务和问题](assets/tasks-issues-by-assignee-350x104.png)

您可以选择按以下类别查看项目的任务分配：

| 完成 | 选择&#x200B;**完成**&#x200B;显示分配给每个用户已完成的任务数。 |
|---|---|
| 未完成 | 选择&#x200B;**未完成**&#x200B;将显示分配给每个用户但尚未完成的任务数。 |
| 近期的 | 选择&#x200B;**近期**&#x200B;显示分配给每个用户但尚未达到计划开始日期的任务数。 |
| 超期 | 选择&#x200B;**过期**&#x200B;显示分配给每个用户的已超过计划完成日期但尚未完成的任务数。 |

>[!TIP]
>
>要显示选定类别中分配给特定用户的工作项列表，请单击图表中用户名旁边的栏。 在该列表中，您可以单击特定工作项以在新选项卡中查看更多详细信息。\
>![已完成的任务框](assets/completed-tasks-dialog-350x75.png)\
>有关详细信息，请参阅[查看量度详细信息](#view-metrics-details)。

## 查看量度详细信息 {#view-metrics-details}

您可以与“量度”区域中的图表进行交互，以查看图表的不同方面，或者更细致地查看图表中的任务和问题。

1. 转到要查看其量度的项目。
1. 在左侧面板中，单击&#x200B;**量度**。\
   默认情况下，“度量”区域中的图表会显示任务的信息。\
   ![指标部分](assets/metrics-section-350x298.png)

1. （视情况而定）如果图表上显示下拉箭头，请单击图表上的&#x200B;**下拉箭头**&#x200B;图标![下拉箭头](assets/dropdown-arrow.png)，然后从菜单中选择所需的选项。\
   有关每个图表的菜单中所显示选项的信息，请参阅上面的相关部分。

1. （可选）要更详细地了解页面上任何量度的任务或问题，请执行以下操作：

   1. 单击要查看其详细信息的元素，例如分配给特定用户的任务、具有高优先级的问题或所有过期任务。

      此时将显示任务或问题列表。

      ![已完成的任务框](assets/completed-tasks-dialog-350x75.png)

   1. 使用列表底部的箭头找到要查看的任务或问题。

      或

      Select指定数字，用于在特定页面上显示任务或问题。

      ![分页](assets/pagination-300x152.png)

   1. Select任务或问题以查看更多详细信息。

      任务或问题将在新选项卡中打开。

1. （可选）要将项目量度仪表板导出到.png文件，请单击&#x200B;**导出**&#x200B;图标![导出图标](assets/export.png)，然后从下拉菜单中选择&#x200B;**导出为PNG**。

   >[!TIP]
   >
   >导出操控板时，导出的文件仅包括当前在视区中显示的内容。 要在导出的文件中包含某些内容，您可能需要在页面上上下滚动或调整浏览器的缩放设置。
