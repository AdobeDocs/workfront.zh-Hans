---
title: Adobe Workfront规划CX Enterprise Coworker概述
description: 您可以在Workfront Planning中使用CX Enterprise Coworker对Planning中的记录和其他对象执行类似的操作，通常在界面中执行这些操作。 用户的命令和AI执行这些命令共同工作，以确保AI所做的更改准确反映在您的环境中。
author: Alina, Becky
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1165'
ht-degree: 1%
---

# Adobe Workfront规划CX Enterprise Coworker概述

<!--replaced information from the AI Assistant for Planning article with CX Enterprise Coworker-->

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

CX Enterprise Coworker是一个对话式界面，您可在其中以简单的语言描述目标，然后它可以在您的Workfront Planning和其他连接的Adobe系统中规划、执行和验证工作，然后再重新引入以供您审批。

Co-worker保留了AI Assistant执行的所有操作，同时在新的全屏体验和Workfront右边栏中添加了更强大的端到端功能。

它在您组织的现有产品级访问控制内运行，因此用户只能执行在Workfront中已允许他们执行的操作，默认情况下具有只读访问权限，并且写访问权限由Workfront管理员控制。

Co-worker使用Workfront MCP服务器功能代表您执行操作。 有关信息，请参阅CX Enterprise Coworker中的[Workfront技能](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-skills.md)。

