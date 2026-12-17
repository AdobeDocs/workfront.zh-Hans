---
user-type: administrator
product-area: system-administration;setup
title: 元数据管理器
description: 了解元数据管理器（预建的AI协作器）如何建议可搜索的图像元数据，然后在用户批准后应用它。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '448'
ht-degree: 4%
---
# 元数据管理器

<div class="preview">本页上的信息介绍了尚未公开发布的功能。 它仅在“预览”环境中对所有客户可用。</div>

元数据管理器是一个预建的AI协作器，可帮助营销团队在工作进行中查找、标记和标记文档，而不是在工作流程的后期查找、标记和标记文档。 它建议可搜索的图像元数据，然后在用户批准后应用它。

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
   <td><p>您必须是[!UICONTROL 系统管理员]或组管理员才能配置元数据管理器。</p><p>使用元数据管理器不需要特定的访问级别。</p></td> 
  </tr> 
  </tbody> 
</table>

有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 先决条件

* 元数据管理器必须先由Workfront管理员启用，然后才能使用。
* 您的组织必须使用新的文档体验。 有关详细信息，请参阅[Adobe云存储概述](/help/quicksilver/review-and-approve-work/esm-overview.md)。
* 贵组织必须启用Adobe CX Coworker。 有关详细信息，请参阅[Workfront中的CX Enterprise Coworker概述](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。
* 您必须拥有足够的CX Enterprise Coworker积分，才能执行元数据管理器使用的操作。

## 配置元数据管理器

要打开元数据管理器，请执行以下操作：

{{step-1-to-setup}}

1. 在左侧导航中，单击&#x200B;**AI协作者**。
1. 单击屏幕右上角的&#x200B;**新建Collaborator**。
1. 在&#x200B;**添加Collaborator**&#x200B;页面的&#x200B;**准备使用**&#x200B;区域，打开&#x200B;**元数据管理器**&#x200B;切换开关。

有关“添加Collaborator”页面的详细信息，请参阅[在预览环境中配置Collaborator](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)。

## 使用元数据管理器

上传文档时，元数据管理器可用。 用户必须从工具栏中触发它。

要生成元数据，请执行以下操作：

1. 转到包含要为其生成元数据的文档的文档列表。
1. 单击以选择要为其生成元数据的每个文档。
1. 在靠近屏幕底部的蓝色栏中，单击&#x200B;**生成元数据**。

   为文档生成元数据。 元数据管理器将自定义表单附加到文档，并向文档添加一个更新，用于描述添加的元数据。

   此外，还会向文档所属的父对象的“更新”区域发布注释。 此更新会列出指向受影响文档的链接，并标记运行元数据生成的用户。

1. 查看文档更新中发布的元数据。

1. 要调整或优化元数据，请回复在文档上发布的更新。 元数据管理器将根据您的回复执行操作。

