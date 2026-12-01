---
navigation-topic: get-started-with-workfront
title: 使用增强列表
description: 增强列表使用表格格式来显示列表项，并且它们具有与标准列表不同的外观。
author: Lisa
feature: Get Started with Workfront
exl-id: 4c25ed54-b147-4fd3-8d00-6f1ba61bbd38
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/2h2QsF799S3w-QTA1sswerywOQvdO9uWZppf5Y-tZvk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: d8cb4b6666f9b113ebe1b085e0045fd1090f6b8d
workflow-type: tm+mt
source-wordcount: '3716'
ht-degree: 1%
---
# 使用增强列表

{{preview-fast-release-general}}

Adobe Workfront的某些区域提供了增强列表。 这些列表使用表格格式来显示列表项，并且它们具有与标准列表不同的外观。 视图的管理也得到了增强，包括筛选、分组、管理列和搜索。

有关标准列表的信息，请参阅[Adobe Workfront中的列表入门](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/view-items-in-a-list.md)。

>[!NOTE]
>
>每个增强型列表的配置方式可能有所不同，以帮助您显示所需的数据。 每个列表都不会使用本文中介绍的每个功能，并且某些列表可能具有仅应用于该列表的专用功能。

## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。

<table style="table-layout:auto">
 <col> 
 <col>
 <tbody> 
  <tr> 
   <td>Adobe Workfront 包</td> 
   <td><p>“任一”</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront许可证</td> 
   <td>
   <p>参与者或更高版本</p>
   <p>请求或更高版本</p></td>
  </tr>
 </tbody> 
</table>

有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 使用增强列表的对象

以下是一些类型的Workfront对象列表，这些列表使用增强列表格式，以及在您有权查看对象时默认显示的一些区域。

>[!NOTE]
>
>此列表并不完整。 其中每个对象列表也可出现在报表或功能板上。 例如，请求报表或包含请求报表的功能板也会显示请求列表。

| Workfront列表 | 对象列表的位置 |
| --- | --- |
| 优先次序 | <ul><li>主页>选择左侧菜单中的“优先级”图标</li><li>主菜单>优先级</li></ul> |
| 请求列表 | <ul><li>主菜单>请求（仅限新体验）</li><li>主页上的我的请求小组件</li></ul> |
| “设置”中的状态、优先级、严重性、条件和汇率列表 | <ul><li>设置>项目首选项>状态</li><li>设置>项目首选项>优先级</li><li>设置>项目首选项>严重程度</li><li>设置>项目偏好设置>条件</li><li>设置>项目首选项>汇率</li></ul> |
| 更新源中操作和跟踪字段的列表 | <ul><li>设置>界面>更新馈送>跟踪的字段选项卡</li> <li>设置>界面>更新信息源>操作选项卡</li></ul> |
| 记分卡列表 | 设置>记分卡 |
| 风险类型列表 | 设置>风险类型 |
| 费率卡上的工作角色和费率列表 | 设置>费率卡>选择费率卡>工作角色和费率 |
| 位置列表 | “设置”>“位置” |
| 翻译列表 | 设置>本地化 |
| 集成列表 | <ul><li>设置>文档> SharePoint集成</li><li>设置>文档>自定义集成</li><li>设置>文档> Experience Manager Assets</li></ul> |
| <span class="preview">布局模板列表</span> | <span class="preview">设置>界面>布局模板</span> |
| <span class="preview">事件通知列表</span> | <ul><li><span class="preview">设置>电子邮件>通知>事件通知</span></li><li><span class="preview">组详细信息页面>事件通知</span></li></ul> |
| 报告列表 | 主菜单>报表（必须打开&#x200B;**使用可共享文件夹**） |
| 队列主题、主题组和路由规则的列表 | <ul><li>项目或模板>队列主题</li><li>项目或模板>主题组</li><li>项目或模板>路由规则</li></ul> |
| 快照列表 | 项目>快照 |
| 用于计费的资源列表 | 项目>计费资源 |
| 前置任务列表 | 设置>任务或模板任务>前置任务 |
| 任务的新高级工作 | 任务>工作>高级 |
| 文档的所有版本视图 | 项目>文档>文档详细信息>所有版本 |
| 讨论区管理员视图 | 讨论区>管理员视图 |
| Adobe云存储上的文档 | 项目，任务，问题，项目组合，项目，模板，模板任务>文档 |
| 方案计划<!--and initiatives-->的列表 | 主菜单>方案 |
| 目标和进度指标清单 | <ul><li>主菜单>目标</li><li>主菜单>目标>进度指示器</li></ul> |
<!--
| <span class="preview">List of iterations</span> | <span class="preview">Team > Iterations</span> |
| <span class="preview">List of risks on a project</span> | <span class="preview">Project > Risks</span> |
| <span class="preview">List of schedules</span> | <span class="preview">Setup > Schedules</span> |
| <span class="preview">List of group schedules</span> | <span class="preview">Setup > Groups > Group > Schedules</span> |
| <span class="preview">List of access levels</span> | <span class="preview">Setup > Access Levels</span> |
| <span class="preview">List of Email Templates</span> | <span class="preview">Setup > Email > Notifications > Email Templates</span> |
| <span class="preview">List of Reminder Notifications</span> | <span class="preview">Setup > Email > Notifications > Reminder Notifications</span> |
| <span class="preview">List of Expense Types</span> | <span class="preview">Setup > Expense Types</span> |
| <span class="preview">List of Billing records for a project</span> | <span class="preview">Project > Billing records</span> |
| <span class="preview">List of Milestone Paths</span> | <span class="preview">Setup > Processes > Milestone Paths</span> |
-->
<!--
| List of expense types | Setup > Expense Types |
| List of rate cards | Setup > Rate Cards |
-->


