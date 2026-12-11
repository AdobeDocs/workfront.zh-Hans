---
user-type: administrator
product-area: system-administration;setup
title: 请求查看者
description: 了解请求查看者（一个预构建的AI协作者）如何检查请求中是否缺少信息、信息不明确或不一致。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 4122da6486db9acb0d3cddb9b6bd39cbc6fd8198
workflow-type: tm+mt
source-wordcount: '529'
ht-degree: 3%
---
# 请求查看者

<div class="preview">本页上的信息介绍了尚未公开发布的功能。 它仅在“预览”环境中对所有客户可用。</div>

请求查看者是一个预构建的AI协作者，用于检查请求的详细信息、自定义表单和附件，以查找缺失、不明确或不一致的信息。 它发布反馈或在获得用户批准的情况下进行更改。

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
   <td><p>您必须是[!UICONTROL 系统管理员]或组管理员才能配置请求查看者。</p><p>使用“请求查看者”无需特定的访问级别。</p></td> 
  </tr> 
  </tbody> 
</table>

有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 先决条件

* 贵组织必须启用Adobe CX Coworker。 有关详细信息，请参阅[Workfront中的CX Enterprise Coworker概述](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。
* 您必须拥有足够的CX Enterprise Coworker积分，才能执行请求审阅者使用的操作。

## 配置请求查看者

{{step-1-to-setup}}

1. 在左侧导航中，单击&#x200B;**AI协作者**。
1. 单击屏幕右上角的&#x200B;**新建Collaborator**。
1. 在&#x200B;**添加协作者**&#x200B;页面的&#x200B;**Adobe Native Collaborators**&#x200B;下，单击&#x200B;**请求审阅者**。
1. 在&#x200B;**AI协作者名称**&#x200B;字段中，输入协作者的名称。 这是出现在任务可用被分配人列表中的名称。
1. 在&#x200B;**AI Collaborator描述**&#x200B;字段中，输入该协作者用途或所执行操作的描述。
1. 在&#x200B;**访问级别**&#x200B;字段中，选择此协作者的访问级别。 此访问级别控制协作者可以执行的操作，与访问级别控制用户可以执行操作的方式相同。
1. （可选）在&#x200B;**组**&#x200B;字段中，选择与协作者关联的组。

   >[!NOTE]
   >
   >如果您是组管理员，则此字段仅显示您是其管理员的组。 组管理员必须至少选择一个组。

1. 在&#x200B;**触发器**&#x200B;区域，查看协作者何时开始执行为其分配的任务或问题。 默认情况下，协作者会在分配时启动，并且工作准备开始。 要更改此设置，请单击&#x200B;**编辑**&#x200B;图标并选择触发器。 有关详细信息，请单击&#x200B;**这些触发器的工作方式**。
1. 单击&#x200B;**保存**。

   >[!NOTE]
   >
   >您无需为请求查看者提供外部平台凭据。 打开它后，大约需要30秒来进行配置。 此时将显示一个旋转图标，直到协作者准备就绪。

有关“添加Collaborator”页面和其他协作者类型的详细信息，请参阅[在预览环境中配置Collaborator](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)。

## 使用请求查看者

要让“请求查看者”检查请求，请执行以下操作：

1. 转到要审阅的请求。
1. 将请求查看者分配给请求。 有关分配协作者的信息，请参阅[使用工作代理](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)。

   请求审阅者将在请求的&#x200B;**更新**&#x200B;区域张贴其结果。 结果列表信息缺失或不匹配。
1. （可选）在&#x200B;**更新**&#x200B;区域回复请求查看者的消息。

   请求审阅者会根据您的回复更新请求。
