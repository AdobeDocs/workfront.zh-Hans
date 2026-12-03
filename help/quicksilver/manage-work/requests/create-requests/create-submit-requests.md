---
product-area: requests
navigation-topic: create-requests
title: 创建并提交请求
description: 在Adobe Workfront中，计划工作由项目和任务表示。 但是，您可能是在这样的环境中工作：随时都可能收到以随机请求形式出现的计划外工作。 Workfront通过使用请求队列提供了一个工作流来适应这种类型的环境。
author: Alina
feature: Work Management
exl-id: 8b023a3d-326d-4d63-9e1e-8171553a9e23
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/6meiGiiAKIASHWC5a8p7WnQ9W1JY0xL71LsUqbAAukY
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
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
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '2953'
ht-degree: 1%
---
# 创建并提交请求

<!--Audited: 03/2026-->

<!--
<p>(NOTE: Linked to the UI - do not change/ remove; THIS IS NOW SPLIT IN THREE ARTICLES>> MAKE SURE THE TRANSITION TO THE OTHER TWO IS CLEAR SINCE THIS IS LINKED TO UI)</p>
<p>(NOTE: this article is linked from Submitting Workfront Requests from Salesforce) </p>
-->

<span class="preview">此页面上高亮显示的信息引用了尚未公开的功能。 它仅在“预览”环境中对所有客户可用。 在发布到“预览”版之后，启用了“快速发布”的客户的生产环境中每月还会提供相同的功能。</span>