<!--

| <span class="preview">List of layout templates</span> | <ul><li><span class="preview">Setup > Interface > Layout Templates</span></li><li><span class="preview">Group Detail page > Layout Templates</span></li></ul> |

Under Locations?
| <span class="preview">Lists of timesheet profiles and hour types</span> | <span class="preview"><ul><li>Setup > Timesheets and Hours > Timesheet Profiles</li><li>Setup > Timesheets and Hours > Hour Types</li></ul></span> |

Last, under Scenario Planner
| <span class="preview">Lists of goals and progress indicators</span> | <ul><li><span class="preview">Main Menu > Goals</span></li><li><span class="preview">Main Menu > Goals > Progress Indicators</span></li></ul> |

-->

## 将项目添加到增强列表

>[!NOTE]
>
>并非所有增强型列表都具有本节中介绍的所有元素。

根据您查看的增强列表，执行以下操作之一：

1. 单击列表右上角的&#x200B;**新建**&#x200B;或&#x200B;**添加**&#x200B;蓝色按钮。 此选项会打开一个对话框，您可以在其中输入信息。 数据将另存为表中的新行。

   或

1. 单击列表底部的&#x200B;**新行**。 此选项向表中添加一个新行。 在单元格中双击以输入信息。 每个单元格表示列表项的字段。 字段必须先存在，您才能在列表中看到它们。

   增强列表支持以下字段类型：

   * 单行文本：您可以输入有限的字母数字信息。
   * 数字：必须以数字格式输入信息。
   * 货币：必须以数字格式输入信息，该格式前面带有货币符号。
   * 日期：使用日历选择日期。
   * 日期和时间：使用日历选择日期和时间。
   * 单选或多选下拉菜单：从下拉菜单中Select一个或多个选项。 如果列表支持此选项，则在未找到结果时，可以直接从下拉列表中创建新选项。
   * 预输入：键入现有对象的名称（例如，组或项目的名称），并从建议列表中选择名称。
   * 段落：您可以输入多行字母数字信息。
   * 被分派人（一个或多个用户）：Select一个或多个用户作为列表项的被分派人。
   * 拾色器：从选取器中选择一种颜色，或键入代码，如十六进制或RGB。

   Assignee、Single-select和Multi-select下拉字段支持以下键盘命令：

   * 使用键盘上的向上和向下箭头在项目列表中移动。
   * 按空格键选择项目。
   * 按Delete键删除选定项。

   >[!NOTE]
   >
   >每种字段类型都有自己的编辑选项。 某些字段可能为只读。
   >
   >请注意，并非所有列表都支持所有字段类型。

![增强列表示例](assets/glist-exchange-rates.png)

## 编辑内嵌项目

某些增强列表允许您编辑内联对象。 编辑列表中显示的对象信息时，对象会立即更新。

在列表中：

1. 找到要编辑的项目，然后在列表中的任意字段中单击。
1. 编辑此单元格中的信息，然后按Enter。
1. 按Tab键移至下一个可编辑的单元格。
1. 修改完所有单元格后，按Enter键保存更改。

