---
title: 为Adobe Workfront Planning配置自定义季度
description: 您可以在系统级别日历中配置自定义季度、周、事件和假日，使其在Planning时间线视图中可用。
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:05:24.237Z'
TQID: 'https://experienceleague.adobe.com/JIJ8wKReXCs81KDTSOSZfxl-9ZR-VH1GWYq4rrG-Pf8'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '1495'
ht-degree: 2%
---
<!--add to TOC-->
<!--add to miniTOC-->

# 为Adobe Workfront Planning配置自定义季度

<!--at Production release - change the title to: Configure Dates and events for Adobe Workfront Planning-->

{{planning-important-intro}}

<span class="preview">此页面上高亮显示的信息引用了尚未公开的功能。 它仅在“预览”环境中对所有客户可用。 在发布到“预览”版之后，启用了“快速发布”的客户的生产环境中每月还会提供相同的功能。</span>

<span class="preview">有关快速发布的信息，请参阅[为您的组织启用或禁用快速发布](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>


作为Workfront管理员，您可以在为组织配置自定义季度时为Adobe Workfront Planning创建自定义事件日历。

根据贵公司已购买的产品，您可以在Workfront设置区域中配置以下季度数：

* 仅购买Workfront的客户最多可以为其Adobe Workfront系统配置八个自定义季度。

* 购买了Workfront和Workfront Planning的客户可以为其Workfront系统配置最多100个季度，Planning中也提供了这些季度。

* 购买Workfront和Workfront Planning的客户可以为每个自定义季度配置自定义周数。 自定义周在Planning时间线视图中可见。

您可以在自定义事件日历中包含以下内容：

* 自定义季度和周
* <span class="preview">与您所在位置相关的地区公共假日</span>
* <span class="preview">自定义事件</span>

设置这些事件后，如果在该视图的“设置”区域中启用，组织中的每个人都会在时间轴视图中看到这些事件。

有关信息，请参阅[管理时间线视图](/help/quicksilver/planning/views/manage-the-timeline-view.md)。

此功能也在Workfront的协作和其他MCP工具中可用。

>[!IMPORTANT]
>
>本文介绍了当您的公司购买工作流包以外的其他Workfront规划包时，如何配置自定义季度、周、日期和事件。 作为独立包购买而没有规划包时，此处描述的功能在Workfront中不可用。
>
>有关在组织未购买Planning包时为Workfront Planning配置自定义季度信息，请参阅[启用自定义季度](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)。


## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] 包</td> 
   <td><p>“任一”</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] 包</td> 
   <td><p>作为独立产品购买时，除了Workfront包之外的任何Planning包，或任何Planning包</p></td> 
  </tr>
  <tr> 
   <td>[!DNL Adobe Workfront] 许可证</td> 
   <td><p>[!UICONTROL Workflow Standard]（如果购买了工作流包）</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] 许可证</td> 
   <td><p>[!UICONTROL 规划标准]</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>访问级别配置</td> 
   <td>[!UICONTROL 系统管理员]</td> 
  </tr> 
 </tbody> 
</table>

有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 为Workfront规划配置自定义季度、日期和事件

<!--title might change at production??-->

根据您访问的环境，配置自定义季度、日期和事件的方式会有所不同。

### 在生产环境中为Workfront Planning设置自定义季度

{{step-1-to-setup}}

1. 单击&#x200B;**[!UICONTROL 自定义季度]**。

1. Select **[!UICONTROL 启用自定义季度]**。

1. 键入自定义季度名称。 例如，“2021年第一季度财政年度。”
1. 自定义季度的Select开始和结束日期。

1. （可选）Select **开始新的自定义周顺序**&#x200B;选项。

   选择此选项后，在Planning时间线视图中，将自定义季度的开始设置为季度的第一个自定义周的开始。
1. （可选）在&#x200B;**自定义周标签格式**&#x200B;区域，为自定义周标签选择&#x200B;**格式**。 从以下选项中进行选择：

   * **W1、W2、W3 ...** 。 这是默认格式。
   * **FW1、FW2、FW3...**
   * **第1周，第2周，第3周……**
   * **自定义**

