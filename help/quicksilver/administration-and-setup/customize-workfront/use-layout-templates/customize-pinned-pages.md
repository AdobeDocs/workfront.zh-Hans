---
title: 使用布局模板自定义固定页面
user-type: administrator
product-area: system-administration;templates;setup
navigation-topic: layout-templates
description: 在布局模板中，您可以将希望用户始终可用的页面固定在Adobe Workfront顶部。 这些页面可以通过主菜单或功能板访问。
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: 55cc75c5-8b8c-48e7-b114-b41fe3d545d8
TQID: 'https://experienceleague.adobe.com/B-e1dKHbwsebC--FculRfneM-uqojz6REb1Fo6O486I'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: d3382524-5489-431b-bde9-271ab257bc37
    internal-label: Workfront Scenario Planner
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: fceb5125-bb41-419a-b0db-31958cb42f6c
    internal-label: Workfront Goals
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4dfc527b7be90a1d9cba77bad4fa0bf79ea6f50a
workflow-type: tm+mt
source-wordcount: '531'
ht-degree: 7%
---
# 使用布局模板自定义固定页面

{{preview-fast-release-general}}

在布局模板中，您可以将希望用户始终可用的页面固定在Adobe Workfront顶部。 这些页面可以通过主菜单![主菜单图标](assets/main-menu-icon-left-nav.png)访问，也可以是功能板。

用户自行添加的任何大头针都会显示在您在布局模板中添加的大头针的右侧。

有关固定页面的详细信息，请参阅[固定页面以自定义工作区](../../../workfront-basics/the-new-workfront-experience/pin-pages.md)。

有关布局模板的更多信息，请参阅[创建和管理布局模板](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md)。

有关组的布局模板的信息，请参阅[创建和修改组的布局模板](../../../administration-and-setup/manage-groups/work-with-group-objects/create-and-modify-a-groups-layout-templates.md)。

配置布局模板后，必须将其分配给用户，以使您所做的更改对其他人可见。 有关将布局模板分配给用户的信息，请参阅[将用户分配给布局模板](../use-layout-templates/assign-users-to-layout-template.md)。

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
   <td><p>标准</p>
       <p>规划</p></td>
  </tr> 
  </tr> 
  <tr> 
   <td>访问级别配置</td> 
   <td> <p>要在系统级别执行这些步骤，您需要系统管理员访问级别。</p>
        <p>要为组执行这些操作，您必须是该组的经理。</p> </td> 
  </tr> 
 </tbody> 
</table>

有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 使用布局模板固定页面

1. 开始处理布局模板，如[创建和管理布局模板](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md)中所述。
1. 在&#x200B;**顶部导航区域**&#x200B;下，单击&#x200B;**添加新pin**。

1. 在出现的下拉菜单中，执行以下任一操作：

   * Select包括以下方面：

     * 日程表
     * 仪表板
     * 文档
     * 目标
     * 主页
     * 我的更新
     * 项目组合
     * 项目群
     * 项目
     * 报告
     * 请求
     * 资源
     * 场景
     * 团队
     * 模板
     * 时间表
     * 用户
     * Blueprint
     * 规划中
     * <span class="preview">自定义应用程序</span>

     >[!NOTE]
     >
     > <span class="preview">自定义应用程序必须单独创建，然后才能作为主菜单选项使用。 有关详细信息，请参阅[使用Adobe App Builder为Workfront创建自定义应用程序](/help/quicksilver/app-builder/app-builder.md)。</span>

     >[!IMPORTANT]
     >
     >要查看“目标”、“方案”和“规划”区域，需要额外的许可证。
     >
     >* 有关Workfront目标的信息，请参阅[Adobe Workfront目标概述](../../../workfront-goals/goal-management/wf-goals-overview.md)。
     >
     >* 有关Workfront Scenario Planner的信息，请参阅[Scenario Planner概述](../../../scenario-planner/scenario-planner-overview.md)。
     >
     >* 有关Workfront Planning的信息，请参阅[Adobe Workfront Planning入门](/help/quicksilver/planning/general/planning-overview.md)。

   * 单击&#x200B;**添加仪表板**。
     * 在&#x200B;**快速链接名称**&#x200B;字段中键入描述性名称。
     * Select功能板类型，然后选择功能板。
     * 单击&#x200B;**添加**。

1. 重复上一步以固定任何其他页面。

1. （可选）要重命名、重新排序和删除固定页面，请执行以下操作：

   1. 单击大头针行中的“更多”菜单图标![更多图标](assets/more-icon.png)，然后选择&#x200B;**管理大头针**。
   1. 在&#x200B;**管理Pin**&#x200B;框中，执行以下一项或多项操作：

      * 单击&#x200B;**编辑**&#x200B;图标可重命名固定页面。 键入新名称，然后单击复选标记图标以进行确认。
      * 按您希望它们显示的顺序拖放固定页面。
      * 单击&#x200B;**删除**&#x200B;图标可从列表中删除固定页面。

1. 继续自定义布局模板。 您可以随时单击&#x200B;**应用**&#x200B;以保存进度。

   或

   如果您已完成自定义，请单击&#x200B;**保存并关闭**。