>[!IMPORTANT]
>
>目前，保健、金融或某些其他行业中具有敏感数据的组织不能使用同事。 这些组织如果在CX Enterprise Coworker推出之前接受了AI协议，便可使用AI助手。
> 
>从2026年9月开始，AI Assistant将过渡到CX Enterprise Coworker，这是一个用于完成工作的对话界面。
>
>AI助手将于2027年4月15日之后不可用。
>有关同事的信息，请参阅[Workfront中的CX Enterprise Coworker概述](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。
>
>有关AI助手的详细信息，请参阅[AI助手概述](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md)。


## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront包</p></td> 
   <td> 
<p>带规划包的任何Workfront或工作流</p>
或
<p>作为独立产品购买时的任何Planning包</p>
   </td> </tr>
 <tr> 
   <td role="rowheader"><p>Adobe Workfront许可证</p></td> 
   <td><p>标准</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Adobe计划许可证</p></td> 
   <td><p>标准</p>
   </td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>访问级别配置</p></td> 
   <td>  
  <p>您的管理员必须执行以下操作以允许访问Planning中的同事：</p>
   <ul>
   <li><p>当您同时具有Workflow和Planning包时，将工作流和Planning许可证类型添加到您的访问级别</p></li>
  <li><p>取消选择访问级别中的“禁用Workfront中的同事面板”设置。 默认情况下，该复选框处于选中状态。</p></li></ul>
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>对象权限</p></td> 
   <td>   <p>管理工作区</a>的权限 </p>  
   <p>系统管理员对所有工作区具有权限，包括他们未创建的工作区</p>  </td> 
  </tr>

<tr> 
   <td role="rowheader"><p>系统设置</p></td> 
   <td>   <p>您的Workfront管理员必须在“设置”的“系统首选项”区域中选择只读和只读MCP工具。 默认情况下，选择只读MCP工具。</p> 
    </td> 
  </tr> 
</tbody> 
</table>

有关Workfront访问要求的详细信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 有关同事的注意事项

* 必须先为您的组织启用同事，然后才可为贵公司的用户使用它。

  有关信息，请参阅[Workfront中的CX Enterprise Coworker概述](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)。

* 在Workfront为您的Workfront实例启用代理后，它可供主要Workfront管理员使用，他们可以为您的组织启用它。 有关信息，请参阅[配置系统首选项](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md)。

* Workfront管理员还必须在您的访问级别为您启用同事。 有关信息，请参阅[创建和修改访问级别](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md)。

* 同事处理Workfront或Workfront Planning中您有权访问的信息和对象。 在Planning右边栏中，“同事”面板在您已打开的工作区、记录类型或记录页面的上下文中运行。

* 同事在“计划”区域中执行的操作与您的Workfront Planning权限和Workfront访问级别相关。 有关信息，请参阅以下文章：

  * [在Adobe Workfront Planning中共享权限概述](/help/quicksilver/planning/access/sharing-permissions-overview.md)
  * [使用Adobe Workfront Planning时的许可证类型概述](/help/quicksilver/planning/access/license-type-overview.md)

* 同事代表用户所做的更改在记录历史记录面板中进行跟踪。

* Co-worker执行的操作是永久性的，并且可能不可逆。 例如，删除字段操作不能撤销。 在接受之前，请复查同事建议的所有操作。

* 通过同事创建、更新或删除对象时，同事显示预期操作并请求确认。 然后，您可以确认或取消操作。

## Workfront Planning中当前为同事提供的功能

目前，Co-worker在Workfront的Planning区域可用，它使用一组技能来访问和处理Planning对象的信息。 有关详细信息，请参阅[CX Enterprise Coworker中的Workfront技能](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-skills.md)。

您可以使用同事执行以下操作：

* 搜索记录。 您可以按任何记录字段中包含的信息进行搜索。
* 创建记录。 创建记录后，将显示一个包含指向新记录的链接的ID。 您可以指定要在创建过程中更新的字段，如日期或说明。
* 根据上传的文档创建记录。 Workfront支持将以下文档格式附加到同事：

  PPTX、PDF、DOCX、XLSX、PPT、DOC、TXT和大多数图像格式
* 更新您在屏幕上看到的记录的字段
* 删除、复制或恢复记录
* 将记录链接到其他记录
* 查看记录的更改历史记录
* 通过将Excel文件附加到同事，导入10,000条或更多记录
* 创建和管理业务规则。


## 在Workfront Planning中找到同事

您可以在Workfront Planning的以下区域找到同事：

* 屏幕右上角的主导航栏。
* 在新的选项卡中打开记录时，将其置于记录的详细信息区域中。

## 访问“规划”区域中的“同事”

1. 登录到Workfront，然后单击左上角的&#x200B;**主菜单**&#x200B;图标![行主菜单](assets/lines-main-menu.png)，然后单击&#x200B;**计划**。

   此时将打开“规划”区域。

   在页面的右上角找到&#x200B;**Co-worker**&#x200B;图标![Co-worker图标](assets/coworker-icon.png)，或继续执行以下步骤。

1. 执行以下任一操作：

* 单击&#x200B;**工作区信息卡**。
* 单击&#x200B;**记录类型卡片**。
* 单击&#x200B;**记录**&#x200B;以打开记录的&#x200B;**详细信息**&#x200B;页面，然后单击&#x200B;**在新标签中打开**&#x200B;图标![在新标签中打开](assets/open-workspace-on-new-tab-icon.png)。

1. 单击屏幕右上角的&#x200B;**同事图标** ![同事图标](assets/coworker-icon.png)。

1. 在提供的空白处开始输入Co-worker的命令，然后在完成后单击Enter。

   ![带有空命令框的辅助面板](assets/cx-coworker-right-rail.png)

   例如，您可以键入以下内容之一：

   * 创建工作区并将其命名为“营销团队”。
   * 在此工作区中创建营销活动和角色记录类型。
   * 创建名为“2026年夏季促销”的促销活动记录
   * 将夏季促销活动记录中的预算字段更新为$75,000
   * 删除名为“旧促销”的活动记录
   * 恢复我意外删除的营销活动

   >[!TIP]
   >
   >在请求同事对对象执行编辑操作之前，请确保您的Workfront管理员在系统首选项中启用了仅写MCP工具。

   Co-worker处理命令时将显示一个视觉指示器，用于设置响应时间的预期值。

   收到成功响应后，请按照提供的链接或注意左侧的更改内容。


1. （可选）单击&#x200B;**展开全屏**&#x200B;图标![展开全屏图标](assets/expand-full-screen-icon.png)以在完整的浏览器选项卡中打开同事聊天框。


