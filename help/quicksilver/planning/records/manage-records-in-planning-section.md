---
title: 管理Adobe Workfront对象的“计划”部分中的记录
description: 您可以在左侧面板的Workfront对象的Planning部分中显示连接到Adobe Workfront对象的Workfront Planning记录。
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: d86cf3f9-cacc-4457-acb3-a5122ae91be8
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/-QH0K-HG7X7i6xwKxrBkXQzUbefI2-HI1RliZJMCIDU'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: d6b8847675bdda4450ffbd635019881090626e4c
workflow-type: tm+mt
source-wordcount: '1790'
ht-degree: 1%
---
<!--add also Group and Company when they are available-->

# 管理来自Workfront对象的记录连接

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md).</span>
-->

{{planning-important-intro}}

您可以在Workfront中将与它们连接的对象的以下区域显示Workfront Planning记录：

* Workfront对象的Planning部分：显示连接到对象的所有记录类型及其各自的连接记录。
* Planning连接自定义字段：显示一个记录类型、其各自的连接记录以及连接记录的最多7个查找字段。

## 访问权限要求

+++ 展开以查看本文中各项功能的访问要求。 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
</tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront 包</p></td> 
   <td> 
<p>带规划包的任何Workfront或工作流</p>
或
<p>作为独立产品购买时的任何Planning包</p>
   </td> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront许可证</p></td> 
   <td><p>工作流标准</p>
   </td> 
  </tr> 
   <tr> 
   <td role="rowheader"><p>Adobe计划许可证</p></td> 
   <td><p>规划标准</p>
   </td> 
  </tr>
  <tr>
   <td role="rowheader"><p>访问级别配置</p></td>
   <td><p>当您同时具有Workflow和Planning包时，必须将工作流和Planning许可证类型添加到访问级别</p> 
   <p>查看或更高权限的项目、项目和项目组合</p> 
</td>
  </tr>
<tr>
   <td role="rowheader"><p>对象权限</p></td>
   <td>
   <p>在Workfront中，查看项目、项目组合或项目群的权限或更高的权限</a> </p> 
   <p>在Workfront规划中：</p>
   <ul><li>查看对工作区和记录类型的权限以查看任何连接的记录 </li>
   或
   <li> 为工作区和记录类型分配或更高权限以及管理记录权限以连接或断开记录</a></li></ul> 
   <p>系统管理员有权访问所有Workfront Planning工作区，包括他们未创建的工作区</p> 
  </td>
  </tr>   
</tbody> 
</table>

有关Workfront访问要求的详细信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++   


<!--
Old:
<table style="table-layout:auto">
 <col>
 </col>
 <col>
 </col>
 <tbody>
    <tr>
<tr>
<td>
   <p> Products</p> </td>
   <td>
   <ul><li><p> Adobe Workfront</p></li>
   <li><p> Adobe Workfront Planning<p></li></ul></td>
  </tr>  
 <tr>
   <td role="rowheader"><p>Adobe Workfront plan*</p></td>
   <td>
<p>Any of the following Workfront plans:</p>
<ul><li>Select</li>
<li>Prime</li>
<li>Ultimate</li></ul>
<p>Workfront Planning is not available for legacy Workfront plans</p>
   </td>

<tr>
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td>
   <td>
<p>Any</p>
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p>
   </td>

<tr>
   <td role="rowheader"><p>Adobe Workfront platform</p></td>
   <td>
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p>
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p>
   </td>
  </tr>
  </tr>
  <tr>
   <td role="rowheader"><p>Adobe Workfront license*</p></td>
   <td>
   <p>Standard</p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p>
  </td>
  </tr>
  <tr>
   <td role="rowheader"><p>Access level configuration</p></td>
   <td> <p>View or higher access to Projects, Programs, and Portfolios</p>  
   <p>There is no access level configuration for Workfront Planning. </p>
</td>
  </tr>
<tr>
   <td role="rowheader"><p>Object permissions</p></td>
   <td>
   <p>In Workfront, View or higher permissions to a project, portfolio, or program</a> </p> 
   <p>In Workfront Planning:
   <ul><li>
   View permissions to a workspace and record type to view any connected records </li>
   or
   <li> Contribute or higher permissions to a workspace and record type  to connect or disconnect records</a></li></ul> </p>  
   <p>System Administrators have permissions to all Workfront Planning workspaces, including the ones they did not create</p> 
  </td>
  </tr>
 </tbody>
</table>
-->


## 管理“计划”部分中的记录

您可以使用Workfront对象的Planning部分查看连接到Workfront对象的所有记录类型及其各自的记录。
“规划”部分适用于以下Workfront对象：

* 项目
* 项目组合
* 项目群
<!--
* Group
* Company
-->

