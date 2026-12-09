---
product-area: projects
navigation-topic: manage-issues
title: 移动问题
description: 您可以在项目和任务之间移动问题。
author: Alina
feature: Work Management
exl-id: 8ab9be3e-0412-43d9-ad1e-75c43613fa82
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/lGDC7Da-QD5o3ItkgZ96T2el-yLo-j1hzzzMz0cj5mw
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
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '1054'
ht-degree: 2%
---
# 移动问题

<!--Audited: 12/2024-->

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

您可以在以下对象之间移动问题：

* 从项目到另一个项目
* 从任务到同一项目或其他项目中的另一个任务
* 从任务到项目或到另一个项目
* 从项目到同一项目中的任务或其他项目中的任务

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
   <td> 
   <ul><li>参与者或更高版本</li>
   <li>轻度或以上可在项目的问题部分中移动问题</li></ul>
   或：
   <ul>   <li><p>请求或更高版本</p></li>
   <li><p>查看或更高许可证以移动项目问题分区中的问题。</p></li></ul>   
     </td> 
  </tr> 
  <tr> 
   <td role="rowheader">访问级别配置</td> 
   <td> <p>编辑对问题的访问权限</p> <p>查看或更高权限的项目和任务</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">对象权限</td> 
   <td> <p>管理问题的权限</p> <p>通过添加问题的功能，向将问题移动到的项目分配权限。</td> 
  </tr> 
 </tbody> 
</table>

*有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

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
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>New:</p> 
   <ul><li>Contributor or higher</li>
   <li>Light or higher to move issues in the Issues section of a project</li></ul>
   <p>Current:</p>
   <ul>
   <li><p>Request or higher</p></li>
   <li><p>Review or higher license to move issues in the Issues section of a project.</p></li></ul>   
     </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>Edit access to Issues</p> <p>View or higher access to Projects and Tasks</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to the issue</p> <p>Contribute permissions to the item where you are moving the issue with the ability to Add Issues.</td> 
  </tr> 
 </tbody> 
</table>
-->

## 有关移动问题的注意事项

移动包含文档或与请求队列关联的问题时，请考虑以下事项：

* 您的系统或组管理员可能会阻止您移动已记录小时数的问题，具体取决于他们如何在“设置”区域中配置“允许用户移动已记录小时数任务和问题”首选项。 有关信息，请参阅[配置系统范围的任务和问题首选项](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/set-task-issue-preferences.md)。

* **当问题与请求队列关联时：**&#x200B;当您将问题移动到另一个对象并且该问题与请求队列关联时，移动的问题不再与第一个问题源自的原始队列关联。
* **当文档附加到问题时：**&#x200B;当您将问题移动到另一个对象并且该问题具有附加的文档时，该文档、其版本和验证也移动到新问题。 与文档关联的任何审批都不会移动。
* **当问题链接到文档或文件夹时：**&#x200B;当您移动具有链接到Google Drive等第三方服务的文档或文件夹的问题时，指向文档的链接将随问题一起移动。
* **当在具有不同存储类型的项目之间移动问题时**：您可以将问题从旧版Workfront存储项目移动到Adobe云存储项目。 您无法将问题从Adobe云存储项目移至旧版Workfront存储项目。 您的Workfront实例可能没有这两种类型的文档存储。

  有关详细信息，请参阅[Adobe云存储的不同之处](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)中的[对象可移植性](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability)。

* **将问题从旧版Workfront存储项目移动到Adobe云存储项目时**：

  * 评论、自定义字段和分配会随问题移动。
  * 文档、文件夹、验证和批准工作流保留在原始项目中。
  * 已删除工作审批和解析对象链接。
  * 注释上的文档附件将被删除。

  如果Workfront的名称不遵循Adobe cloud storage命名规则，则会自动重命名问题。

  有关详细信息，请参阅[Adobe云存储的不同之处](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)中的[对象命名规则](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules)。

## 在列表中移动问题

您可以从问题列表或问题报告中移动一个或多个问题。

1. 转到包含要移动的一个或多个问题的项目。

   或

   转到问题报告。

1. 如果您选择转到项目，请单击左侧面板中的&#x200B;**问题**。
1. Select要移动的一个或多个问题，然后单击问题列表顶部的&#x200B;**更多菜单**，然后单击&#x200B;**移至**。

   ![复制并移动到链接](assets/copy-and-move-to-links-for-issue-in-a-list-nwe-350x119.png)

1. 继续移动问题，如从步骤2开始的[移动单个问题](#move-a-single-issue)部分中所述。

## 移动单个问题 {#move-a-single-issue}

您可以在查看时移动一个问题。

### 移动单个问题

1. 转到要移动的问题，单击问题名称右侧的&#x200B;**更多**&#x200B;菜单![更多](assets/more-icon.png)，然后单击&#x200B;**移至**。

   ![在问题级别移动](assets/nwe-move-at-issue-level-highlighted-350x579.png)

   显示&#x200B;**移动问题**&#x200B;框。

   ![移动问题框](assets/move-issue-box-nwe-350x280.png)

1. 在&#x200B;**Select目标项目**&#x200B;部分中，指定要将问题移动到的项目的名称。 默认显示当前项目的名称。

   >[!TIP]
   >
   >列表中仅显示100个项目。

1. （视情况而定）如果您无权将问题移动到项目，请单击&#x200B;**请求访问权限**。
1. （视情况而定）如果您有权将问题添加到目标项目上的任务之一，请继续移动选定目标项目上的问题而不请求访问权限。

   ![移动问题并请求访问权限](assets/move-issue-request-access-from-project-nwe-350x118.png)

   >[!TIP]
   >
   >如果所选项目处于未决批准、已完成或终止状态，且Workfront管理员阻止向这些项目添加问题，则会显示类似消息。 有关详细信息，请参阅[配置系统范围的项目首选项](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md)。

1. （可选）在&#x200B;**选项**&#x200B;部分中，取消选择下表中列出的任何项，以将其从移动的问题中删除。 默认情况下，将选择所有选项。

   >[!IMPORTANT]
   >
   >取消选择“选项”列表中的项目会导致数据丢失。 来自现有问题的信息将被删除并且无法恢复。

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">全部选择</td> 
      <td>取消选择此选项可在将问题移动到新位置时，从问题中删除所有信息。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">分配</td> 
      <td>删除分配给问题的用户、工作角色或团队。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">进度</td> 
      <td>删除问题的完成百分比（如果有）。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><p>文档</p></td> 
      <td> <p>删除文档选项卡中的所有内容，包括文档版本、链接的文档和文件夹。

   <b>注意</b>

   如果您选择不移动存在此问题的文档，这些文档将被删除并放入回收站30天。 管理员可以恢复它们，它们将在移动的问题上恢复。

   如果问题在移动之后被删除，则恢复的文档将放置在恢复这些文档的管理员用户页面的“文档”区域中。
   <br> </p>
   <p>将问题从旧版Workfront存储项目移动到Adobe云存储项目时，此选项被取消选择并且不可用。 文档将保留在原始项目中。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">权限</td> 
      <td>删除与问题共享的实体。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">更新</td> 
      <td>从问题的更新部分删除注释。</td> 
     </tr> 
    </tbody> 
   </table>


1. （可选）在&#x200B;**Select任务**&#x200B;部分中，选择要将问题移动到的任务。
1. 单击&#x200B;**移动问题**&#x200B;或&#x200B;**移动问题**（如果您在列表中选择了多个问题）。

   移动的问题将添加到指定项目。