<span class="preview">有关快速发布的信息，请参阅[为您的组织启用或禁用快速发布](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>

在Adobe Workfront中，计划工作由项目和任务表示。 但是，您可能是在这样一种环境中工作：随时都可能以请求形式进行非计划工作。 Workfront通过使用请求队列提供了一个工作流来适应这种类型的环境。

在请求队列中创建请求后，您可以将其分配给完成请求，也可以将其转换为任务或项目。\
有关将问题转化为任务或项目的更多信息，请参阅文章[在Adobe Workfront中转化问题的概述](../../../manage-work/issues/convert-issues/convert-issues.md)。

您可以通过以下方式创建Workfront请求：

* 从头开始，如本文所述。
* 来自草稿。 有关信息，请参阅[从草稿创建请求](../../../manage-work/requests/create-requests/create-requests-from-drafts.md)。
* 从现有请求中，通过复制并提交副本。 有关信息，请参阅[复制并提交请求](../../../manage-work/requests/create-requests/copy-and-submit-requests.md)。

如果贵公司已购买Adobe Workfront Planning，您还可以通过下列方式从头开始创建Workfront Planning请求：

* 从链接到Workfront Planning请求表单。

* 从Workfront请求区域中的Workfront计划请求表单。

Planning请求在Workfront Planning中创建记录。

有关信息，请参阅本文中的[使用Workfront Planning请求表单](#create-requests-using-a-workfront-planning-request-form)创建请求。

本文介绍了如何使用Workfront请求队列创建和提交Workfront请求。

## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 包</td> 
   <td> <p>任何Workfront或工作流包</p>
   <p>必须具有任何Adobe Workfront Planning包才能创建Planning请求</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront许可证</td> 
   <td> <p>Workfront Contributor或更高版本</p>
   <p>Workfront请求或更高版本</p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">访问级别配置</td> 
   <td> <p>编辑对问题的访问权限</p>  </td> 
  </tr>  
 </tbody> 
</table>

有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 使用请求队列的先决条件

此部分中的信息介绍Workfront请求队列。 有关Planning请求表单的信息，请参阅[在Adobe Workfront Planning中创建和管理请求表单](/help/quicksilver/planning/requests/create-request-form.md)。

Workfront管理员必须先创建请求队列，并让用户可以使用它们，然后才能使用此功能。 具有Planner许可证以及项目编辑权限和特定项目管理权限的用户也可以创建请求队列。

有关如何创建请求队列的信息，请参阅文章[创建请求队列](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md)。

Workfront管理员必须创建请求队列的以下组件：

* 处于当前状态的项目，作为帮助请求队列发布。
* 队列主题。\
  有关详细信息，请参阅文章[创建队列主题](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md)。

* 路由规则。\
  有关详细信息，请参阅文章[创建路由规则](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md)。

* （可选）主题组。\
  有关详细信息，请参阅文章[创建主题组](../../../manage-work/requests/create-and-manage-request-queues/create-topic-groups.md)。

* （可选）请求自定义表单。\
  有关详细信息，请参阅文章[创建自定义表单](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)。

* （可选）请求审批流程。\
  有关详细信息，请参阅文章[为工作项创建批准流程](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md)。

## 在Workfront Web应用程序中创建请求并生成草稿

在Workfront Web应用程序中创建请求时，Workfront会先将请求另存为草稿，然后再提交。 当您选择请求队列并开始输入信息时，Workfront会立即创建草稿。

您可以继续提交请求，也可以填写现有的所有信息，然后离开该请求以稍后完成。 Workfront会保存您启动的草稿请求。

您可以在以下请求体验的以下区域找到草拟的请求：

* 新的请求体验：请求列表。 草稿是状态为“草稿”的请求。
* 旧版请求体验：请求列表的“草稿”文件夹。

>[!IMPORTANT]
>
>处理草稿时请考虑以下事项：
>
>* 当您从第三方应用程序提交草稿请求时，Workfront不会创建草稿请求，例如，通过电子邮件将其发送到Workfront，或使用任何其他应用程序创建它们。 当您从Workfront Web应用程序外部提交请求时，该请求将保存在已提交部分中。
>* 如果请求队列的结构发生更改，您将无法再访问现有草稿。 例如，如果删除了队列主题或添加了主题组，则无法再访问保存的草稿。
>
>* 绝不会删除草稿。 它们会保留在Workfront中，直到您提交它们并且它们成为已提交的请求或者您删除它们。

有关从现有草稿创建请求的信息，请参阅[从草稿创建请求](../../../manage-work/requests/create-requests/create-requests-from-drafts.md)。 有关删除请求草稿的信息，另请参阅[删除提交的请求或请求草稿](../../../manage-work/requests/create-requests/delete-request-draft.md)。

要在Workfront Web应用程序中创建请求，请执行以下操作：

{{step1-to-requests}}

1. （可选且有条件）Select屏幕右上角的&#x200B;**切换到新体验**&#x200B;设置。

1. （视情况而定）如果您使用的是旧版请求体验，请单击页面右上角的&#x200B;**新请求**。

   >[!TIP]
   >
   >* 您可以从请求区域的任何部分访问新请求选项。
   >* 当您无权创建问题时，新请求选项将灰显。

   将打开&#x200B;**新请求**&#x200B;框。

1. （视情况而定）如果您切换到新体验，请执行以下操作之一：

   * Select Workfront请求队列路径或表单之一
   * 单击页面顶部的对话框
   * <span class="preview">在“预览”环境中，单击对话框中的&#x200B;**请求**。</span>

     单击对话框时，会显示一个下拉列表，其中首先显示最近使用的队列和表单。 从列表中Select一个队列，或开始键入并选择出现时的队列或表单。

     >[!TIP]
     >
     >该列表包括Workfront请求队列和Workfront Planning请求表单。

1. （视情况而定）如果切换到新体验，请选择主题组和队列主题并继续更新表单。

   在旧版Experience中，单击&#x200B;**请求类型**&#x200B;字段并执行以下操作之一：

   * 从&#x200B;**最近使用的路径**&#x200B;部分，选择您最近用来打开请求队列的路径。 路径包括请求队列、主题组和最近提交的队列主题。 默认显示最后三条路径。

     >[!NOTE]
     >
     >仅当您实际向路径提交请求时，Workfront才会保存路径。 它不会为草拟的请求创建路径。

     ![输入新请求时最近的路径和请求队列列表](assets/list-of-recent-paths-and-request-queues-when-entering-new-request-nwe-350x295.png)

   * 从&#x200B;**请求队列**&#x200B;部分，选择一个请求队列。
   * 输入属于先前访问路径的关键字，以搜索请求队列。

     例如，如果您有一个名为“技术支持”的请求队列，其主题组名为“位置”，队列主题名为“远程”，则可以键入“remote”，并在其路径显示的任意元素中包含“remote”的所有请求队列。

     >[!TIP]
     >
     >键入包含特殊字符的名称时，即使省略键入字符，也会显示请求队列、队列主题或主题组。

     ![请求包含突出显示的结果的队列搜索结果](assets/request-queue-search-findings-with-highlighted-results-350x210.png)

     可用请求队列和最近路径列表会动态更新，以仅包含结果中突出显示的关键字的路径。

     搜索结果显示在以下区域下：

     <table style="table-layout:auto"> 
      <col> 
      <col> 
      <tbody> 
       <tr> 
        <td role="rowheader">请求队列</td> 
        <td>在其名称中包含关键字的请求队列</td> 
       </tr> 
       <tr> 
        <td role="rowheader">请求路径</td> 
        <td> <p>在其元素的任何名称中包含关键字的路径（包括请求队列、主题组、队列主题）</p> </td> 
       </tr> 
      </tbody> 
     </table>

   >[!TIP]
   >
   >* 默认情况下，将按字母顺序显示前200个请求队列。
   >* 请求队列的名称是已作为帮助请求队列发布的项目的名称。
   >* 配置为选定请求队列的项目的说明显示在请求队列名称的右侧。
   >   
   >有关如何将项目发布为帮助请求队列的更多信息，请参阅文章[创建请求队列](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md)。

1. （视情况而定）如果您从新请求体验提交请求，并且您的组织允许使用由AI提供支持的&#x200B;**表单填写**，则可以将文档、电子邮件或指向其他对象（项目、任务或问题）的链接作为提示上传。 AI使用这些项目填写表单，您可以在提交请求之前接受或拒绝AI建议。


   有关说明，请参阅[使用由AI提供支持的表单填写功能填写提示或文档的请求](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md)。

1. 在&#x200B;**新请求**&#x200B;表单中，执行以下操作之一：

   * （视情况而定）Select请求类型字段下显示的通知消息中的可用草稿。

     仅当之前保存了草稿而未提交时，此区域才会显示。

     默认情况下，将显示三个不同队列主题中的三个最新草稿。

     ![新请求区域移除后的新草稿](assets/new-drafts-after-new-request-area-was-removed-350x162.png)

   * 开始在所选队列中输入新请求。

     开始为新请求输入信息并在“主题”字段中为请求指定名称后，新草稿将自动保存到&#x200B;**草稿**&#x200B;部分。

1. （可选）如果您的请求队列包含主题组，请在第一个下拉字段中选择主题组的名称。 否则，请选择队列主题。

   >[!TIP]
   >
   >将鼠标悬停在主题组或队列主题上时，“说明”字段将显示在右侧。 其中包含有关主题组或队列主题的附加信息。
   >
   >
   >提交请求时![显示队列主题的描述](assets/show-description-on-queue-topic-when-submitting-request-nwe-350x81.png)
   >

   您的请求队列中最多可以包含10层主题组。\
   有关如何创建主题组的详细信息，请参阅文章[创建主题组](../../../manage-work/requests/create-and-manage-request-queues/create-topic-groups.md)。 有关创建队列主题的更多信息，请参阅文章[创建队列主题](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md)。

   >[!TIP]
   >
   >如果选择了草稿或前一路径，则已经选择了主题组和队列主题。 如果需要，您可以选择其他选项。

1. 根据项目的&#x200B;**队列详细信息**&#x200B;子选项卡的&#x200B;**新问题字段**&#x200B;部分中启用的Workfront管理员字段，当您提交新请求时，可能会发现以下任何字段：

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader"><strong>主题</strong> </td> 
      <td>为您的请求指定一个名称。 这是必填字段。</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>描述</strong> </td> 
      <td>为您的请求指定描述。</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>URL</strong> </td> 
      <td> <p>指定可能与您的请求相关的URL。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>优先级</strong> </td> 
      <td> <p>指定请求的优先级。 优先级应定义您认为解决此请求的速度。 默认选项为： </p> 
       <ul> 
        <li>无</li> 
        <li>低 </li> 
        <li>正常</li> 
        <li>高</li> 
        <li>紧急</li> 
       </ul> <p>系统管理员可以修改优先级的名称。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>严重性</strong> </td> 
      <td> <p>指定请求的严重程度。 严重性应该定义如果不能及时解决此请求对您工作的影响。 默认选项为：</p> 
       <ul> 
        <li>轻微</li> 
        <li>导致混淆</li> 
        <li>有变通方案的错误</li> 
        <li>没有变通方案的错误</li> 
        <li>致命错误</li> 
       </ul> <p>系统管理员可以修改严重性的名称。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>主要联系人</strong> </td> 
      <td>请求的主要联系人默认为您，因为您是处理与请求有关的任何问题的直接联系人。 但是，您可以将其更改为任何其他Workfront用户。</td> 
     </tr> 
     <tr data-mc-conditions="QuicksilverOrClassic.Quicksilver"> 
      <td role="rowheader"><strong>分配</strong> </td> 
      <td> <p><span>指定请求应分配给的活动用户、工作角色或团队的名称。</span> </p> <p>您只能指定一个团队。</p>

   <p> 根据请求队列的设置方式，您可能只能为该请求分配一种或两种类型的资源，而不是全部分配三种（例如，您可能只能将该请求分配给用户）。</p>

   <p>如果路由规则也关联到请求队列，并且它自动将请求路由到不同类型的资源（例如，小组），则您的请求将分配给在提交请求时手动指定的实体（用户）以及在路由规则中指定的资源（小组）。 </p>

   <p> 有关更多信息，请参阅以下文章：</p> 
      <ul> 
      <li> <p><a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">创建请求队列</a> </p> </li> 
      <li> <p><a href="../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md" class="MCXref xref">创建路由规则</a> <br> </p> </li> 
      </ul> </p>

   <p><span>我们建议对您的请求队列使用路由规则，以便它们可以自动路由到适当的资源。</span> </p> </td> 
     </tr>

   <tr> 
      <td role="rowheader"><strong>计划小时数</strong> </td> 
      <td> <p>估计完成此请求需要多少小时。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>计划开始日期</strong> </td> 
      <td> <p>指定开始处理此请求的日期。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>计划完成日期</strong> </td> 
      <td>指定您希望解决此请求的日期。</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>状态</strong> </td> 
      <td>新请求的默认状态为“新建”。 您的系统管理员可能已更改此状态的名称。 您还可以从此下拉菜单将状态更改为其他内容。</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>文档</strong> </td> 
      <td> <p>将文档添加到请求。 </p> <p> 根据请求队列的设置方式，文档部分可能会在自定义字段之前或之后显示。 </p> <p>您上传到Workfront的文档会在草稿的请求中存储24小时。 之后，当您返回编辑并提交草稿时，必须重新附加它们。 从外部驱动器链接的文档将永久保存在草稿上。 </p> 
      <p>根据您的Workfront管理员为您的环境选择的文档存储类型，会将附加到请求的文档添加到以下内容：</p>
      <ul><li>对于使用Workfront存储的请求，文档会添加到新创建请求的Documents部分。</li>
      <li>对于使用Adobe Cloud Storage的请求，文档会添加到新创建的文件夹（与请求同名），并在提交过程中自动添加到请求中。 </li></ul>
      <p>您的Workfront实例可能没有这两种类型的文档存储。</p>
      <p>问题和请求存储类型继承自项目。 </p>
      <p>有关详细信息，请参阅<a href="/help/quicksilver/manage-work/projects/manage-projects/manage-documents-on-projects.md">项目和相关对象的文档管理概述</a>。</p> 
      </td> 
     </tr> 
    </tbody> 
   </table>

1. （可选）如果您的Workfront管理员将自定义表单与请求队列或队列主题关联，请指定自定义表单中的字段。

   自定义表单在每个Workfront实例中都不同。

1. （可选且有条件）在输入请求期间，如果要删除自动创建的草稿，可随时单击&#x200B;[!UICONTROL **放弃草稿**]。 这将删除无法恢复的草稿。 此时将显示确认消息，确认您正在删除草稿。

1. （可选）如果要还原操作并保留草稿，请单击确认消息上的&#x200B;[!UICONTROL **撤消**]。

1. 执行下列操作之一：

   * 如果您已准备好提交请求，请单击&#x200B;**提交**。 请求将保存在已提交部分中。 根据请求队列的路由规则，此请求可能会路由到指定为“请求队列”的不同项目。 有关路由规则的信息，请参阅[创建路由规则](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md)。

     或

     如果您还没有完全准备好提交，请单击&#x200B;**关闭**，稍后可能会返回并完成提交。 您的请求将保存在草稿部分，下次您提交此请求队列的请求时，将可以使用该草稿。

     ![新请求上的“提交”、“关闭”、“放弃草稿”按钮](assets/nwe-submit-close-discard-draft-buttons-on-new-request-350x340.png)

   提交请求时，草稿将自动删除且无法恢复。

   使用旧版体验时，已提交的请求将列在请求区域的&#x200B;**已提交**&#x200B;部分中。 如果您使用新Experience，则Workfront提交的请求将显示在请求列表中。

   >[!NOTE]
   >
   >有关新请求体验中的请求列表，请考虑以下事项：
   >
   >* 您可以按对象类型筛选列表。
   >
   >* 草稿与提交的请求位于同一列表中。

   有关处理传入请求的信息，请参阅文章[管理工作和团队请求](../../../people-teams-and-groups/work-with-team-requests/manage-work-and-team-requests.md)。

   有关查找已提交或草拟的请求的信息，另请参阅[查看已提交的请求](../../../manage-work/requests/create-requests/locate-submitted-requests.md)。

## 从Workfront外部创建请求

提交新请求时，您可以共享请求队列的直接链接，并将其嵌入其他应用程序。 从Web或其他应用程序访问此链接的用户还必须使用活动的Workfront帐户登录，才能访问此队列并向其提交请求。

有关信息，请参阅[共享请求队列的链接](../../../manage-work/requests/create-requests/share-link-to-request-queue.md)。

## 通过电子邮件发送到Workfront以创建请求

如果您的请求队列启用了通过电子邮件接收请求的功能，则可以直接将请求通过电子邮件发送到与请求队列关联的电子邮件地址。

将添加电子邮件的正文作为请求描述。

>[!NOTE]
>
>请求进入Workfront时，HTML格式会被去除，但签名和现有的回复线程内容不会被去除并显示在请求描述中。

有关如何启用请求队列以通过电子邮件接收请求的信息，请参阅[启用用户将问题通过电子邮件发送到请求队列项目](../../../manage-work/requests/create-requests/enable-email-issues-into-projects.md)。

## 使用Workfront移动设备应用程序创建请求

您可以使用智能手机上的移动设备应用程序提交请求。 您可以创建新请求，并将其提交到您有权在Web应用程序中查看的请求队列。

有关通过移动设备应用程序提交请求的信息，请参阅文章中的请求部分：

* 适用于Android的[Adobe Workfront](../../../workfront-basics/mobile-apps/using-the-workfront-mobile-app/workfront-for-android.md#requests)
* [适用于iOS的Adobe Workfront](../../../workfront-basics/mobile-apps/using-the-workfront-mobile-app/workfront-for-ios.md#requests)

## 从其他应用程序创建请求

您可以使用与Workfront集成的任何应用程序提交请求：

* 您可以在Workfront与其他应用程序之间构建自定义集成，从而允许您从其他应用程序向Workfront提交请求。\
  有关自定义Workfront集成的更多信息，请参阅文章[Adobe Workfront集成](../../../administration-and-setup/configure-integrations/workfront-integrations-1.md)。

## 使用Workfront Planning请求表单创建请求

您可以使用Planning请求表单添加Workfront Planning请求。 如果请求表单获得批准或不需要批准，添加Workfront Planning请求可能会创建Planning记录。

贵组织必须购买Workfront Planning程序包才能提交Planning请求。

有关信息，请参阅以下文章：

* [在Adobe Workfront Planning中创建和管理申请表单](/help/quicksilver/planning/requests/create-request-form.md)。
* [提交Adobe Workfront计划请求以创建记录](/help/quicksilver/planning/requests/submit-requests.md)。

## 查找已提交的请求

有关查找已提交或草拟的请求的信息，请参阅[查看已提交的请求](../../../manage-work/requests/create-requests/locate-submitted-requests.md)。