![编辑增强列表内联](assets/edit-enhanced-list-inline.png)

## 使用操作栏编辑项目

您可以使用增强列表中的操作栏来编辑列表中的项目。 并非所有操作栏都包含相同的选项。 此外，某些列表可能不允许您选择项目，并且操作栏不可用。

1. Select增强列表中项目旁边的复选框。

   操作栏显示在屏幕底部。

   >[!NOTE]
   >
   >根据您编辑的列表，可以选择一个或多个项目以使用操作栏。

1. 单击栏上的操作可编辑项目。 您可以选择以下操作的示例：

   * 视图
   * Edit
   * 删除
   * 复制
   * 移至文件夹
   * 共享

   如果所选项目没有可用的操作，则操作栏会显示“没有可用的操作”。

   ![操作栏示例](assets/glist-action-bar-statuses.png)

1. 将鼠标悬停在列表项的主字段上，然后单击&#x200B;**更多**&#x200B;菜单![更多菜单图标](assets/more-icon.png)以查看其他操作。 某些操作可能特定于此列表。

   >[!TIP]
   >
   >主字段显示在列表的第一列中。

   ![更多菜单示例](assets/glist-more-menu-priorities.png)

## 自定义列

根据在增强列表中查看的对象，可以隐藏、显示或重新排序列表中的列。

1. 单击列表上方的&#x200B;**列**。

   ![显示列示例](assets/display-columns-090126.png)

1. 使用切换可显示或隐藏列表中的列。

   您可以在搜索框中搜索列。

1. 要重新排序列，请单击&#x200B;**拖动**&#x200B;图标![拖动图标](assets/drag-icon.png)并将列移动到所需的位置。 移动列会自动更改列表。

   >[!NOTE]
   >
   >主字段是列表中的第一列。 它固定在第一个位置，不能更改其列。 如果列数很大，则主字段会冻结在左侧，当您水平滚动时，将始终看到主字段。
   >
   >字段名称旁边的图标显示字段类型，如文本或日期字段。

   隐藏列时，**列**&#x200B;按钮上会显示一个指示符。 重新排序列时，不显示该指示符。

   隐藏列的![指示器](assets/glist-columns-hidden-indicator.png)

   某些列表还允许您按首选顺序拖放列本身。

### 重命名列

某些列允许您为列标题保存自定义名称。

1. 将鼠标悬停在该列上，然后单击向下箭头并选择&#x200B;**重命名**。

   ![列](assets/glist-rename-or-sort-column.png)上的Select重命名

1. 在&#x200B;**重命名**&#x200B;对话框中，在&#x200B;**自定义标签**&#x200B;字段中键入列的名称，然后单击&#x200B;**保存**。

   新列名将显示在列表中。

### 使用列管理器添加和删除列

在某些增强列表中可以使用&#x200B;**列管理器**&#x200B;轻松地添加和删除列。 您可以将已存在于Workfront中的系统和自定义字段作为列添加到增强列表中，或从中删除。

添加和删除列：

1. 单击表格右上角的+图标以打开&#x200B;**列管理器**&#x200B;框。
1. 在&#x200B;**可用**&#x200B;列中搜索现有对象字段，然后单击该字段名称右侧的+以将其添加到&#x200B;**已选定**&#x200B;列。
1. 单击&#x200B;**Selected**&#x200B;列中某个字段右侧的 — 将其从列表中删除。

   >[!NOTE]
   >
   >某些字段可能已修复，无法删除。

   <!-- Add info about Properties and KPIs when something gets released with those options -->

1. （可选）要重新排序列，请将鼠标悬停在&#x200B;**已选定**&#x200B;部分中的列名称上，然后单击&#x200B;**拖动**&#x200B;图标![拖动图标](assets/drag-icon.png)。 垂直移动列以按顺序放置它们。
1. 单击&#x200B;**保存**。

   ![列管理器](assets/glist-column-manager.png)

   该列表会根据您所做的选择更新列。

## 自定义行

>[!NOTE]
>
>并非所有增强型列表都具有本节中介绍的所有元素。

要查看列表中的项目总数，请执行下列操作之一：

* 在生产环境中：

  1. 打开增强列表。
  1. 滚动到列表底部。

     项目总数（考虑已应用的任何筛选器）将显示在列表的右下角。

