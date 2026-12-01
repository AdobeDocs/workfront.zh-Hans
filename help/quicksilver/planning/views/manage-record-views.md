---
title: 管理记录视图
description: 使用Adobe Workfront Planning时，您可以在表、时间轴或日历视图中显示记录。 本文介绍了如何创建视图和编辑现有视图。
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 77342724-0182-4134-903b-4428d54cdceb
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Uq0-7VfCb4nKr2xCXKmtJgwh0q-0iwTfu8mP2DgVBSU'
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
source-git-commit: 1add3649a83f64ef1063cba437d9a7cfc3c4657d
workflow-type: tm+mt
source-wordcount: '1394'
ht-degree: 2%
---
# 管理记录视图

<!--

<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

-->

{{planning-important-intro}}

在Adobe Workfront Planning区域中选择记录类型后，您可以通过各种方式显示该类型的所有记录。

您可以查看多种格式的记录，这让您能够灵活地以最适合自己的方式探索和了解信息。 无论您是要结构化概览、按时间顺序排列文章、基于日期的布局还是要简单的可滚动列表，每个视图都提供了独特的透视。

您可以在以下视图中查看记录：

* 表

  有关详细信息，请参阅[管理表视图](/help/quicksilver/planning/views/manage-the-table-view.md)。

* 时间线

  有关详细信息，请参阅[管理时间线视图](/help/quicksilver/planning/views/manage-the-timeline-view.md)。

* 日程表

  有关详细信息，请参阅[管理日历视图](/help/quicksilver/planning/views/manage-the-calendar-view.md)。

* 列表

  您可以在列表视图的“连接的记录”页中查看记录。

  >[!IMPORTANT]
  >
  >您不能将列表视图应用于记录类型页面上的记录列表。 您只能将记录的“已连接”记录页中的列表视图应用于已连接项目的列表。<!--this will change-->

  有关更多信息，请参阅以下文章：

  * [将“连接的记录”页面添加到记录](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md)
  * [管理列表视图](/help/quicksilver/planning/views/manage-the-list-view.md)

本文介绍了有关记录视图的以下信息：

