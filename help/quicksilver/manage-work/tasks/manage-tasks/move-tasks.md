---
product-area: projects
navigation-topic: manage-tasks
title: 移动任务
description: 您可以在Adobe Workfront中将任务移动到其他项目或不同的父级任务。
author: Alina
feature: Work Management
exl-id: 93295d70-a6cf-46ca-b621-228fa6c983f5
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/z9M0v1xzWUeSUQ32-8op0x9EgCAW1Ta7y2yfU7H2m7k
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '1589'
ht-degree: 3%
---
# 移动任务

<!--Audited: 5/2025-->


<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->


您可以在Adobe Workfront中的以下对象之间移动任务：

* 项目的临时任务。
* 从项目到另一个项目的任务。
* 另一个项目中不同父级下的项目任务。
* 同一项目内不同父级下的任务。

您可以在任务级别移动任务，也可以从任务列表中移动任务。

您可以移动单个任务，也可以从任务列表中一次移动多个任务。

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
   <td> <p>标准 </p> 
 <p>工作版或更高版本</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">访问级别配置</td> 
   <td> <p>编辑对任务和项目的访问权限</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">对象权限</td> 
   <td> <p>管理任务的权限</p> <p>为项目分配或更高权限，并能够添加任务</p>  </td> 
  </tr> 
 </tbody> 
</table>

有关详细信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license</td> 
   <td> <p>New: Standard </p> 
 <p>or</p>  
<p>Current: Work or higher </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>Edit access to Tasks and Projects</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to the tasks</p> <p>Contribute or higher permissions to the project with ability to Add Tasks</p>  </td> 
  </tr> 
 </tbody> 
</table>
-->

## 移动任务的注意事项

移动任务时，请考虑以下事项：

* 您的系统或组管理员可能会阻止您移动具有记录小时数的任务，具体取决于他们如何在“设置”区域中配置“允许用户移动具有记录小时数的任务和问题”首选项。 有关信息，请参阅[配置系统范围的任务和问题首选项](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/set-task-issue-preferences.md)。

* 当您将任务从一个项目移动到另一个项目时，可能会重新计算任务日期。 重新计算将考虑新项目使用的时间表和项目的时间表来源信息。

* 您可以在移动过程中将与任务关联的一些项目移动到移动的任务。 但是，默认情况下，以下对象会传输到移动的任务：

  * 问题
  * 记录的小时数
  * 用户评论
  * 自定义表单和自定义字段信息
  * 子任务

* 默认情况下，以下项目不会随任务一起移动：

  * 里程碑

* 如果贵组织同时使用旧版Workfront存储和Adobe云存储，则可以在使用同一存储模型的项目之间移动任务。 您还可以将任务从旧版Workfront存储项目移动到Adobe云存储项目。 您无法将任务从Adobe云存储项目移动到旧版Workfront存储项目。

  有关详细信息，请参阅[Adobe云存储的不同之处](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)中的[对象可移植性](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability)。

* 将任务从旧版Workfront存储项目移动到Adobe云存储项目时：

  * 子任务和问题随任务一起移动。
  * 文档、文件夹、验证和批准工作流保留在原始项目中。
  * 已删除工作审批和解析对象链接。
  * 注释上的文档附件将被删除。

  如果名称不遵循Workfront云存储命名规则，Adobe会自动重命名任务及其子任务。

  有关详细信息，请参阅[Adobe云存储的不同之处](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)中的[对象命名规则](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules)。

## 在列表中移动任务

{{step1-to-projects}}

1. 在&#x200B;**项目**&#x200B;页面上，选择包含要移动的一个或多个任务的项目。
1. 单击左侧面板中的&#x200B;**任务**&#x200B;以显示任务列表。
1. 单击&#x200B;**计划模式**&#x200B;图标![计划模式图标](assets/plan-mode.png)并确保启用&#x200B;**自动保存**&#x200B;切换功能，然后选择要移动的一个或多个任务。

   ![自动保存选项](assets/autosave-icon.png)

   >[!IMPORTANT]
   >
   >禁用&#x200B;**自动保存**&#x200B;切换后，您无法移动任务。

1. （可选，视情况而定）如果要在同一项目中移动选定任务，请单击选定任务，然后将它们拖放到项目中要移动到的位置。 任务层次结构更改会立即保存，并且与每个任务关联的信息会随任务一起移动。

1. （视情况而定）Select要移动的一个或多个任务，然后执行以下操作之一：

   * 单击任务列表顶部的&#x200B;**更多**&#x200B;菜单![更多图标](assets/main-more-icon.png)，然后单击&#x200B;**移至**。
   * 右键单击选定的任务，然后单击&#x200B;**移至**。
   * 选择一项任务时，单击任务列表中任务名称旁边的&#x200B;**更多**&#x200B;菜单![更多图标](assets/more-icon-task-list.png)，然后单击&#x200B;**移至**。

   显示&#x200B;**移动任务**&#x200B;框。

