---
user-type: administrator
product-area: system-administration;setup
title: 配置预建的AI协作者
description: 作为Adobe Workfront管理员，您可以配置来自Adobe的预构建AI协作者（如请求查看者）作为工作代理，用户可以将其分配给任务和问题。
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '756'
ht-degree: 3%
---
# 配置预建的AI协作者

<div class="preview">此页面上高亮显示的信息是指尚未普遍可用的功能。 它仅在“预览”环境中对所有客户可用。</div>

## 概述

预先构建的AI协作者是Adobe中现成的工作代理，这些工作代理经过设置以执行特定工作，例如检查请求中缺少的信息。 它们作为Adobe本机工作代理提供，因此您无需在外部平台中配置代理或提供外部平台凭据。

配置工作代理时，可以选择预构建的协作器作为代理的源。 然后，您可以命名工作代理，设置其访问级别，并选择可以执行的操作。 用户将配置的工作代理分配给任务或问题，其方式与分配任何其他工作代理相同。 用户无需知道代理是预建的协作者。

有关工作代理和其他AI协作器类型的详细信息，请参阅[配置AI协作器](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md)。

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
   <td>[!UICONTROL 系统管理员]或组管理员</td> 
  </tr> 
  </tbody> 
</table>

有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

<!--
becky check me: Updated the steps below for the new Add Collaborator page. Confirm that the Adobe Native cards and the Ready to use toggles are how an administrator turns on a prebuilt collaborator, and confirm the Ready to use list.
-->

## 先决条件

贵组织必须启用Adobe CX Coworker。 有关详细信息，请参阅[Workfront中的CX Enterprise Coworker概述](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。

## 配置预建的AI协作器

### 在生产环境中

在配置工作代理时，您可以配置预建的AI协作器。 在&#x200B;**选择代理的原点**&#x200B;区域，选择&#x200B;**Adobe Native**，然后从下面的列表中选择要使用的预建Collaborator。

有关完整步骤，请参阅[在生产环境中配置工作代理](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-work-agent-in-workfront)。

### 在“预览”环境中

<div class="preview">

从&#x200B;**添加协作者**&#x200B;页面打开预建的AI协作者。 在&#x200B;**Adobe Native Collaborators**&#x200B;下，单击要配置的协作者，如&#x200B;**请求审阅者**&#x200B;或&#x200B;**CX Enterprise Coworker**。 一些预建协作者列在&#x200B;**准备使用**&#x200B;下，您可以在其中通过切换打开它们。

有关“详细信息”和“触发器”区域的步骤，请参阅[在预览环境中配置Collaborator](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)。

</div>

配置Collaborator后，用户可以将其分配给任务或问题。 有关详细信息，请参阅[使用工作代理](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)。

## 可用的预建AI协作者

### CX Enterprise Coworker {#cx-enterprise-coworker}

使用Adobe CX Enterprise Coworker完成工作请求。

有关详细信息，请参阅[Workfront中的CX Enterprise Coworker概述](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。

### 请求查看者 {#request-reviewer}

请求查看者检查请求的详细信息、自定义表单和附件，以查找缺少或不一致的信息。 它发布反馈或在获得用户批准的情况下进行更改。

有关详细信息，请参阅[请求审阅者](/help/quicksilver/ai-in-workfront/ai-collaborators/request-reviewer.md)。

>[!NOTE]
>
>您可以在创建规则时为传送规则分配“请求查看者”，但以后不能进行分配。

<!--
becky check me: Added the next section for the Ready to use collaborators, which are in Preview. Please check:
1. The four collaborators and their descriptions. The descriptions come from the Add Collaborator page cards, combined with earlier source descriptions.
2. The Requirement lines. They came from earlier sources (Context Carrier, Production Specialist, Version Comparer, Metadata Manager). Confirm they are still accurate.
3. The Context Summarizer was called Context Carrier and Campaign Summarizer in earlier sources. Confirm that they are the same collaborator.
4. The steps for turning on and using each collaborator are not documented yet (the previous "Steps to be added" placeholders were removed from the visible text). The only information is that you turn each one on with a toggle on the Add Collaborator page.
5. Whether more Ready to use collaborators display below the screenshot, such as the Resource PTO Detector (still commented out below).
-->

## 准备使用AI协作者

<div class="preview">

以下AI协作者可使用。 在&#x200B;**添加Collaborator**&#x200B;页面的&#x200B;**准备使用**&#x200B;区域，为要使用的协作者打开切换开关。

### 上下文摘要生成器 {#context-summarizer}

上下文汇总程序汇总对Workfront Planning记录的更改，并将汇总发布到该记录的连接项目。 它让短暂的信息流向下游流动，因此上下文不会分散。 它有助于记录经理和项目经理使项目团队保持最新状态，而无需编写报告。

要求：Workfront项目和Workfront计划项目必须连接到Planning记录。 必须触发上下文摘要生成器才能运行。

有关详细信息，请参阅[上下文摘要生成器](/help/quicksilver/ai-in-workfront/ai-collaborators/context-summarizer.md)。

### 生产专家 {#production-specialist}

生产专家可以生成所需大小的图像，因此设计人员不必手动调整图像大小。 它根据任务描述中的规范调整上传图像的大小。

要求：用户必须将生产专家分配给任务或问题。

有关详细信息，请参阅[生产专家](/help/quicksilver/ai-in-workfront/ai-collaborators/production-specialist.md)。

### 版本比较器 {#version-comparer}

版本比较器比较文档的两个版本，以便项目团队可以更快地移动内容，而不是手动发现差异。 它将最新文档版本与先前版本进行比较，并将注释与更改摘要进行比较。

要求：文档必须具有多个版本。

有关详细信息，请参阅[版本比较器](/help/quicksilver/ai-in-workfront/ai-collaborators/version-comparer.md)。

### 元数据管理器 {#metadata-manager}

元数据管理器可帮助营销团队在工作时查找、标记和标记文档，而不是在工作流程后期查找、标记和标记文档。 它建议可搜索的图像元数据，然后在用户批准后应用它。

要求：上传文档时，元数据管理器可用。 用户必须从工具栏中触发它。

有关详细信息，请参阅[元数据管理器](/help/quicksilver/ai-in-workfront/ai-collaborators/metadata-manager.md)。

</div>

<!--
### Resource PTO Detector {#resource-pto-detector}

The Resource PTO Detector helps project teams make sure delivery isn't affected by time off, by identifying tasks assigned to people who are out of office.

Requirements: Tasks must be assigned, and PTO must be logged in Workfront.

Steps to be added.
-->