<div class="preview">

* 在“预览”环境中：

  1. 打开增强列表。
  1. 如果可用，请在列表右上角查看快速搜索框左侧的项目总数。
  1. （视情况而定）如果屏幕上默认未显示某些项目，请滚动页面以显示更多项目。

</div>

要更改视图中的行高，请执行以下操作：

1. 单击增强型列表中的&#x200B;**行高**&#x200B;图标![行高图标](assets/row-height-icon.png)。

   这会更新行的垂直长度。 从以下选项中进行选择：
   * 短
   * 标准。 这是默认选项。
   * 媒介
   * 高

要更改行的顺序，请执行以下操作：

1. 将行拖放到您的首选顺序中。

   >[!NOTE]
   >
   >如果应用了排序，则无法手动更改行顺序。

## 更新增强的列表元素

以下元素是增强列表的组件：

* **视图**：使用预设设置定义列表中的列、筛选器和分组
* **筛选器**：限制列表中显示的信息量
* **分组**：根据常用字段组织列表项
* **排序**：根据您为给定字段标识的顺序排列列表中的项
* **搜索**：使用搜索关键词快速查找项目

### 应用并创建视图

>[!NOTE]
>
>并非所有增强型列表都具有本节中介绍的所有元素。

要应用或创建视图，请执行以下操作：

1. 单击&#x200B;**视图**&#x200B;下拉列表并选择现有视图以将其应用于列表

   或

   单击&#x200B;**新建视图**&#x200B;以创建一个视图。

