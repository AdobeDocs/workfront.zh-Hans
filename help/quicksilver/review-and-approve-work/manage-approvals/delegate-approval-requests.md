---
product-area: projects
navigation-topic: approvals
title: 委托审批请求
description: 委托审批请求允许您分配另一个用户来审批您的请求一段时间，例如，如果您将在休假时不在办公室。
author: Courtney
feature: Work Management, Digital Content and Documents
exl-id: 01b76dd5-98cb-4f0d-97ff-7e665f843a9c
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/NaHz1Kof1NTCYBST3qhAy-K8BQZKvqOoI1VCEyA2yXM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b2851ec8394a87b9ea4c73950c170bcb73aeb2e1
workflow-type: tm+mt
source-wordcount: '1499'
ht-degree: 1%
---
# 委托审批请求

{{highlighted-preview}}

您可以在外出时临时委派分配给您的工作。 您可以委派任务和问题分配，也可以委派审批请求。 本文介绍了如何委托审批请求。 有关委派任务和问题分配的信息，请参阅[委派任务和问题](../../manage-work/delegate-work/how-to-delegate-work.md)。

您可以委托以下类型的审批，而不管该审批是如何分配给您的（无论是直接分配给您，还是分配给您所属的团队或您的工作角色）：

* 项目审批
* 任务审批
* 问题审批
* <span class="preview">文档审批</span>

您无法委派时间表、文档或验证审批。 <span class="preview">在“预览”环境中，您现在可以委托文档审批。</span>

>[!NOTE]
>
>为了确保与您计划委派审批的日期不会出现任何不一致，我们建议用户配置文件的时区与计划的时区相匹配。 有关更多信息，请参阅以下文章：
>
>* [创建计划](../../administration-and-setup/set-up-workfront/configure-timesheets-schedules/create-schedules.md)
>* [编辑用户配置文件](../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md)
>

## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。

<table style="table-layout:auto"> 
 <col> 
 </col> 
 <col> 
 </col> 
 <tbody> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront 包</p></td> 
   <td> <p>“任一”</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront许可证</p></td> 
   <td>
   <p>浅色或更高</p>
   <p>审核或更高</p> 
   </td> 
  </tr> 
 </tbody> 
</table>

有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 了解委托审批的用户访问权限

在指定的审批期间，您向其委托审批请求的用户具有以下能力：

* 可以批准或拒绝未做出决策的现有审批请求
* 可以批准和拒绝在指定时间段内收到的新批准请求
* 被授予对等待审批对象的查看权限

  >[!NOTE]
  >
  >Adobe Workfront管理员可以限制用户访问某些对象类型。 当用户无权访问某个对象类型并且该类型的审批委托给用户时，用户对该对象没有“查看”权限。 但是，用户仍然可以批准或拒绝来自&#x200B;**主页**&#x200B;页面的审批请求，如[审批工作](../../review-and-approve-work/manage-approvals/approving-work.md)中所述。\
  >例如，用户A属于组A。Workfront管理员已限制组A的访问权限，以便该组中的用户无法查看Workfront中的任务。 如果任务审批请求委托给用户A，则用户A无法查看与审批关联的任务。 但是，用户A可以从主页批准或拒绝审批请求。

  有关Workfront管理员如何在设置中限制对对象类型的访问的信息，请参阅[创建或修改自定义访问级别](../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md)。 

审批委托停止或被取消后，指定为审批者的用户：

* 不再具有审批需要审批的项目的工作的权限
* 继续拥有对工作项的查看权限\
  通过审批委派被授予对象查看权限的用户仍保留该查看权限，即使审批委派停止或被撤回后也是如此。 要移除在委托审批期间用户有权访问的任何对象的“查看”访问权限，您必须转到该对象并直接从该对象移除访问权限。

<div class="preview">

## 在预览中了解委派文档审批的用户访问权限

在委派期间，您委派的用户可以为您的文档审批执行以下操作：

* 对现有文档批准做出决策并审核分配给您的请求，包括您已做出决策的请求。
* 对委派期间收到的新文档审批和审阅请求做出决策。
* 查看等待您批准的文档。
* 从“我的审批”小组件、文档详情页面或摘要面板中执行操作。

他们只能执行对您的角色可用的操作：

* 如果您是批准者，则可以选择“批准”、“批准并更改”或“需要工作”。
* 如果您是审阅人，则可以选择“完成审阅”。 他们无法对文档做出批准决定。

用户做出的决策被视为您的决策，因此在您离开时，您的文档审批将继续进行。 返回后，您可以复查他们的决策，并根据需要更改或撤消其中的任何决策。

在审批工作流中，委托的决策同时显示这两个名称，以便您查看代表您做出每个决策的人员。

委派停止后，被委派的用户无法再对您的文档审批做出或更改决策，包括他们已打开的审阅。 他们保留对通过委派获得访问权限的文档的查看访问权限。 要删除此访问权限，请从每个文档中删除它。

>[!IMPORTANT]
>
>这不适用于验证审批。 无法委托验证审批，并且被委托文档审批的用户无权访问验证审批。


</div>

## 将您的审批委派给其他用户 {#delegate-your-approvals-to-another-user}