* [创建和编辑视图](#create-or-edit-record-views)
* [在视图中启用实时状态指示器](#enable-the-real-time-presence-indicator-in-a-view)
  <!--* [Add a view as a favorite](#add-a-view-as-a-favorite) - not possible yet-->

有关管理Workfront Planning记录视图的更多信息，另请参阅以下文章：

* [删除记录视图](/help/quicksilver/planning/views/delete-record-views.md)
* [复制记录视图](/help/quicksilver/planning/views/duplicate-record-views.md)
* [共享视图](/help/quicksilver/planning/access/share-views.md)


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
<ul> 
<li><p>带规划包的任何Workfront或工作流</p></li>
或
<li><p>作为独立产品购买时的任何Planning包</p></li></ul>
   </td> </tr>

<tr> 
   <td role="rowheader"><p>Adobe Workfront许可证</p></td> 
   <td><p>工作流指示灯或更高</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe计划许可证</p></td> 
   <td><p> 用于创建和删除视图的Planning Standard</p>
   <p>Planning Contributor或更高版本更新视图元素</p>
   <p><b>注释</b><p>
   <p>并非所有客户都拥有Planning Contributor许可证</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>访问级别配置</p></td> 
   <td> <p>当您同时具有Workflow和Planning包时，必须将工作流和Planning许可证类型添加到访问级别</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>对象权限</p></td> 
   <td>   <p>管理视图的权限</p>  
   <p>查看对视图的权限以临时更改视图设置或复制它</p> </td> 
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
<p>Any </p> 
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
   <td><p> Standard to create and delete views</p>
   <p>Contributor or higher to update view elements</p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>Manage permissions to a view</p>  
   <p>View permissions to a view to temporarily change the view settings or to duplicate it</p> </td> 
  </tr> 
<tr>
   <td role="rowheader"><p>Layout template</p></td>
   <td> Users with a Light or Contributor license must be assigned a layout template that includes Planning.
   <p>Standard users and System Administrators have the Planning areas enabled by default.</p></div></li></ul>
</td>
  </tr>
</tbody> 
</table>
-->

## 使用记录视图时的注意事项

* Workfront Planning中的视图特定于记录类型。 不能将同一视图应用于两种不同的记录类型。
* 您创建的视图仅对您以及与您共享这些视图的用户可见。
* 当您修改或删除视图时，将会修改该视图，并删除具有该视图权限的所有用户。
* 每个用户最多可创建100个视图。 您可以为记录类型显示100多个视图，但一个用户只能创建100个视图。
* 虽然某些视图元素可以应用于同一记录的多个视图，但它们对每个记录视图都是唯一的：

  * 筛选条件
  * 排序（针对表格视图）
  * 行颜色（用于表格视图）
  * 字段（用于表格视图）
  * 划分（适用于时间线视图）
  * 分组（针对表格和时间线视图）
  * 条形图外观（用于时间轴和日历视图）
  * 行高（适用于表和每月日历视图）

  例如，在表格视图中创建筛选器时，筛选器结果仅在选定视图（表格视图）中可见，而不在与记录类型关联的所有视图中可见。

  >[!TIP]
  >
  >某些视图元素并非对所有视图都可用。

<!--    
<div class="preview">

* Record views are organized in the following sections, by default: 

    * **My views**: Views you created. 
    * **Shared views**: Views shared with you by others. 
    * **System views**: Views created by the system. System views are available only for list views. 

    You cannot rename of modify default view sections. 

* You can create custom sections for your views and move your views or the views shared with you to the custom sections. You cannot move system views to a custom view. 

</div>
-->

<!--above - check for casing, right now it shows capital "V" for these sections-->

## 记录视图之间的异同

下表显示了表、时间轴和日历视图之间的异同：

<!--some of these are NOT available right now; if you make this public, comment out the ones not there-->

| 功能 | 表格视图 | 时间线视图 | 日程表视图 | 列表视图 |
|-----------------------------------------------------------------------|------------|---------------|--------------|---------|
| 以表格格式显示记录 | ✓ |              | | ✓ |
| 将所有字段显示为表或列表中的列 | ✓ |              |    | ✓ |
| 隐藏或显示字段（或列） | ✓ |               |    | ✓ |
| 编辑每个记录的字段值 | ✓ |               |             | ✓ |
| 将记录添加为视图中的新行 | ✓ |               |        | ✓ |
| 在视图中添加字段作为新列 | ✓ |               |         | ✓ |
| 从外部列表中复制行并将其粘贴到表中 | ✓ |               |          | ✓ |
| 在时间轴中显示记录 |            | ✓ |             |  |
| 筛选记录 | ✓ | ✓ | ✓ | ✓ |
| 显示日历中的记录 |           |              | ✓ |  |
| 组记录 | ✓ | ✓ |  |  |
| 记录排序 | ✓ |              |  | ✓ |
| 颜色代码记录 | ✓ | ✓ | ✓ |  |
| 颜色代码分组 |           | ✓ |  |  |
| 搜索特定记录 | ✓ | ✓ |  | ✓ |
| 与他人共享视图 | ✓ | ✓ | ✓ | ✓ |
| 从视图打开记录的页面 | ✓ | ✓ |    | ✓ |
| 按年份和季度显示记录 |           | ✓ |    |  |
| 按月显示记录 |           | ✓ | ✓ |  |
| 按周显示记录 |           |               | ✓ |  |
| 从视图中导出信息 | ✓ |               |    |  |
| 全屏显示 | ✓ | ✓ | ✓ |  |
| 在视图中创建记录 | ✓ | ✓ | ✓ | ✓ |
| 按连接划分记录 |          | ✓ |    |  |

## 创建或编辑视图 {#create-or-edit-views}

本节中的信息适用于以下视图类型：

* 表
* 时间线
* 日程表

有关列表视图的信息，请参阅[管理列表视图](/help/quicksilver/planning/views/manage-the-list-view.md)。

{{step1-to-planning}}


1. 单击工作区的卡片。

   工作区将打开，记录类型显示为卡片。

1. 单击记录类型卡片。

   此时将打开记录类型页面。

   默认情况下，所选类型的所有记录都会显示在表格视图中。

1. 单击当前视图名称旁边的下拉图标![下拉图标](assets/drop-down-icon.png)，然后单击&#x200B;**+新建视图**。

1. Select中的以下视图类型：

   * 表
   * 时间线
   * 日程表

1. 选择视图类型，然后单击&#x200B;**创建**。 新视图已添加到下拉菜单<!--<span class="preview">in the **My views** section</span>-->。

   <!--<span class="preview">Shared views are listed under the **Shared views** section. </span>-->

   >[!TIP]
   >
   >创建记录类型时，缺省情况下还会创建表格视图。
   >
   >要创建时间轴或日历视图，您为其构建视图的记录类型必须至少有两个日期字段。
   >
   >否则，“时间轴”和“日历”选项将灰显。
   >  

   ![创建视图框](assets/create-view-box.png)

   <!--
    1. <span class="preview">(Optional) From a view you created or that is shared with you, hover over the name of the view, then click the **More** menu ![More menu](assets/more-menu.png) > **Move to section** > choose a section to move the view to another section</span>
        <span class="preview">Or</span>
        <span class="preview">Click **New section** to create a section.</span>
        <span class="preview">The **New section** box opens.</span>
    1. <span class="preview">(Conditional) In the **New section** box, add a name for the section, then click **Create**.</span>
        <span class="preview">![New section box for views](assets/new-section-box-with-create-button.png)</span>
        <span class="preview">The view you selected is placed under the new section. You can move views between sections any time.</span>
        <span class="preview">Sections you create are visible only to you. Other users can create their own sections.</span>
    1. <span class="preview">(Optional) Hover over the name of a section, click the **More** menu ![More menu](assets/more-menu.png), then click **Rename** to rename a section.</span>
    -->
1. （可选）要编辑现有视图，请单击当前视图名称右侧的下拉菜单，然后在&#x200B;**搜索**&#x200B;字段中键入视图名称，然后按键盘上的Enter键。

   >[!TIP]
   >
   >您可以使用以下键盘组合从任何Workfront Planning页面打开全局搜索框并搜索视图：
   >
   >* Ctrl+K for Windows
   >* 适用于Mac的⌘+K
   >
   >![全局搜索框](assets/global-search-box.png)

1. （可选）从视图下拉菜单中，按首选项的顺序拖放视图。

   ![记录类型列表中的查看类型下拉列表](assets/view-types-drop-down-from-record-type-list.png)

1. （视情况而定）创建时间线或日历视图时，单击&#x200B;**下一步**。

   默认情况下，Workfront会为视图提供以下名称之一：

   * `Table < number >`
   * `Timeline < number >`
   * `Calendar < number >`

   该数字是自动生成的增量。

1. （视情况而定）对于将在时间轴或日历视图中显示的记录，Select显示&#x200B;**开始**&#x200B;和&#x200B;**结束日期**。

   >[!NOTE]
   >
   >    您可以从记录日期字段中选择，或从连接的记录或对象类型中选择查找日期字段。
   >
   >在连接记录类型时选择查找字段时，必须为日期字段使用聚合（MAX或MIN）。 仅添加聚合器允许您使用连接的日期作为时间轴和日历视图的开始和结束日期。
   >
   >有关信息，请参阅[连接记录类型](/help/quicksilver/planning/architecture/connect-record-types.md)。

1. 单击&#x200B;**创建**。

   该视图将显示为新选项卡。 视图会按照其创建或与您共享时的时间顺序显示。
1. （可选）单击最后一个视图旁边的&#x200B;**更多**&#x200B;菜单![更多向下插入符号图标视图](assets/more-caret-down-icon-views.png)以显示所选记录类型的所有视图。

   其他视图显示在最后一个视图选项卡之后的&#x200B;**更多**&#x200B;菜单下。 **更多**&#x200B;菜单旁边的数字显示其他视图的数量。
1. （可选）要在创建视图后重命名视图，请单击“视图”下拉菜单，然后单击&#x200B;**更多**&#x200B;菜单![更多](assets/more-menu.png) > **重命名**&#x200B;以更新视图名称

   或

   双击视图名称并开始键入新名称。 <!--ensure there is not another saving step here?!-->

1. （可选）单击&#x200B;**全屏**&#x200B;图标![打开全屏图标](assets/open-full-screen-icon.png)以全屏方式打开任何视图，然后单击&#x200B;**退出全屏**&#x200B;图标![退出全屏图标](assets/exit-full-screen-icon.png)或键盘上的Escape以退出全屏。

1. （可选）要管理特定类型的视图，请参阅以下文章：

   * [管理表视图](/help/quicksilver/planning/views/manage-the-table-view.md)
   * [管理时间线视图](/help/quicksilver/planning/views/manage-the-timeline-view.md)
   * [管理日历视图](/help/quicksilver/planning/views/manage-the-calendar-view.md)

## 在视图中启用实时显示状态指示器

您可以按照视图中的实时状态指示器，查看其他用户是否与您同时编辑记录。

>[!NOTE]
>
>您不能在列表视图中查看实时状态指示器。

默认情况下，与编辑记录信息的其他用户头像将显示在所有记录视图的右上角。

显示表格视图时，还可以查看查看查看记录时其他用户正在编辑的字段。

有关详细信息，请参阅[管理表视图](/help/quicksilver/planning/views/manage-the-table-view.md)。



<!--## Add a view as a favorite - this is not possible yet-->
