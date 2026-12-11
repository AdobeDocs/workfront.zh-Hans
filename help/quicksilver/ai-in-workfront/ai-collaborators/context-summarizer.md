---
user-type: administrator
product-area: system-administration;setup
title: 上下文摘要生成器
description: 了解上下文摘要生成器（预建AI协作器）如何汇总Workfront Planning记录并将摘要作为更新发布到其连接的Workfront对象上。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 391526087eb10492afff0d4e9e329533fb98a9c7
workflow-type: tm+mt
source-wordcount: '388'
ht-degree: 4%
---
# 上下文摘要生成器

<div class="preview">本页上的信息介绍了尚未公开发布的功能。 它仅在“预览”环境中对所有客户可用。</div>

上下文摘要生成器是一个预建的AI Collaborator，它汇总Workfront Planning记录并将摘要作为更新发布到其连接的Workfront对象中。 每次汇总Planning记录时，连接的对象都会收到有关更改的更新。 这样可使简短的信息顺流而下，从而不会在Workfront Planning和Workfront之间丢失上下文。

有关预建AI协作者的详细信息，请参阅[配置预建AI协作者](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md)。

## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] 包</td> 
   <td><p>任何工作流包和任何计划包</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] 许可证</td> 
   <td><p>[!UICONTROL 标准版]</p></td> 
  </tr> 
  <tr> 
   <td>访问级别配置</td> 
   <td><p>您必须是[!UICONTROL 系统管理员]或组管理员才能启用上下文摘要生成器。</p></td> 
  </tr> 
  </tbody> 
</table>

有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 先决条件

* 必须先启用上下文摘要生成器，然后才能使用它。

  有关说明，请参阅[连接记录](/help/quicksilver/planning/records/connect-records.md)
* 必须将Workfront对象连接到Workfront Planning记录，上下文摘要生成器才能使用对记录的更改来更新该对象。
* 贵组织必须启用Adobe CX Coworker。 有关详细信息，请参阅[Workfront中的CX Enterprise Coworker概述](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。
* 您必须拥有足够的CX Enterprise Coworker积分，才能执行上下文摘要生成器使用的操作。

## 启用上下文摘要生成器

要打开上下文摘要生成器，请执行以下操作：

{{step-1-to-setup}}

1. 在左侧导航中，单击&#x200B;**AI协作者**。
1. 单击屏幕右上角的&#x200B;**新建Collaborator**。
1. 在&#x200B;**添加Collaborator**&#x200B;页面的&#x200B;**准备使用**&#x200B;区域，打开&#x200B;**上下文摘要生成器**&#x200B;切换开关。

有关“添加Collaborator”页面的详细信息，请参阅[在预览环境中配置Collaborator](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)。

## 使用上下文摘要生成器

{{step1-to-planning}}

1. 单击要连接其记录的工作区。

   工作区将打开，记录类型显示为卡片。
1. 单击记录类型的卡以打开记录类型页面。
1. 单击要摘要的记录旁边的复选框。
1. 在屏幕底部的蓝色栏中单击&#x200B;**摘要更新**。

摘要（包括自上次摘要以来的任何更改）显示在Workfront对象的“更新”区域中。