1. （视情况而定）若要添加新视图，请输入视图的名称，然后单击&#x200B;**创建**。
1. （可选）隐藏、显示或重新排列列。 有关详细信息，请参阅[自定义增强列表](#customize-columns-in-an-enhanced-list)中的列。
1. （可选）筛选列表。 有关详细信息，请参阅[增强列表](#filter-items-in-an-enhanced-list)中的筛选项。
1. （可选）对列表中的项目进行分组。 有关详细信息，请参阅本文中的[增强列表](#group-items-in-an-enhanced-list)中的组项目部分。

   对视图的更改会自动保存。 下次应用此视图时，列和筛选器设置将保持其设置方式。

### 共享视图

>[!NOTE]
>
>并非所有增强型列表都具有本节中介绍的所有元素。

在&#x200B;**视图**&#x200B;下拉列表中，您可能会看到按以下三个部分组织的视图：

* **系统视图**：系统管理员分配给您的视图。 您无法共享系统视图。
* **共享视图**：其他用户与您共享的视图。
* **我的视图**：您创建的可与他人共享的视图。 您可以与其他用户、团队或组共享视图。

共享视图时，将包含所有视图元素（列、筛选器和分组）。

您还可以创建自定义分区。 有关信息，请参阅本文中的[为视图](#create-custom-sections-for-views)创建自定义分区。

要共享视图：

1. 在&#x200B;**视图**&#x200B;下拉列表中，将鼠标悬停在要共享的&#x200B;**我的视图**&#x200B;中的视图上，单击&#x200B;**更多**&#x200B;菜单![更多菜单](assets/more-icon.png)，然后单击&#x200B;**共享**。
1. 在“共享”对话框中，输入要与其共享视图的用户、团队、组、公司或工作角色的名称，然后在它们出现时从列表中选择它们。

   您可以向收件人授予以下权限：

   * **视图**：用户可以将该视图应用于列表，但不能共享它。

     当查看访问用户更新视图时，这些更改将保存到用户的个人偏好设置中。 视图名称上的蓝色圆点（在用户的&#x200B;**共享视图**&#x200B;中）显示个人更新已应用于视图。

   * **管理**：用户可以重命名、共享或删除视图，以及编辑视图的元素。

     当“管理访问权限”用户对该视图进行更改时，所有拥有与其共享该视图的用户都将在将该视图应用于列表时看到这些更新。

1. 单击&#x200B;**保存**。

   如果您与某个用户共享视图，然后移除该访问权限，则该视图将从该用户的&#x200B;**共享视图**&#x200B;中移除。 如果用户删除其访问权限时已将共享视图应用于列表，则应用系统默认视图。

### 复制视图

>[!NOTE]
>
>并非所有增强型列表都具有本节中介绍的所有元素。

当您与他人共享没有编辑权限的视图时，您可以复制该视图并使用新名称保存它。 必须先更改视图，然后才能复制它。

1. 在“视图”下拉列表中，将鼠标悬停在您修改了设置并要复制的&#x200B;**共享视图**&#x200B;中的视图上，单击&#x200B;**更多**&#x200B;菜单![更多菜单](assets/more-icon.png)，然后单击&#x200B;**使用首选项复制**。

   系统会自动创建新视图。 复制的视图的名称遵循以下模式： `Original view name (copy)`它显示在视图的&#x200B;**我的视图**&#x200B;部分。

   您是此视图的所有者，可以重命名、编辑、共享或删除此视图。 如果原始视图的所有者删除了您对该视图的共享访问权限，则您仍有权访问通过复制共享原始视图而创建的视图。

   >[!NOTE]
   >
   >仅当您对与您共享的视图进行更改时，**复制并首选项**&#x200B;选项才可用。

<!--
At release, replace "Copy a view" section above with this:

### Copy a view

Depending on which environment you use to copy a view, do one of the following actions, described in the next two sections. 

#### Copy a view in the Production environment

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

When a view is shared with you to which you do not have permission to edit, you can copy the view and save it with a new name. You must first make changes to the view before you can copy it.

1. In the Views dropdown, hover over the view in **Shared Views** that you modified the settings of and want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy with preferences**.

   A new view is created automatically. The name of the copied view follows the pattern `Original view name (copy)`, and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the owner of the original view removes your shared access to that view, you still have access to the view that you created by copying the shared original.

   >[!NOTE]
   >
   >The **Copy with preferences** option is only available when you have made changes to a view that was shared with you.

<div class="preview">

#### Copy a view in the Preview environment

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

There are two ways to copy a view:

* Copy a view with its original settings. This copy option is available for views that you manage, in the **My Views** section, as well as views that you do not have permission to edit, such as system views and views that were shared with you.

   This option removes any settings that you changed in the view and copies the original settings.

* Copy a view that you have modified. This copy option is available for views that you do not have permission to edit, such as system views and views that were shared with you.

   This option copies all modifications that you have made to the view settings.

To copy a view with its original settings:

1. In the Views dropdown, hover over the view in **System Views**, **Shared Views**, or **My Views** that you want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy**.

   A new view is created automatically. The name of the copied view follows the pattern `Original view name (copy)`, and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the original view was shared with you and its owner removes your shared access to that view, you still have access to the view that you created by copying the original.

   >[!NOTE]
   >
   >The **Copy** option is available on all views.

To copy a view with your modifications:

1. In the Views dropdown, hover over the view in **System Views** or **Shared Views** that you modified the settings of and want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy with my changes**.

   A new view is created automatically. The name of the copied view follows the pattern `Original view name (copy)`, and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the owner of the original view removes your shared access to that view, you still have access to the view that you created by copying the original.

   >[!NOTE]
   >
   >The **Copy with my changes** option is only available when you have made changes to a system view or a view that was shared with you.

</div>

-->

### 重置视图

>[!NOTE]
>
>并非所有增强型列表都具有本节中介绍的所有元素。

当某个视图与您共享，而您没有权限编辑时，如果更新了该视图，则可以将其重置回原始视图。

1. 在&#x200B;**视图**&#x200B;下拉列表中，将鼠标悬停在要重置的&#x200B;**共享视图**&#x200B;中的视图上，单击&#x200B;**更多**&#x200B;菜单![更多菜单](assets/more-icon.png)，然后单击&#x200B;**重置为默认值**。

   视图元素（列、筛选器和分组）将重置为与您共享的原始设置。

   >[!NOTE]
   >
   >**重置为默认值**&#x200B;选项仅在您对与您共享的视图进行更改后可用。

   ![复制和重置视图选项](assets/glist-copy-view-shared-with-you.png)

### 在视图中应用条件格式

>[!NOTE]
>
>并非所有增强型列表都具有本节中介绍的所有元素。

条件格式可帮助您根据通用标准突出显示视图中的重要信息。

1. 单击&#x200B;**格式化单元格**&#x200B;图标![格式化单元格图标](assets/format-cells-icon.png)。 将打开&#x200B;**格式**&#x200B;框。

1. 单击&#x200B;**添加条件**。
1. 在&#x200B;**If**&#x200B;行中，选择一个字段并选择字段值并添加修饰符。 修改量会根据您选择的字段类型而发生更改。

   >[!TIP]
   >
   >只有增强列表中可见的字段可用于条件格式。

1. （可选）单击&#x200B;**与另一个字段比较**&#x200B;图标![与另一个字段比较](assets/compare-to-another-field-icon.png)，而不是添加字段值，然后选择要将其值与选定字段的值进行比较的字段。 例如，您可以比较请求项中的主题和描述字段。

   >[!TIP]
   >
   >只有列表视图中可见的字段可用于条件格式。 您比较的字段必须属于相同类型。

1. （可选）单击&#x200B;**If**&#x200B;行中的&#x200B;**添加条件**&#x200B;以将更多条件添加到同一规则。

   >[!TIP]
   >
   >在一个条件规则中最多可添加10个条件，一个字段最多可有20个规则。

1. 单击条件之间的&#x200B;**Or**&#x200B;连接器以更改为&#x200B;**And**，并指示必须同时满足多个条件。 **或**&#x200B;是默认连接器。
1. 在&#x200B;**格式**&#x200B;行中，选择一个字段以指示将设置哪一列的格式。
1. （可选）单击所选字段旁边的&#x200B;**颜色圆圈**&#x200B;图标![颜色格式图标](assets/color-format-icon.png)，展开该字段并在&#x200B;**单元格填充**&#x200B;区域中选择其他颜色以更改单元格中背景的颜色，或者从&#x200B;**文本颜色**&#x200B;区域中选择颜色以更改单元格中文本的颜色。
1. 单击&#x200B;**文本格式**&#x200B;图标![文本格式图标](assets/text-format-icon.png)并从以下选项中选择以设置单元格中文本的格式：
   * 粗体
   * 斜体

1. 打开&#x200B;**应用到行**&#x200B;设置以将格式应用到满足条件的字段的整行。

1. （可选）在&#x200B;**格式**&#x200B;框中单击&#x200B;**添加条件**&#x200B;为其他字段添加其他规则并重复上述步骤。
1. （可选）单击&#x200B;**全部清除**&#x200B;以删除所有格式。
1. 单击&#x200B;**格式**&#x200B;框外部以将其关闭。

   这会将您返回到列表视图。
   格式设置将立即应用于列表视图。
   **设置单元格格式**&#x200B;图标旁有一个蓝点，表示该视图应用了特殊格式。

### 筛选增强列表中的项目

>[!NOTE]
>
>并非所有增强型列表都具有本节中介绍的所有元素。

过滤器可帮助您减少在列表中显示的信息量。

1. 单击列表上方的&#x200B;**筛选器**。
1. 在“筛选器”框中，单击&#x200B;**添加条件**。
1. Select要作为筛选依据的字段。
1. Select过滤器修饰符，例如“为任何”、“不为”、“早于”或“晚于”。 根据过滤依据的字段类型，修改量选项会有所不同。

   <!--

   >[!TIP]
   >
   >   <span class="preview">When you filter by date, you can apply relative dates to make the filter more flexible. The results update every time the view loads without having to modify the filter. Choose from the following relative dates: </span>
   >
   >    <div class="preview">
   >
   >   * **Is today**
   >   * **Is yesterday**
   >   * **Is tomorrow**
   >   * **Is this month**
   >   * **Is last month**
   >   * **Is next month**
   >
   >  </div>

   -->

1. Select字段值。 根据筛选依据的字段类型，系统可能会提示您从列表中选择项目、搜索该项目或使用日历选择日期范围。

   ![在增强列表中过滤](assets/glist-filter-with-options.png)

   该过滤器将自动应用于列表。

   >[!TIP]
   >
   >要应用个性化过滤器，请为字段值选择以下选项之一：
   >
   >* **我（已登录的用户）**&#x200B;在引用用户的字段中引用已登录的用户。
   >
   >* **我的团队**&#x200B;或&#x200B;**我的主团队**&#x200B;在引用团队的字段中引用您的团队。
   >
   >* **我的群组**&#x200B;或&#x200B;**我的主群组**&#x200B;在引用群组的字段中引用您的群组。
   >
   >* **我的公司**&#x200B;在引用公司的字段中引用您的公司。
   > 
   >* **我的角色**&#x200B;或&#x200B;**我的主要角色**&#x200B;在引用角色的字段中引用您的工作角色。

1. 单击&#x200B;**添加条件**&#x200B;以向筛选器添加其他条件。

   您可以通过AND或OR连接器连接多个过滤器。

1. 应用筛选器后，您可以再次打开&#x200B;**筛选器**&#x200B;选项以更改筛选器选项或清除所有筛选器。

   将筛选器应用于列表时，**筛选器**&#x200B;按钮上将显示一个指示器。

   ![已应用筛选指示器](assets/glist-filter-applied-indicator.png)

### 将增强列表中的项目分组

>[!NOTE]
>
>并非所有增强型列表都具有本节中介绍的所有元素。

分组根据特定条件将列表上的对象划分为多个区域。

Workfront提供了有限数量的预定义分组，您无法对其进行修改。

1. 单击列表上方的&#x200B;**分组**。
1. Select分组，用于整理您的列表。

   ![Select分组](assets/glist-grouping-choose-a-group-by.png)

1. 单击&#x200B;**全部折叠**&#x200B;以显示包含所有分组的列表。 默认选项是显示展开所有分组的列表。<!--Delete this line at January release-->
1. 应用分组后，您可以再次打开分组选项以一次折叠或展开所有分组，将分组更改为按其他字段分组，或清除所有分组。

   ![在增强列表中分组](assets/glist-group-by-due-date-priorities.png)<!--Swap this out at January release to not show the collapse all button-->

   将分组应用于列表时，**分组**&#x200B;按钮上将显示一个指示符。

   ![分组已应用指示器](assets/glist-grouping-applied-indicator.png)

   <span class="preview">要折叠或展开列表中的所有分组，请单击第一列标题旁边的箭头。</span>

   <span class="preview">![折叠所有分组](assets/collapse-expand-all-groupings.png)</span>

### 在增强列表中排序

>[!NOTE]
>
>并非所有增强型列表都具有本节中介绍的所有元素。

要对各个列进行排序：

1. 将鼠标悬停在该列上，然后单击向下箭头并选择&#x200B;**排序**。

   列名旁边的图标表示该列表按该列中的值和排序方向排序。

   >[!NOTE]
   >
   >某些列可能无法排序，具体取决于列表。

   ![按列排序](assets/glist-sort-by-column.png)

1. （可选）要对分组中的工作进行排序，请单击&#x200B;**分组**，转到所应用分组的行，单击排序器下拉列表，然后选择升序或降序。

   ![在分组中排序](assets/sort-in-groups.png)

   >[!TIP]
   >
   >排序顺序因您排序的字段类型而异。

## 在增强列表中搜索

>[!NOTE]
>
>并非所有增强型列表都具有本节中介绍的所有元素。

1. 在列表右上角的&#x200B;**搜索**&#x200B;框中键入要搜索的关键字。

   在生产环境中，当您键入内容时，结果会在列表中突出显示。

   <span class="preview">在“预览”环境中，将筛选列表以仅显示符合搜索条件的项目。 快速搜索框左侧的记录总数被找到的项目数替换。</span>

   ![个突出显示的搜索词](assets/glist-search-highlighted.png)

   >[!NOTE]
   >
   >搜索将查看所有列表项中的所有列。 如果列表较长，则搜索将包含您可能需要滚动才能查看的项目。 过滤列表后，搜索仅查看当前显示的内容。

## 导出增强列表

>[!NOTE]
>
>并非所有增强型列表都具有本节中介绍的所有元素。

您可以将增强型列表中的某些信息导出为.CSV或Excel文件。

1. 在增强列表中，单击页面右上角的&#x200B;**导出**。
1. Select提供以下任一选项：

   * CSV
   * XLSX
1. 浏览到保存文件的位置，然后保存该文件。

<!--

<div class="preview">

## Create custom sections for views

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

In addition to the default sections that list views are organized by, you can add custom sections.

1. (Optional) From a view you created or that is shared with you, hover over the name of the view, then click the **More** menu ![More menu](assets/more-icon.png) > **Move to section** > choose a section to move the view to another section

   Or

   Click **New section** to create a section.

   The **New section** box opens.
1. (Conditional) In the **New section** box, add a name for the section, then click **Create**.


   The view you selected is placed under the new section. You can move views between sections any time.
   Sections you create are visible only to you. Other users can create their own sections.

1. (Optional) Hover over the name of a section, click the **More** menu ![More menu](assets/more-icon.png), then click **Rename** to rename a section.

</div>
-->