1. 继续移动任务，如本文中[在任务级别](#move-a-task-at-the-task-level)移动任务一节所述。

   <!--
   is this still accurate?!
   -->

## 在任务级别移动任务 {#move-a-task-at-the-task-level}

除了从任务列表中移动任务外，您还可以在打开任务后在任务级别移动任务。

1. 通过搜索在Workfront系统中查找任务。
1. 单击任务的名称以将其打开。
1. 单击任务名称旁边的&#x200B;**更多**&#x200B;下拉菜单![更多图标](assets/main-more-icon.png)，然后单击&#x200B;**移至**。 此时会显示&#x200B;**移动任务**&#x200B;侧面板。

1. （可选）更新&#x200B;**任务名称**。 该任务会以新名称移动到新位置。

   >[!TIP]
   >
   >选择在列表中移动多个任务时，**任务名称**&#x200B;字段灰显且不可编辑。 您可以将鼠标悬停在&#x200B;**任务名称**&#x200B;字段上，此时将显示所有选定任务的列表。
   >
   >
   >![显示任务名称](assets/move-task-multiple-tasks-box-with-list-of-task-names-nwe-350x142.png)

1. 在&#x200B;**Select目标项目**&#x200B;字段中，键入要将该任务移动到的项目名称。 如果要在同一项目中移动任务，请键入当前项目的名称。

   >[!TIP]
   >
   >* 项目名称区分大小写。
   >* 您可以通过键入参考号或输入项目的ID来搜索项目。 这可以帮助您区分具有相同名称的项目。
   >* 列表中仅显示100个项目。

1. （视情况而定）如果您无权访问该项目，请单击&#x200B;**请求访问权限**。
1. （视情况而定）如果您有权将任务添加到目标项目上的任务之一，请继续将任务移动到目标项目，而不请求访问权限。

   ![移动任务而不请求访问权限](assets/move-task-request-access-from-project-nwe-350x120.png)

   >[!TIP]
   >
   >如果Workfront管理员阻止将任务添加到这些项目，而所选项目处于未决批准、已完成或终止状态，则会显示类似消息。 有关详细信息，请参阅[配置系统范围的项目首选项](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md)。

1. （可选）在&#x200B;**选项**&#x200B;部分中，取消选择下表中列出的任何项，以将其从移动的任务中删除。 默认情况下，将选择所有选项。

   >[!IMPORTANT]
   >
   >取消选择&#x200B;**选项**&#x200B;列表中的项目会导致数据丢失。 现有任务中的信息将被删除并且无法恢复。

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">全部选择</td> 
      <td>取消选择此选项可在将任务移动到其新位置时从任务中删除所有信息。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">约束</td> 
      <td> <p>任务限制被设置为“尽可能早”或“尽可能晚”，基于项目计划模式设置。</p> <p> 选中后，任务的当前限制将随任务转移。 </p> 
      <p>注：在将具有日期特定约束的任务移动或复制到另一个项目时，如果任务的约束日期在新项目日期之外，则任务约束会更改为尽可能早或尽可能迟，或者调整项目的计划起始日期或计划完成日期。

   以下是特定于日期的约束示例：
   <ul>
      <li> 开始于</li>
      <li> 必须完成时间</li>
      <li> 开始时间不早于</li>
      <li> 开始时间不晚于</li>
      </ul>

   有关详细信息，请参阅<a href="../../../manage-work/tasks/task-constraints/task-constraint-overview.md" class="MCXref xref">任务约束概述</a>。</p> </td>
   </tr> 
     <tr> 
      <td role="rowheader">分配</td> 
      <td> <p>将从任务中删除所有分配。 </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">审批流程</td> 
      <td><p>所有审批流程都将从任务中删除。</p>
      <p>将任务从旧版Workfront存储项目移动到Adobe云存储项目时，此选项被取消选择并且不可用。</p></td> 
     </tr> 
     <tr> 
      <td role="rowheader">进度</td> 
      <td>任务状态被设置为“新建”。 否则，将保留现有任务状态。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">财务信息</td> 
      <td>删除任务的财务信息，Workfront将任务成本类型更新为无成本，任务收入类型更新为不可记帐。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">所有前置任务</td> 
      <td> <p>选中后，当您将任务移动到另一个项目时，依赖关系会变为跨项目前置任务。 </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">文档</td> 
      <td> <p>附加到任务的文档不会转移到已移动的任务。 这包括版本、验证和链接文档。</p> <p>这不包括文档审批。 移动任务时绝不能移动文档审批。</p> 
      <p>注意：如果您选择不随任务移动文档，则文档将被删除并放入回收站30天。 管理员可以恢复它们，它们将在移动的任务上恢复。 </p>

   <p>如果任务在移动后被删除，则恢复文档将放置在恢复它们的管理员用户页面的“文档”区域中。</p>

   <p>将任务从旧版Workfront存储项目移动到Adobe云存储项目时，此选项被取消选择并且不可用。 文档将保留在原始项目中。</p>

   </td> 
     </tr> 
     <tr> 
      <td role="rowheader">提醒通知</td> 
      <td>任务提醒未传输到已移动的任务。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">费用</td> 
      <td>任务记录的费用未转移到已移动的任务。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">权限</td> 
      <td> <p>Workfront会删除任务的“共享”列表中显示的所有实体的名称。 </p> </td> 
     </tr> 
    </tbody> 
   </table>



1. （可选）在&#x200B;**Select父项**&#x200B;部分中，选择目标项目中将成为所移动任务的父级的任务。

   >[!TIP]
   >
   >当选择在列表中移动多个任务时，所有选定任务都会成为选定父级的子级。

   通过执行以下操作之一，为父级Select：

   * 在任务列表中，选择项目计划中的父项之一。
   * 单击搜索图标![搜索图标](assets/search-icon.png)并按名称搜索父任务。

   任务将显示在列表中。

   使用搜索功能![&#128279;](assets/select-parent-when-moving-tasks-with-search-functionality-nwe-350x110.png)移动任务时，Select父任务

   >[!NOTE]
   >
   >如果不选择父任务，则任务将作为主任务而不是子任务移动，并放置在目标项目的任务列表的末尾。

1. 单击&#x200B;**移动任务**。 任务将作为子任务移至父任务或项目的最后一个任务移至指定项目。