1. （视情况而定）如果您为&#x200B;**Format**&#x200B;字段选择&#x200B;**Custom**，请键入&#x200B;**Custom label**&#x200B;以标识自定义周。

   自定义周显示在Planning时间线视图中。

   >[!TIP]
   >
   >添加自定义标签时，最多可键入100个字符。
   >
   >您可以指定第一周的名称，以下几周将使用相同的标签，后跟一个序列号。
   >
   >例如，“财政周”的&#x200B;**自定义标签**&#x200B;将添加“财政周1、财政周2、财政周3...”的标签 接下来的几周。

1. （可选）单击&#x200B;**[!UICONTROL 添加自定义季度]**&#x200B;可向系统中添加其他自定义季度。

1. （可选且视情况而定）要在Workfront Planning中查看自定义季度和周，请转到记录类型页面并打开时间线视图。 该视图显示新的自定义季度和周。

   >[!TIP]
   >
   >如果刚刚配置了这些参数，则可能需要刷新页面。


   有关信息，请参阅[管理时间线视图](/help/quicksilver/planning/views/manage-the-timeline-view.md)。

   >[!IMPORTANT]
   >
   > 如果自定义季度之间存在间隔或重叠，则无法保存这些季度。
   >![包含重叠警告的自定义季度](assets/custom-quarters-with-overlap-warning-red-outline.png)

   <!--
    1. (Optional and conditional) If your company purchased only [!DNL Workfront], without [!DNL Workfront Planning], create a reporting element that refers to the fiscal quarters.
    **Example:** Create a filter for a [!UICONTROL project] list and include the Planned Completion Date of a project referencing the custom quarters.
    ![Project filter with custom quarters](assets/example-of-project-filter-with-custom-quarters.png)
    The references to "This Quarter", "Next Quarter", and "Last Quarter" are replaced with new references to the custom quarters.
    For information about reporting elements, see [Reporting elements: filters, views, and groupings](../../../reports-and-dashboards/reports/reporting-elements/reporting-elements-filters-views-groupings.md).
    For information about creating filters, see [Create or edit filters in [!DNL Adobe Workfront]](../../../reports-and-dashboards/reports/reporting-elements/create-filters.md).
    -->

1. （可选）转到记录类型页面并打开时间线视图。 视图将显示新的自定义季度。

   有关信息，请参阅[管理时间线视图](/help/quicksilver/planning/views/manage-the-timeline-view.md)。

   有关在Workfront中查看自定义季度的信息，请参阅[启用自定义季度](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)。

<div class="preview">

### 在“预览”环境中为Workfront Planning设置自定义季度

除了自定义季度和周之外，您还可以将自定义事件和假日添加到Planning时间线视图中。

{{step-1-to-setup}}

