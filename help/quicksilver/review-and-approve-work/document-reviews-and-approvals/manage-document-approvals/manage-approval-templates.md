---
product-area: documents
navigation-topic: approvals
title: 管理审批模板
description: 创建审批模板后，您可以编辑、共享和删除这些模板。
author: Courtney
feature: Work Management, Digital Content and Documents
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
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4ba3c56fa21597952e3b9a13afa373e51b659772
workflow-type: tm+mt
source-wordcount: '506'
ht-degree: 5%
---
# 管理审批模板

创建批准模板后，可以编辑、共享或删除该模板。 系统管理员还可以编辑、删除和批量删除帐户中的任何模板，而不管该模板是由谁创建或共享的。

>[!IMPORTANT]
>
>本文内容介绍更新的文档审批功能，该功能仅适用于特定帐户。 有关标准审批流程的信息，请参阅[工作审批](/help/quicksilver/review-and-approve-work/manage-approvals/manage-approvals.md)中列出的文章。

## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 包</td> 
   <td><p>使用旧版Workfront存储管理审批的任何Workfront软件包</p>
<p>任何使用Adobe云存储管理审批的工作流包</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront许可证</td> 
   <td> <p>标准</p> 
   <p>规划</p>
   </td> 
  </tr> 
 </tbody> 
</table>

有关此表中信息的更多详细信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 编辑模板

要编辑模板，请执行以下操作：

1. 在左侧面板中，单击&#x200B;**审阅和批准** > **批准模板**。
1. Select选中要编辑的模板旁边的复选框。 页面底部会显示一个栏。
1. 单击栏中的&#x200B;**编辑**。
1. 根据需要更新模板。
1. 单击&#x200B;**保存**。

您可以编辑您创建的模板。 系统管理员可以编辑帐户中的任何模板，而不管该模板是由谁创建的。

## 共享模板

默认情况下，模板仅对创建者可见。 您可以与特定用户或组织中的每个人共享它，以便他们在请求审批时查看、编辑和使用它。

要共享模板：

1. 在左侧面板中，单击&#x200B;**审阅和批准** > **批准模板**。
1. Select中选中要共享的模板旁边的复选框。 页面底部会显示一个栏。
1. 单击栏中的&#x200B;**共享**。 将打开&#x200B;**共享审批模板**&#x200B;对话框。
1. 单击共享下拉列表，然后选择以下任一选项：

   <table>
   <tr>
   <td><strong>已与每个人共享</strong></td>
   <td>您组织中的所有用户都可以查看和使用模板。</td>
   </tr>
   <tr>
   <td><strong>仅受邀人员可访问</strong></td>
   <td>只有您和您添加的用户才能查看、编辑和使用模板。 这是新模板的默认值。</td>
   </tr>
   </table>

1. 如果您选择了&#x200B;**只有受邀人员才能访问**，请在&#x200B;**授予审批模板访问权限**&#x200B;下，使用&#x200B;**搜索人员**&#x200B;字段添加要授予访问权限的用户。
1. 单击&#x200B;**共享**。

“审批模板”列表中的“与&#x200B;**共享”列**&#x200B;显示谁有权访问每个模板。 您始终被列为模板的创建者，无法将其删除。

## 删除模板

您可以删除已创建的模板。 系统管理员可以删除或批量删除帐户中的任何模板，包括由其他系统管理员创建的模板，而不管共享设置如何。

要删除一个或多个模板，请执行以下操作：

1. 在左侧面板中，单击&#x200B;**审阅和批准** > **批准模板**。
1. Select选中一个或多个模板旁边的复选框。
1. 在页面底部的栏中，单击&#x200B;**删除**，然后确认删除。

>[!WARNING]
>
>删除模板是永久性的。 如果您是系统管理员，则您的选择可以包含您不拥有的模板。 在确认之前，请仔细查看列表，尤其是同时删除多个模板时。
