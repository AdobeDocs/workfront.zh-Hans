---
user-type: administrator
product-area: system-administration;setup
title: 生产专家
description: 了解作为预建AI Collaborator的生产专家如何根据任务描述中的规范调整上传图像的大小。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '461'
ht-degree: 4%
---
# 生产专家

<div class="preview">本页上的信息介绍了尚未公开发布的功能。 它仅在“预览”环境中对所有客户可用。</div>

生产专家是一个预先构建的AI协作者，可生成所需各种大小的图像，因此设计人员不必手动调整图像大小。 它根据任务描述中的规范调整上传图像的大小。

有关预建AI协作者的详细信息，请参阅[配置预建AI协作者](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md)。

## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] 包</td> 
   <td><p>Select、Prime或Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] 许可证</td> 
   <td><p>[!UICONTROL 标准版]</p></td> 
  </tr> 
  <tr> 
   <td>访问级别配置</td> 
   <td><p>您必须是[!UICONTROL 系统管理员]或组管理员才能配置生产专家。</p><p>使用生产专家无需特定的访问级别。</p></td> 
  </tr> 
  </tbody> 
</table>

有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 先决条件

<!--
becky check me: Added the Firefly entitlement and credits and Coworker prerequisites from the Slack thread in #ai-collaborators (Dec 11). Confirm the wording of "Firefly entitlement and credits", which is not used elsewhere in the docs.
-->

* 必须先由Workfront管理员启用生产专家，然后才能使用它。
* 您的组织必须使用新的文档体验。 有关详细信息，请参阅[Adobe云存储概述](/help/quicksilver/review-and-approve-work/esm-overview.md)。
* 贵组织必须拥有Adobe Firefly权利和Adobe Firefly积分。
* 贵组织必须启用Adobe CX Coworker。 有关详细信息，请参阅[Workfront中的CX Enterprise Coworker概述](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。
* 您必须拥有足够的CX Enterprise Coworker积分，才能执行生产专家使用的操作。

## 配置生产专家

要启用生产专家，请执行以下操作：

{{step-1-to-setup}}

1. 在左侧导航中，单击&#x200B;**AI协作者**。
1. 单击屏幕右上角的&#x200B;**新建Collaborator**。
1. 在&#x200B;**添加Collaborator**&#x200B;页面的&#x200B;**准备使用**&#x200B;区域，打开&#x200B;**生产专家**&#x200B;切换开关。

有关“添加Collaborator”页面的详细信息，请参阅[在预览环境中配置Collaborator](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)。

## 使用生产专家

要让生产专家创建一个或多个图像的调整大小的版本，请执行以下操作：

1. 创建任务。
1. 在任务的&#x200B;**描述**&#x200B;字段中，输入每个映像的尺寸，以及生产专员所需的任何其他详细信息。
1. 在任务的&#x200B;**文档**&#x200B;区域中，附加要调整大小的图像。
1. 执行下列操作之一：

   * 将生产专家分配给任务。 有关为任务分配协作者的信息，请参阅[使用工作代理](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)。
   * 在任务的&#x200B;**更新**&#x200B;区域中，键入&#x200B;**@**，选择生产专家，然后提交更新。

   生产专家需要3 - 5分钟才能运行，并在更新区域发布其状态。

1. （视情况而定）如果生产专家需要更多信息，它会在更新区域发帖。 回复帖子并提供所需信息。

   生产专家在更新区域列出了对图像的计划更改。

   然后，生产专家按照任务中列出的大小创建附加图像的调整大小版本。
