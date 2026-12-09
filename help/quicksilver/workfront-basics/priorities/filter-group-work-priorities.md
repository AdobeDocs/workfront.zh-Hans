---
navigation-topic: get-started-with-workfront
title: 按优先级过滤、分组和排序您的工作
description: 您可以使用筛选器查找并查找工作，然后应用分组以使其保持井然有序。
author: Courtney
feature: Get Started with Workfront
recommendations: noDisplay, noCatalog
exl-id: 8eb9dcaf-bba3-466d-b06d-5383991bc4ea
TQID: 'https://experienceleague.adobe.com/PNUMhekotNpz3n3bmmwWdH6fRL1-6b0T0PNwQIeR8Eg'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 9a6ee6e2dfdb3de09092fffd8b4575e093c80703
workflow-type: tm+mt
source-wordcount: '663'
ht-degree: 7%
---
# 使用优先级过滤、分组和排序您的工作

您可以使用筛选器查找要查找的工作，然后应用分组以使其保持井井有条。

优先级显示分配给您的工作项。 您无法在优先级工作列表中看到分配给您团队的工作项。

## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。

您必须具有以下权限才能执行本文中的步骤：

<table style="table-layout:auto"> 
 <col> 
 </col> 
 <col> 
 </col> 
 <tbody> 
  <tr> 
   <td role="rowheader"><strong>Adobe Workfront 包</strong></td> 
   <td> <p>“任一”</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><strong>Adobe Workfront许可证</strong></td> 
   <td> 
   <p>请求或更高版本</p>
   <p>参与者或更高版本</p> 
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><strong>访问级别配置</strong></td> 
   <td> <p>查看或编辑更新所在对象的访问权限</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader"><strong>对象权限</strong></td> 
   <td> <p>查看对对象的访问权限</p></td> 
  </tr> 
 </tbody> 
</table>

*有关详细信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 使用标准筛选器筛选您的工作

您可以筛选分配给您的任务和问题。

{{step1-to-priorities}}

1. 单击工作列表左上角的&#x200B;**筛选器**。
1. 在&#x200B;**标准筛选器**&#x200B;部分中，选择一个或多个筛选器以缩小工作项的范围。
   ![过滤器](assets/filter-060226.png)

   +++展开以查看有关可用筛选器的详细信息
   <table>
     <tbody>
      <tr>
      <th>筛选条件</th>
      <th>描述</th>
      </tr>
       <tr>
         <td>正在努力</td>
         <td>显示您当前处理的项目</td>
       </tr>
       <tr>
         <td>准备开始</td>
         <td>显示项目和 
         <ul>
         <li>没有未完成的前置任务或任务限制</li>
         <p>和</p>
         <li>计划开始日期是过去的日期，或者最多在未来的两周内</li>
         </ul>
         </td>
       </tr>
       <tr>
         <td>未就绪</td>
         <td>显示具有
          <ul>
         <li>未完成的前置任务或阻止处理项目的任务限制</li></ul>
         <p>或</p>
         <ul>
         <li>超过两周后的计划开始日期</li>
         </ul>
          </td>
       </tr>
       <tr>
         <td>已请求</td>
         <td>显示您尚未开始处理的问题</td>
       </tr>
       <tr>
         <td>完成</td>
         <td>显示过去两周内完成的工作。 此筛选器选项不包括审批。</td>
       </tr>
       <tr>
          <td>项目</td>
          <td>显示包含您已被分派的任务或问题的项目</td>
       </tr>
       <tr>
          <td>到期日期</td>
          <td>按计划完成日期显示工作</td>
       </tr>
       <tr>
          <td>我的焦点</td>
          <td>显示已分配焦点级别的任务或问题。 焦点级别由个人用户分配和管理。</td>
       </tr>
       <tr>
          <td>状态</td>
          <td>显示处于新、进行中和完成状态的任务或问题。</td>
       </tr>
     </tbody>
   </table>

   +++

1. （可选）单击&#x200B;**返回默认值**&#x200B;以重置您的选择。

## 使用智能筛选器筛选您的工作

使用自然语言快速筛选工作。

>[!NOTE]
>
>此功能仅适用于使用AI Assistant的Unified Adobe Experience客户。 有关AI助手的详细信息，请参阅[AI助手概述](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md)。

{{step1-to-priorities}}

1. 单击工作列表左上角的&#x200B;**筛选器**。
1. 单击&#x200B;**智能滤镜**。
1. 键入您希望如何筛选您的工作。

   您可以键入如下内容：

   * *显示延迟任务*
   * *显示我的首要任务*
   * *显示今天到期的工作*

## 将您的工作分组

{{step1-to-priorities}}

1. 单击工作列表左上角的&#x200B;**分组**。
1. Select分组，用于整理您的工作列表。

![组](assets/groupings-060226.png)

+++ 展开以查看有关可用组的详细信息

| 组 | 描述 |
|-----------|-------------|
| 项目 | 这将按项目对项分组。 |
| 到期日期 | 这将根据项目到期时间对项目进行分组。 到期日期由计划完成日期确定。 |
| 我的焦点 | 这将根据您分配的焦点级别对项目进行分组。 |
| 状态 | 此操作按以下状态对项目进行分组：新建、进行中、完成。 <br><b>注意</b>：目前无法在“优先级”中使用自定义状态。 |

+++

### 按“我的优先级”或“状态”分组时拖放工作项

按“我的优先级”或“状态”分组时，您可以在类别之间拖放单个工作项。

1. 按&#x200B;**状态**&#x200B;或&#x200B;**我的焦点**&#x200B;对您的工作分组。
2. 将鼠标悬停在工作项上以单击&#x200B;**拖动**&#x200B;图标并将其移动到所需类别。
   ![拖动图标](assets/drag-and-drop.png)

## 对您的工作排序

### 按分组排序

要在分组内对您的工作进行排序，请打开&#x200B;**分组**，然后选择是否要按升序或降序排序。

![分组排序](assets/sort-in-groups.png)

### 对列排序

要对各个列进行排序，请转到该列并单击向下箭头。

![列](assets/sort-columns.png)中的向下箭头

### 展开或折叠所有组节

若要展开或折叠所有组节，请打开&#x200B;**组**，如果分组已折叠，请单击&#x200B;**全部展开**；如果分组已展开，请单击&#x200B;**全部折叠**。

![展开或折叠组](assets/expand-collapse-groups.png)