1. 单击&#x200B;**[!UICONTROL 日期和事件]**。
1. 单击以下选项之一，然后执行以下部分中的步骤：

   * [自定义季度](#configure-custom-quarters)
   * [地区节假日](#configure-regional-holidays)
   * [自定义事件](#configure-custom-events)

#### 配置自定义季度

1. 开始按如上所述配置&#x200B;**日期和事件**，然后单击&#x200B;**自定义季度**。

   计划的![自定义季度](assets/custom-quarters-in-setup-dates-and-times-for-planning.png)

1. 键入自定义季度名称。 例如，“2021年第一季度财政年度。”
1. 自定义季度的Select开始和结束日期。

1. （可选）Select **开始新的自定义周顺序**&#x200B;选项。

   选择此选项后，在Planning时间线视图中，将自定义季度的开始设置为季度的第一个自定义周的开始。
1. （可选）在&#x200B;**自定义周标签格式**&#x200B;区域，为自定义周标签选择&#x200B;**格式**。 从以下选项中进行选择：

   * **W1、W2、W3 ...** 。 这是默认格式。
   * **FW1、FW2、FW3...**
   * **第1周，第2周，第3周……**
   * **自定义**

1. （视情况而定）如果您为&#x200B;**Format**&#x200B;字段选择&#x200B;**Custom**，请键入&#x200B;**Custom label**&#x200B;以标识自定义周。

   自定义周显示在Planning时间线视图中。

   >[!TIP]
   >
   >添加自定义标签时，最多可键入100个字符。
   >
   >您可以指定第一周的名称，以下几周将使用相同的标签，后跟一个序列号。
   >
   >例如，“财政周”的&#x200B;**自定义标签**&#x200B;将添加“财政周1、财政周2、财政周3...”的标签 接下来的几周。

1. （可选）单击&#x200B;**[!UICONTROL 添加自定义季度]**&#x200B;可向系统中添加其他自定义季度。

   >[!IMPORTANT]
   >
   > 如果贵公司购买了[!DNL Workfront Planning]，并且各季度之间存在间隔或重叠，则无法保存自定义季度。
   >![带有重叠警告的自定义季度](assets/custom-quarters-with-overlap-warning-red-outline.png)
   >季度之间的间隔和重叠仅允许[!DNL Workfront]个客户使用。

1. （可选且视情况而定）要在Workfront Planning中查看自定义季度和周，请转到记录类型页面并打开时间线视图。 该视图显示新的自定义季度和周。

   有关信息，请参阅[管理时间线视图](/help/quicksilver/planning/views/manage-the-timeline-view.md)。

   有关在Workfront中查看自定义季度的信息，请参阅[启用自定义季度](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)。


#### 配置区域假日

1. 按如上所述开始配置&#x200B;**日期和事件**，然后单击&#x200B;**区域假日**。

   ![设置中的区域假日](assets/regional-holidays-in-setup.png)

1. 在&#x200B;**未选择的日历**&#x200B;搜索框中开始键入国家/地区名称，然后单击+图标以将其添加到&#x200B;**已选择的日历**&#x200B;列表，或选择要添加到日历的个别假日。

   在右侧的日历预览中，您开始看到与所选日历或假日关联的假日。

   Workfront配置可用的日历，并且无法编辑它们。
1. （可选）展开其中一个选定的日历，并取消选择不想包含的假日。

   日历会自动保存。

1. 转到&#x200B;**主菜单** > **计划** >工作区>记录类型>时间线视图，查看时间线视图顶部的&#x200B;**假日和事件**&#x200B;部分。 您必须选择以在视图的&#x200B;**设置**&#x200B;中显示此分区。

   有关信息，请参阅[管理时间线视图](/help/quicksilver/planning/views/manage-the-timeline-view.md)。

#### 配置自定义事件

1. 按如上所述开始配置&#x200B;**日期和事件**，然后单击&#x200B;**自定义事件**。

   安装程序中的![自定义事件](assets/custom-events-in-setup.png)

1. 执行下列操作之一：

   * 在默认&#x200B;**自定义事件**&#x200B;日历中开始键入事件的名称，并添加&#x200B;**开始日期**&#x200B;和&#x200B;**结束日期**。

     >[!TIP]
     >
     >自定义事件日历默认可用，但管理员可能会对其进行重命名。
   * 从&#x200B;**下拉菜单**&#x200B;中，选择其他日历，或单击&#x200B;**新建活动日历**&#x200B;以创建一个日历。 添加&#x200B;**名称**，然后单击&#x200B;**创建**。
   * 单击&#x200B;**上载文件**&#x200B;可添加包含您的事件的CSV、Excel或iCalendar (.ics)文件。
   * 双击日历中的某一天以打开&#x200B;**新事件**&#x200B;框并添加自定义事件，选择&#x200B;**名称**、**事件日历**、**颜色**、**开始日期**&#x200B;和&#x200B;**结束日期**&#x200B;以保存它。

   在右侧的日历预览中，您开始看到选定日历中的事件。

   日历会自动保存。
1. （可选）要从日历中删除事件，请将鼠标悬停在日历左侧列表中该事件的名称上，然后单击“**更多**”>“**删除**”。 该事件将立即从日历中删除，并且无法恢复。

1. 转到&#x200B;**主菜单** > **计划** >工作区>记录类型>时间线视图，查看时间线视图顶部的&#x200B;**假日和事件**&#x200B;部分。 您必须选择以在视图的&#x200B;**设置**&#x200B;中显示此分区。

   有关信息，请参阅[管理时间线视图](/help/quicksilver/planning/views/manage-the-timeline-view.md)。

</div>
