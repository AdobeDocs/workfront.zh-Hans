---
title: 从其他Workspace添加现有记录类型
description: 记录类型是Adobe Workfront Planning的对象类型。 在Workfront Planning中，您可以添加在另一个工作区中创建的现有记录类型。
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: b977d5dd-8975-42c4-9968-a7ac357972e6
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/grtTc9KyoVJXzU27qkmFyJhY0mYtdSjz-Q1Pb-YqxLI'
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
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: bf43ee21c6121fb6f016614c26f3fe3e707a9836
workflow-type: tm+mt
source-wordcount: '781'
ht-degree: 1%
---
# 从另一个工作区添加现有记录类型

{{planning-important-intro}}

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

作为工作区管理员，您可以将存在于另一个工作区中的记录类型添加到您在Adobe Workfront Planning中管理的工作区。

工作区管理员必须先将记录类型指定为全局记录类型，然后才能将其添加到作为现有记录类型管理的工作区中。 通过定义记录类型的跨工作区设置，Workspace管理员可以在创建或编辑记录类型时将记录类型指定为全局记录类型。

有关信息，请参阅[为记录类型配置跨工作区功能](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md)。

本文介绍了如何从现有记录类型添加记录类型。

在从全局记录类型向工作区中添加记录之前，另请参阅文章[跨工作区记录类型概述](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md)。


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
<p>任何Workfront Planning作为独立产品包</p> 
 </tr> 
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
   <td> <p>当您同时具有Workflow和Planning包时，必须将工作流和Planning许可证类型添加到访问级别</p>   
</td> 
  </tr>

<tr> 
   <td role="rowheader"><p>对象权限</p></td> 
   <td>   <p>管理工作区的权限</p>  
   <p>系统管理员对所有工作区具有权限，包括他们未创建的工作区</p>  </td> 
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

  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront package</p></td> 
   <td> 
<ul><li><p>Any Workfront package</p></li>
<p>And</p>
<li><p>Any Planning package to create connectable record types</p></li>
<li><p>A Planning Plus package to create global record types</p></li>
</ul>
Or:
<ul><li><p>A Prime or Ultimate Workflow package</p> </li>
And
<li><p>A Planning Prime or Ultimate package</p></li></ul>
<p>For more information about what is included in each Workfront Planning package, contact your Workfront account manager. </p> 
   </td> 

  <tr> 
   <td role="rowheader"><p>Adobe Workfront license</p></td> 
   <td><p>Standard</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>Manage permissions to a workspace and to the record type</a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p>  </td> 
  </tr>  
</tbody> 
</table>

-->

## 通过从另一个工作区添加现有记录类型来创建记录类型

>[!NOTE]
>
>确保在至少一个其他主工作区中至少有一个指定为全局的记录类型。
>
>有关信息，请参阅[为记录类型配置跨工作区功能](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md)。

1. 转到要创建记录类型的工作区（辅助工作区）。
1. 开始创建记录类型，如文章[创建记录类型](/help/quicksilver/planning/architecture/create-record-types.md)中所述，然后单击&#x200B;**添加现有**。<!--check this - the option might have been renamed in the UI-->

   ![模式以添加记录类型，并带有从另一个工作区添加的选项](assets/add-record-type-from-existing-workspace-option-when-creating-records.png)

   >[!TIP]
   >
   >当没有记录类型配置为添加到系统中的其他工作区时，不显示&#x200B;**添加现有**&#x200B;选项。

1. 单击&#x200B;**继续**。
1. （视情况而定）在&#x200B;**选择记录类型**&#x200B;框中，单击要从现有工作区添加的记录类型的卡片，然后单击&#x200B;**添加**。

如果您使用的是“预览”环境，则可以单击选择多个记录类型，然后单击“**添加**”。 所有可用工作区中的所有全局记录类型都会显示在列表中。

记录类型已添加到您选择的辅助工作区，并且辅助工作区上的&#x200B;**全局记录类型**&#x200B;图标![全局记录图标](assets/global-icon-secondary-workspace.png)将显示在记录类型的卡片上。
全局记录类型图标在辅助工作区中的记录类型上显示时包括一个箭头，以指示该记录类型是从现有记录类型添加的。

出现以下情况：

* 还从现有全局记录类型中添加了以下信息：

  * 所有原始字段
  * 所有记录连接
* 不能从辅助工作区查看从记录类型的原始工作区添加的记录。
* 只有在您至少具有原始工作区的“查看”权限时，您才能查看从该工作区中的记录类型的原始工作区添加的记录。
* 只读&#x200B;**Workspace**&#x200B;字段已添加到新记录类型表视图中。 字段显示创建每个记录的工作区。

  >[!NOTE]
  >
  >您无法编辑新记录类型的外观、其他设置或原始字段。 只能从原始工作区编辑记录类型及其所有原始字段和设置。
  >

  <!--
      At release, change the note above with this:
      >[!NOTE]
      >
      >In the Production environment, you cannot edit the new record type's appearance, additional settings, or original fields. You can edit the record type and all its original fields and settings only from the original workspace.
      >
      ><span class="preview">In the Preview environment you cannot edit the new record type's appearance, additional settings, or original fields, but you can add more fields to it. </span>
      >
      >For information, see [Cross-workspace record type overview](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md).
      -->

1. （可选）将鼠标悬停在辅助工作区![&#128279;](assets/global-icon-secondary-workspace.png)上的全局记录类型图标全局记录图标上，以查看从中添加记录类型的原始工作区的名称。
1. （可选）单击，然后将新添加的记录类型拖放到工作区中的任何部分。
1. （可选）单击新记录类型卡片上的&#x200B;**更多**&#x200B;菜单或其页面上的记录类型名称右侧，然后单击以下任一项：

   * **共享**&#x200B;以共享辅助工作区中的记录类型。
   * **删除**&#x200B;以从辅助工作区中删除记录类型。 从辅助工作区中删除记录类型也会删除从辅助工作区添加的记录。

     不会删除从辅助工作区添加的视图。<!--checking with Lilit - not sure if this is by design??-->

   有关详细信息，请参阅文章[删除记录类型](/help/quicksilver/planning/architecture/delete-record-types.md)中的“删除全局记录类型”部分。

<!--
This will be released later with another epic: 
1. In the table view, click the **+** icon in the upper-right corner to add new fields. For information, see [Create fields](/help/quicksilver/planning/fields/create-fields.md).
1. (Optional) Click the **More** menu ![More menu](assets/more-menu.png) in the new record type's card, or to the right of the record type's name on its page, then click **Share** to share it with other users in the same workspace, or adjust their permissions to the record type.
-->

&lt;！ — 与Lilit确认是否可以添加自动化或请求表单到辅助全局RT?? — 添加步骤以及指向这些文章的链接，如果/当是时 — >







