---
user-type: administrator
product-area: system-administration;setup
title: 版本比较器
description: 了解预建AI协作器“版本比较器”如何将文档的最新版本与先前版本进行比较，以及如何将注释与更改摘要进行比较。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 4%
---
# 版本比较器

<div class="preview">本页上的信息介绍了尚未公开发布的功能。 它仅在“预览”环境中对所有客户可用。</div>

版本比较器是一个预建的AI协作器，用于比较文档的两个版本，以便项目团队可以更快地移动内容，而不是手动发现差异。 它将最新文档版本与先前版本进行比较，并将注释与更改摘要进行比较。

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
   <td><p>您必须是[!UICONTROL 系统管理员]或组管理员才能配置版本比较器。</p><p>使用版本比较器不需要特定的访问级别。</p></td> 
  </tr> 
  </tbody> 
</table>

有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 先决条件

* 版本比较器必须由Workfront管理员启用，然后才能使用。
* 您的组织必须使用新的文档体验。 有关详细信息，请参阅[Adobe云存储概述](/help/quicksilver/review-and-approve-work/esm-overview.md)。
* 贵组织必须启用Adobe CX Coworker。 有关详细信息，请参阅[Workfront中的CX Enterprise Coworker概述](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。
* 您必须拥有足够的CX Enterprise Coworker积分，才能执行版本比较器使用的操作。

## 配置版本比较器

**要求：**&#x200B;文档必须具有多个版本。

要打开版本比较器，请执行以下操作：

{{step-1-to-setup}}

1. 在左侧导航中，单击&#x200B;**AI协作者**。
1. 单击屏幕右上角的&#x200B;**新建Collaborator**。
1. 在&#x200B;**添加Collaborator**&#x200B;页面的&#x200B;**准备使用**&#x200B;区域，打开&#x200B;**版本比较器**&#x200B;切换开关。

有关“添加Collaborator”页面的详细信息，请参阅[在预览环境中配置Collaborator](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)。

## 使用版本比较器

要比较文档的版本，请执行以下操作：

1. 从文档列表中，选择要比较其版本的文档。
1. 在屏幕底部的蓝色栏中，单击&#x200B;**比较版本**。

   >[!NOTE]
   >
   >您可能需要单击栏中的&#x200B;**更多**&#x200B;图标（三个圆点）以查看&#x200B;**比较版本**&#x200B;选项。

**更新**&#x200B;区域中的“版本比较器”注释包含更改内容的简短摘要。
