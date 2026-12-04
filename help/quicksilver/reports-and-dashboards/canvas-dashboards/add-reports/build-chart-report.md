---
product-area: Canvas Dashboards
navigation-topic: report-types
title: 在画布功能板中构建图表报告
description: 可以将您的数据显示为条形图、柱状图、折线图或饼图的图表报表可以添加到画布仪表板中。
author: Courtney
feature: Reports and Dashboards
exl-id: 4262cae8-602f-416d-94b9-409eb9d6241c
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/9ZMHrzOvdpkdnbBapJ65HFLutu0lfYmSOCamto-AU0c
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 67b9e51f20f9f585ff259c68977b45d4bb1e1305
workflow-type: tm+mt
source-wordcount: '1957'
ht-degree: 4%
---
# 在画布功能板中构建图表报告

{{highlighted-preview}}

>[!IMPORTANT]
>
>画布功能板目前仅适用于参与Beta测试阶段的用户。 在此阶段，部分功能可能无法完成或无法按预期工作。 请按照“画布功能板测试版”概述文章中[提供反馈](/help/quicksilver/product-announcements/betas/canvas-dashboards-beta/canvas-dashboards-beta-information.md#provide-feedback)部分的说明提交任何有关您体验的反馈。<br>
>如果您对可能的错误或技术问题有反馈，请向Workfront支持提交票证。 有关详细信息，请参阅[联系客户支持](/help/quicksilver/workfront-basics/tips-tricks-and-troubleshooting/contact-customer-support.md)。<br>


您可以构建图表报表并将其添加到画布功能板，以条形、柱形、折线图或饼形图形式显示您的数据。

![图表报告](assets/chart-report-main.png)

## 访问要求

+++ 展开可查看本文所述功能的访问权限要求。 

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront 包</p></td> 
   <td> 
<p>“任一” </p> 
   </td> 
<tr> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront许可证</p></td> 
   <td> 
<p>标准</p> 
<p>规划</p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>访问级别配置</p></td> 
   <td><p>编辑对报告、功能板和日历的访问权限</p>
  </td> 
  </tr>  
</tbody> 
</table>

有关此表中信息的更多详细信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。
+++

## 先决条件

必须先创建功能板，然后才能构建图表报表。 有关详细信息，请参阅[创建画布功能板](/help/quicksilver/reports-and-dashboards/canvas-dashboards/create-dashboards/create-dashboards.md)。

## 在画布功能板中构建图表报告

有许多配置选项可用于构建图表报告。 在本节中，我们将引导您完成创建规则库的常规过程。

{{step1-to-dashboards}}

1. 在左侧面板中，单击&#x200B;**画布功能板**，然后单击要将报告添加到的功能板的名称。

1. 单击页面右上角的&#x200B;**添加报告**。

1. 在&#x200B;**添加报告**&#x200B;框中，选择&#x200B;**创建报告**。

1. 在左侧，选择&#x200B;**图表**。

1. 单击右上角的&#x200B;**创建报告**。

1. （可选）请按照以下步骤配置&#x200B;**详细信息**&#x200B;部分：

   1. 输入报告&#x200B;**名称**。

   1. 输入报告&#x200B;**描述**。

   1. 如果需要，请取消选中&#x200B;**将额外的系列显示为“其他”**&#x200B;框。

      >[!NOTE]
      >
      >图表最多可显示60个系列。 选中此框后，任何超出限制的系列都将合并到图表中的&#x200B;**其他**&#x200B;分组中。

   1. （可选）在&#x200B;**使用**&#x200B;的访问权限运行此报告字段中，开始键入您希望报告使用的权限的用户名称，然后在用户出现在列表中选择该用户。 当您将报表配置为以其他用户身份运行时，仪表板的所有查看者都会看到相同的数据，无论他们自己的访问级别如何。 如果不选择用户，则每个查看者将根据自己的权限查看数据。

      >[!IMPORTANT]
      >
      >如果所选用户被停用或无法访问相关工作区或记录类型，则报告可能会显示不完整的数据或无法呈现。


1. 选择要创建的图表类型：
   * [条形图、柱状图或折线图](#bar-column-or-line-chart)
   * [饼图](#pie-chart)

### 条形图、柱状图或折线图

>[!NOTE]
>
>根据您选择的字段类型，可能会有其他字段。 下面列出的选项是所有字段类型的标准选项。


1. 在左侧面板中，单击&#x200B;**生成图表** ![生成图表图标](assets/build-chart-icon.png)图标。

1. 在&#x200B;**图表类型**&#x200B;下拉列表中，选择&#x200B;**条形图**、**列**&#x200B;或&#x200B;**行**。
1. 在第二个下拉菜单中，选择栏、列或行类型：
   * **简单**
   * **多系列**
   * **栈叠**

1. 在&#x200B;**底部(X)轴**&#x200B;部分中，选择&#x200B;**更新字段**，然后找到并选择包含将在图表中汇总的数据的字段。
1. 在&#x200B;**聚合类型**&#x200B;下拉列表中，选择数据如何汇总以生成图表输出。
1. （可选）在提供的空间中添加轴标签。
1. （可选）打开&#x200B;**隐藏轴**。
1. （可选）输入&#x200B;**参考线值**&#x200B;以在图表上设置目标或阈值。
1. 从下拉菜单中选择&#x200B;**行类型**。
1. Select第二部分下的&#x200B;**更新字段**&#x200B;按钮，然后找到并选择要在图表中显示的第二个字段。


### 饼图

>[!NOTE]
>
>根据您选择的字段类型，可能会有其他字段。 下面列出的选项是所有字段类型的标准选项。


1. 在左侧面板中，单击&#x200B;**生成图表** ![生成图表图标](assets/build-chart-icon.png)图标。

1. 在&#x200B;**图表类型**&#x200B;下拉列表中，选择&#x200B;**条形图**。
1. 在&#x200B;**量度**&#x200B;部分中，选择&#x200B;**更新字段**，然后查找并选择包含将在图表中汇总的数据的字段。
1. 在&#x200B;**聚合类型**&#x200B;下拉列表中，选择数据如何汇总以生成图表输出。
1. 在&#x200B;**区段**&#x200B;部分中，选择&#x200B;**更新字段**，然后查找并选择包含要在饼图中显示区段的字段。
1. （可选）在&#x200B;**饼图**&#x200B;节中，将&#x200B;**显示区段标签**&#x200B;切换为打开以显示区段标签。
1. （可选）将&#x200B;**显示总计**&#x200B;切换为打开以在图表中间显示总计。 启用时，还有其他选项可用于显示中心标签并选择值格式。

>[!NOTE]
>
>聚合类型显示如下：
>
>* 计数聚合类型：显示的中心值是图表所有区段的计数。
>* 合计合计类型：显示的中心值是数值或货币值的合计值。
>* 平均、最大和最小聚合类型：中心值相应地显示平均值、最大值或最小值。

1. （可选）在“图例”部分中，打开&#x200B;**显示图例**&#x200B;以显示图表图例。

1. （可选）从下拉菜单中选择&#x200B;**图例位置**。

## 配置其他图表报表设置

### 过滤器

在左侧面板中，单击&#x200B;**筛选器** ![筛选器图标](assets/filter-icon.png)图标，然后配置用于确定显示哪些数据的条件。

有关详细信息，请参阅[在画布功能板中筛选报告](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-a-report.md)。

### 深入分析设置

按照以下步骤配置&#x200B;**明细列设置**&#x200B;部分：

1. 在左侧面板中，单击&#x200B;**向下钻取列** ![向下钻取列图标](assets/drilldown-column.png)图标。 图表中的字段会自动显示为右侧预览部分中的列。

1. （可选）要更新任何现有的列配置，请在&#x200B;**当前列**&#x200B;部分中选择要更新的列，然后更新所需的信息（例如，标签、链接状态和条件）。

1. 单击&#x200B;**添加列**，然后选择要显示为表中列的字段。 对要添加的每个列重复此过程。

1. <span class="preview">配置默认排序选项：</span>

   1. <span class="preview">要启用列的排序，请在&#x200B;**列**&#x200B;选项卡上单击&#x200B;**排序** ![排序图标](assets/add-sort-icon.png)图标。</span>
   1. <span class="preview">要将升序或降序设置为默认值，请单击页面顶部附近的&#x200B;**排序**&#x200B;选项卡，然后单击所需列旁边的&#x200B;**升序** ![升序图标](assets/ascending-icon.png)或&#x200B;**降序** ![降序图标](assets/descending-icon.png)排序图标。 表预览更新以反映新的排序顺序。</span>
   1. <span class="preview">要删除按列排序的功能，请单击页面顶部附近的&#x200B;**排序**&#x200B;选项卡，然后单击所需列旁边的&#x200B;**删除** ![升序图标](assets/delete.png)。 表预览更新以反映新的排序顺序。</span>

### 深入分析组设置

1. 在左侧面板中，单击&#x200B;**深入分析组设置** ![组设置](assets/drilldown-group-icon.png)图标，然后为深入分析表添加分组。

1. <span class="preview">（可选）要按特定时间段对日期字段进行分组，请单击&#x200B;**按**&#x200B;分组，然后选择所需的选项。</span>

   有关详细信息，请参阅[&#128279;](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md#configure-drilldown-groupings-in-chart-and-kpi-reports)在画布仪表板的[组报告数据中](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/group-report-data.md)在图表和KPI报告中配置深入分组。

1. 单击&#x200B;**保存**&#x200B;以创建报告并将其添加到仪表板。

## 构建图表报告示例

在此部分中，我们将介绍相关步骤，以创建按项目所有者显示过期任务的柱状图。

{{step1-to-dashboards}}

1. 在左侧面板中，单击&#x200B;**画布功能板**，然后单击要将报告添加到的功能板的名称。

1. 单击页面右上角的&#x200B;**添加报告**。

1. 在&#x200B;**添加报告**&#x200B;框中，选择&#x200B;**创建报告**。

1. 在左侧，选择&#x200B;**图表**。

1. 单击右上角的&#x200B;**创建报告**。

1. 按照以下步骤配置&#x200B;**详细信息**&#x200B;部分：

   1. 输入报告&#x200B;**名称**（例如&#x200B;*项目所有者的过期任务*）。

   1. 输入报告&#x200B;**描述**。

1. 按照以下步骤配置&#x200B;**生成图表**&#x200B;部分：

   1. 在左侧面板中，单击&#x200B;**生成图表**&#x200B;图标。

   1. 在&#x200B;**图表类型**&#x200B;下拉列表中，选择&#x200B;**列**。

   1. 在&#x200B;**列类型**&#x200B;下拉列表中，选择&#x200B;**简单**。

   1. Select **底部(X)轴**&#x200B;部分下的&#x200B;**更新字段**&#x200B;按钮，然后找到并选择&#x200B;**任务** > **项目** > **所有者** > **名称**&#x200B;字段。

      ![更新字段](assets/bottom-x-axis.png)

   1. 单击&#x200B;**左(Y)轴**&#x200B;部分下的&#x200B;**Select字段**&#x200B;按钮，然后找到并选择&#x200B;**任务** > **名称**&#x200B;字段。

   1. 在&#x200B;**聚合类型**&#x200B;下拉列表中，选择&#x200B;**计数**。

      ![聚合类型字段](assets/left-y-axis.png)

1. 按照以下步骤配置&#x200B;**筛选器**&#x200B;部分：

   1. 在左侧面板中，单击&#x200B;**筛选器**&#x200B;图标。

   1. Select **编辑筛选器**。

   1. 单击&#x200B;**添加条件**。

   1. 单击空条件区域，然后选择&#x200B;**选择字段**。

   1. Select **完成百分比**&#x200B;字段。

   1. 在&#x200B;**运算符**&#x200B;下拉列表中，选择&#x200B;**小于**，然后在计算器字段中输入&#x200B;*100*。

   1. 单击&#x200B;**添加条件**，然后单击&#x200B;**选取字段**。

   1. 在&#x200B;**计划完成日期**&#x200B;字段Select。

   1. 在&#x200B;**运算符**&#x200B;下拉列表中，选择&#x200B;**小于**。

   1. 将&#x200B;**设置相对日期**&#x200B;切换为&#x200B;**ON**。

   1. 在求值器字段中输入&#x200B;*$$TODAY*。

      有关详细信息，请参阅[画布功能板的报告筛选器引用](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md)中的[基于日期的通配符筛选器变量](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md#date-based-wildcard-filter-variables)。

      ![计算器字段](assets/add-condition.png)

1. 按照以下步骤配置&#x200B;**明细列设置**&#x200B;部分：

   1. 在左侧面板中，单击&#x200B;**向下钻取列** ![向下钻取列](assets/drilldown-column.png)图标。 图表中的字段会自动显示为右侧预览部分中的列。

   1. 单击&#x200B;**添加列**，然后选择&#x200B;**分配给** > **名称**&#x200B;字段。

   1. 单击&#x200B;**添加列**，然后选择&#x200B;**计划开始日期**&#x200B;字段。

   1. 单击&#x200B;**添加列**，然后选择&#x200B;**规划完成日期**&#x200B;字段。

   1. 单击&#x200B;**添加列**，然后选择&#x200B;**上次更新日期**&#x200B;字段。

   1. （可选）要显示更新时间，请在&#x200B;**当前列**&#x200B;字段中选择&#x200B;**上次更新日期**&#x200B;选项，然后在&#x200B;**日期格式**&#x200B;下拉列表中选择时间值选项。

1. 按照以下步骤配置&#x200B;**深入分析组设置**&#x200B;部分：

   1. 在左侧面板中，单击&#x200B;**群组设置** ![群组设置](assets/drilldown-group-icon.png)图标。

   1. 单击&#x200B;**添加分组**&#x200B;按钮，然后选择&#x200B;**项目** > **名称**&#x200B;字段。

1. 单击&#x200B;**保存**&#x200B;以创建报告并将其添加到仪表板。

## 构建图表报表时的注意事项

### 带有财务数据的报表

在访问级别对财务数据具有“查看”或“编辑”权限的用户仍可在画布功能板可视化图表中查看财务数据，即使已在任务或项目级别删除了“查看财务”权限。

* 在访问级别中不具备财务数据权限的用户，将无法在报告中看到财务数据。
* 能够看到财务数据的用户，仅限于查看其本身已有权限访问的记录（如项目、任务、问题等）。 对于无权访问的记录，用户将无法看到对应的财务数值。
* 报告创建者在将财务数据包含到仪表板中时应谨慎，并注意仪表板的共享对象，以避免发生非预期的访问。

这是一个已知的限制，我们计划在将来解决它。

### 利用字段选择器

**生成图表**&#x200B;节中的&#x200B;**节**&#x200B;下拉列表旨在缩小字段选择器中的选择范围，以便在生成表报告时更容易查找对象。 要开始，请选择一个基本实体对象。

* **所有节**： Workfront和Workfront Planning中的所有对象类型。
* **Workfront对象**：本机Workfront对象。
* **Planning记录类型**： Workfront Planning中定义的自定义记录类型。

![分区下拉列表](assets/sections-dropdown.png)

选择基本实体对象后，**节**&#x200B;下拉列表会更新为可用的字段类型选项以供选择。

* **所有节**：本机字段、自定义字段和相关对象。
* **所有字段**：本机字段和自定义字段（不包括关系）。
* **自定义字段**：自定义表单或Planning记录中的客户定义字段。
* **Workfront字段**：仅本机字段。
* **关系**：连接的记录。

![可报告对象选择](assets/reportable-objects-selection.png)

### 引用子对象

某些父子关系可用于列、筛选器和分组。 有关详细信息，请参阅[画布功能板的报告筛选器引用](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md)中的[引用子对象](/help/quicksilver/reports-and-dashboards/canvas-dashboards/manage-reports/filter-reference.md#referencing-children-objects)。