您可以委托以下类型的审批，而不管该审批是如何分配给您的（无论是直接分配给您，还是分配给您所属的团队或您的工作角色）：

* 项目审批
* 任务审批
* 问题审批
* <span class="preview">文档审批</span>

您无法委派时间表、文档或验证审批。 <span class="preview">在“预览”环境中，您现在可以委托文档审批。</span>

委派审批时请考虑以下事项：

* 当您委托审批时，将委托所有审批。 您不能委托单个审批请求。
* 您只能将审批委派给一个用户；不能同时将审批委派给多个用户。\
  所有项目、任务、问题和<span class="preview">文档</span>的所有审批都委托给您指定的用户。
* 最多5个用户可以同时将审批委派给同一用户。 换言之，不能将单个用户同时指定为5个以上用户的临时批准者。
* 有关批准的活动显示在更新>系统活动选项卡上。 委托审批的用户和被委托审批的用户都会收到有关审批活动的电子邮件通知。


### 从主页区域委托审批


要将审批委派给其他用户，请执行以下操作：

1. 单击右上角的&#x200B;**[!UICONTROL 主菜单]** ![主菜单图标](assets/main-menu-icon.png)，然后单击&#x200B;**[!UICONTROL 主页]**。
1. （视情况而定）单击&#x200B;**自定义**&#x200B;以添加&#x200B;**我的审批**&#x200B;小组件。
1. 转到“我的审批”小组件，然后单击&#x200B;**委托我的审批**。

   >[!NOTE]
   >
   >Workfront管理员可以从设置区域禁用审批委托。 如果禁用审批委托，您将不会看到委托审批按钮。

   ![在主页中委托审批](assets/delegate-approvals-home.png)

1. 在“委托我的审批”部分指定以下信息：

   * **名称**：开始键入要向其委派审批的用户名称，然后在名称出现在下拉菜单中时单击该名称。
   * **开始日期**： Select开始转发审批的日期。 转发从您选择的日期的凌晨12:00开始。\
     开始日期必须是当前日期或将来日期。
   * **结束日期**：执行以下操作之一：
     * Select停止转发审批的日期。 转发在您选择的日期晚上11:59结束。
     * Select **没有结束日期**&#x200B;可将Workfront配置为无限期委派审批。

1. 单击&#x200B;**保存**。

### 从您的用户配置文件委托审批

1. 单击左侧面板中的&#x200B;**主菜单**&#x200B;图标> **您的姓名** > **休息时间**。
1. 单击&#x200B;**委托审批**。

   >[!NOTE]
   >
   >Workfront管理员可以从设置区域禁用审批委托。 如果禁用审批委托，您将不会看到委托审批按钮。

1. 在“委托我的审批”部分指定以下信息：

   * **名称**：开始键入要向其委派审批的用户名称，然后在名称出现在下拉菜单中时单击该名称。
   * **开始日期**： Select开始转发审批的日期。 转发从您选择的日期的凌晨12:00开始。\
     开始日期必须是当前日期或将来日期。
   * **结束日期**：执行以下操作之一：
     * Select停止转发审批的日期。 转发在您选择的日期晚上11:59结束。
     * Select **没有结束日期**&#x200B;可将Workfront配置为无限期委派审批。

## 更新或停止审批委托 {#update-or-stop-an-approval-delegation}

1. 单击右上角的&#x200B;**[!UICONTROL 主菜单]** ![主菜单图标](assets/main-menu-icon.png)，然后单击&#x200B;**[!UICONTROL 主页]**。
1. （视情况而定）单击&#x200B;**自定义**&#x200B;以添加&#x200B;**我的审批**&#x200B;小组件。

1. 转到“我的审批”小组件，然后单击&#x200B;**编辑委派**。
   ![编辑委派](assets/edit-delegations.png)
<!--
   Or

   If your system or group administrator enabled task and issue delegation, click **Edit delegation**, then click **Delegate approvals**.
   -->

1. （视情况而定）执行以下任一操作：

   * 要更新现有的审批委托：更改显示的信息，然后单击&#x200B;**保存**。

   * 要停止现有委派：单击&#x200B;**停止委派**，然后单击&#x200B;**停止委派**&#x200B;进行确认。

## 查看委托的审批 {#view-delegated-approvals}

在“我的审批”小组件中，您只能查看以下类型的审批委托：

* 项目审批
* 任务审批
* 问题审批
* <span class="preview">文档审批</span>

要查看委托的审批，请执行以下操作：

1. 单击右上角的&#x200B;**[!UICONTROL 主菜单]** ![主菜单图标](assets/main-menu-icon.png)，然后单击&#x200B;**[!UICONTROL 主页]**。
1. （视情况而定）单击&#x200B;**自定义**&#x200B;以添加&#x200B;**我的审批**&#x200B;小组件。
1. 在&#x200B;**我的审批**&#x200B;构件中，单击&#x200B;**筛选器**&#x200B;下拉菜单，然后单击&#x200B;**委托审批**。\
   委托给您的所有审批都会显示在列表中。 <span class="preview">委托文档审批显示委托给您的用户的名称。</span>