### 关于Workfront对象Planning部分的注意事项

当您从Workfront对象的Planning部分中查看Workfront Planning记录时，请考虑以下事项：

* Workfront Planning记录类型必须首先连接到Workfront对象类型。

  有关信息，请参阅以下文章：

  * [连接记录类型](/help/quicksilver/planning/architecture/connect-record-types.md)
  * [连接记录](/help/quicksilver/planning/records/connect-records.md)
* 您可以从Workfront对象查看Planning部分，即使没有与Workfront对象关联的记录也是如此。
* 只有在创建两个记录类型之间的连接时启用链接记录类型设置上的创建对应字段后，记录类型才会显示在Workfront对象的Planning区域中。

  有关信息，请参阅[连接记录类型](/help/quicksilver/planning/architecture/connect-record-types.md)。

### 从“规划”部分管理记录连接

{{step1-to-planning}}

1. 单击工作区的卡片。

   工作区将打开，记录类型显示为卡片。

1. 单击连接到Workfront项目、项目组合或项目群的记录类型的卡。
1. 在表格视图或记录的详细信息页面中，转到与Workfront对象有连接的已连接记录字段。 有关信息，请参阅[连接记录](/help/quicksilver/planning/records/connect-records.md)。
1. 在连接的记录字段中单击Workfront对象的名称。
对象的页面将在Workfront中打开。

   >[!NOTE]
   >
   >  如果您知道Workfront对象已连接到Planning记录，则可以从Workfront对象导航到Planning部分。

1. 单击左侧面板中的&#x200B;**Planning**。

   >[!NOTE]
   >
   >   您的Workfront或组管理员必须先将“规划”部分添加到您的布局模板中，然后才能为Workfront项目、项目组合或项目群显示规划部分。

   此时将显示Planning部分，其中包含下列信息：

   * 连接的记录显示在包含以下信息的各个卡片上：
     * 记录名称
     * 记录缩略图
     * 在Workfront Planning中显示的已连接记录字段的名称。
   * 记录显示在各自的工作区和记录类型下。

   项目![&#128279;](assets/planning-section-on-project.png)的计划部分

1. （可选）单击“显示所有连接”**&#x200B;**&#x200B;可显示所有连接的记录类型，包括未连接记录的记录类型。 默认情况下，不显示没有连接记录的记录类型。
1. 单击记录卡以显示有关记录的更多信息。 此时将显示记录预览框。
1. （可选）开始修改记录预览框中的字段。 您的更改会自动保存。
1. （可选）单击预览框右上角的&#x200B;**在新标签中打开**&#x200B;图标![在新标签中打开详细信息](assets/open-details-in-a-new-tab-icon.png)以打开记录的详细信息页面。 此时将在Workfront Planning中打开记录的详细信息页面。
1. （可选）将鼠标悬停在记录卡片上，单击断开连接记录图标&#x200B;**-**，然后单击&#x200B;**断开连接**。
出现以下情况：
   * 记录不再连接到Workfront对象。
   * Workfront对象也将从Workfront Planning中的记录的“已连接”字段中删除。
   * 连接到Planning记录的Workfront查找字段的值也会被删除。
1. 单击&#x200B;**连接**&#x200B;为连接的记录类型连接更多记录。

   有关详细信息，请参阅[连接记录](/help/quicksilver/planning/records/connect-records.md)。
1. （可选）如果找不到要连接的记录，并且要添加该记录，请单击&#x200B;**+添加**&#x200B;以添加新记录。 有关详细信息，请参阅[创建记录](/help/quicksilver/planning/records/create-records.md)一文中的“连接其他记录时创建记录”一节。

   出现以下情况：

   * 记录会立即连接到Workfront对象，并显示在Planning部分中。
   * Workfront对象将添加到Workfront Planning记录的已连接字段中。
   * 连接到Planning记录的Workfront查找字段的值会在Workfront Planning中填充。

## 管理Planning连接字段类型中的记录

您可以使用Workfront对象上的Planning连接自定义字段查看一种记录类型及其各自连接到Workfront对象的记录。

在创建Planning连接自定义字段时，您可以控制为Workfront对象显示哪些Planning记录类型。

* Planning连接字段会在建立连接后以及将该字段附加到以下Workfront对象的表单时显示Planning记录：

  * 项目
  * 项目组合
  * 项目群
  * 组
  * 公司

有关详细信息，请参阅[创建表单](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)。

### 有关Planning连接字段类型的注意事项

当您从Workfront对象的Planning连接字段查看Workfront Planning记录时，请考虑以下事项：

* 将Planning记录连接到Workfront对象后，Planning连接字段将以下列方式显示在Workfront对象的自定义表单中：

  * 如果仅选择所连接记录的主字段，且连接允许链接多个记录，则Planning连接字段将显示为具有多个值的字段。 有关信息，请参阅[连接记录类型概述](/help/quicksilver/planning/architecture/connect-record-types-overview.md)。
  * 如果您的Workfront或组管理员从自定义表单上的连接记录中添加了其他查找字段，则Planning连接字段将显示为表格。 最多可以为Planning连接字段选择7个字段。 表格视图是只读的。

* 您只能将一个记录类型与一个Planning连接字段相关联。 表单中的Planning连接字段数量没有限制。
* 您必须对对象、记录和Workfront Planning具有正确的访问和权限，才能将带有Planning连接自定义字段的自定义表单附加到Workfront对象。
* 您必须拥有Workfront中工作区的Contribute权限，才能从Workfront对象的Planning连接字段中连接或断开记录。
* Workfront Planning记录类型必须首先连接到Workfront对象类型。 有关信息，请参阅[连接记录类型](/help/quicksilver/planning/architecture/connect-record-types.md)。这可使Workfront Planning记录可从Workfront访问。
* 只有可以具有Workfront Planning连接的对象，才能从Workfront对象的Planning连接字段中连接或断开记录。

  例如，您可能可以将带有Planning连接字段的自定义表单附加到任务，但无法将Workfront Planning对象连接到任务。
* 批量编辑Workfront对象时，无法编辑Planning连接字段。
* 只有在创建两个记录类型之间的连接时启用链接记录类型设置上的“创建对应字段”后，才会在Workfront对象的Planning连接自定义字段中显示记录类型。

  有关信息，请参阅[连接记录类型](/help/quicksilver/planning/architecture/connect-record-types.md)。

### 从Planning连接字段类型管理记录连接

1. 转到以下已与Workfront Planning记录类型连接的对象类型之一：

   * 项目
   * 项目组合
   * 项目群
   * 公司
   * 组

1. 单击左侧面板中的&#x200B;**&lt;对象>详细信息**。
1. （视情况而定）为所选对象添加一个自定义表单，该表单至少包含一个Planning连接字段（如果不存在）。

   >[!NOTE]
   >
   >您的Workfront或组管理员必须先创建表单并在其上添加Planning连接字段，然后才能将其添加到对象。


1. 单击字段内部以添加连接的记录，然后单击字段内部的向下箭头，以从列表中选择记录。

   ![在记录列表打开的项目上规划连接字段](assets/planning-connection-field-on-project-with-record-list-open.png)

   >[!TIP]
   >
   >您无法将记录添加到与Workfront对象（配置该字段时选择的对象除外）关联的Planning连接字段中。
   >
   >例如，您无法从项目的自定义表单向为Portfolio连接创建的Planning连接字段添加记录。
   >
   >有迹象表明字段的对象与您选择的对象不匹配。
   >
   >![警告表单](assets/warning-unsupported-object-planning-connection-field-on-form.png)上不支持的对象Planning连接字段

1. 单击列表外部以将其关闭。

   出现以下情况：

   * 记录会立即连接到Workfront对象，并显示在Workfront对象的Planning连接字段和Planning部分中。
   * Workfront对象将添加到Workfront Planning记录的已连接字段中。
   * 连接到Planning记录的Workfront查找字段的值会在Workfront Planning中填充。
   * 如果您的Workfront或组管理员在创建自定义表单时添加了记录查找字段，则记录的查找字段会在表视图中自动填充。 Planning连接字段中的表视图为只读。

     ![项目详细信息自定义表单上具有表的Planning连接字段](assets/planning-connection-field-with-table-on-project-details-custom-form.png)

     >[!NOTE]
     >
     >只有在自定义表单的Planning连接字段中添加了查找字段后，才会显示表格视图。


1. （可选）在Planning连接字段中，单击记录名称或将鼠标悬停在表中记录名称上，然后单击Planning连接自定义表单上的&#x200B;**打开记录**&#x200B;图标![打开记录图标](assets/open-record-icon-on-planning-connection-custom-form.png)以在Workfront Planning中将其打开。
将打开Workfront Planning记录详细信息预览框。
1. 查看或编辑有关记录的信息，或单击&#x200B;**在新标签中打开**&#x200B;图标![在新标签中打开记录](assets/open-details-in-a-new-tab-icon.png)以打开记录详细信息页面。

1. （可选）从Workfront中的自定义表单中，单击记录名称旁边的&#x200B;**删除**&#x200B;图标![删除图标](assets/remove-icon.png)，将其从Planning连接字段中删除，并将其与Workfront对象断开连接。
Workfront对象与Planning记录断开连接，并且从Workfront中删除所有查找信息。

1. 单击&#x200B;**保存更改**&#x200B;以保存自定义表单以及您对Workfront对象所做的任何其他更改。
