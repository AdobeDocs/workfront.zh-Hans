---
title: 编辑工作区
description: 您可以编辑现有工作区的信息，如重命名它。
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 374b6d9c-69a9-4a73-8708-51c14a78c7c9
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/krlFOQ-FeaEJt6oJgGp6FuE-6OaOxeW7sz48WmmuRbE'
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
source-git-commit: 578d30796b90bde9123847cc231e1a7948de4d52
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 0%
---
# 编辑工作区


<span class="preview">此页面上的信息引用了尚未公开的功能。 它仅在“预览”环境中对所有客户可用。 在发布到“预览”版之后，启用了“快速发布”的客户的生产环境中每月还会提供相同的功能。</span>

<span class="preview">有关快速发布的信息，请参阅[为您的组织启用或禁用快速发布](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>



{{planning-important-intro}}

在Adobe Workfront Planning中，工作区是团队计划工作的集中位置。

工作区是团队使用的记录类型的集合，表示团队的工作生命周期。 您可以在Adobe Workfront Planning中完全自定义工作区。

有关创建工作区的信息，请参阅[创建工作区](/help/quicksilver/planning/architecture/create-workspaces.md)。

您对工作区所做的所有更改均对至少具有工作区查看权限的所有用户可见。

您可以通过以下方式编辑工作区：

* 手动。

  本文介绍了如何手动编辑工作区。

* 使用AI支持的规划Designer。 此功能当前仅在有限的Beta项目中可用。

  有关信息，请参阅[Adobe Workfront规划Designer入门](/help/quicksilver/planning/general/planning-ai-designer.md)。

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
   <td><p> Standard</p>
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
   <td>  <p>Manage permissions to the workspace </p>   </td> 
  </tr> 
</tbody> 
</table>
-->

## 编辑工作区

{{step1-to-planning}}

1. （视情况而定）如果您是Workfront管理员，请单击以下任一项：

   * **我所在的工作区**，用于访问您创建的工作区
   * **所有工作区**，用于访问与您共享的工作区或您创建的工作区

   >[!NOTE]
   >
   >无法在&#x200B;**示例工作区**&#x200B;选项卡上编辑工作区。 我们建议使用多工作区模板捆绑包来创建与“示例工作区”选项卡上工作区类似的工作区，并编辑您自己的工作区。 有关信息，请参阅[创建工作区](/help/quicksilver/planning/architecture/create-workspaces.md)。
1. （可选）单击&#x200B;**显示全部**&#x200B;以显示其他工作区。 仅当您拥有两行以上的工作区信息卡时，才会显示&#x200B;**显示所有**&#x200B;链接。
1. （可选） ClicK **显示更少**&#x200B;以限制屏幕上显示的工作区数。
1. <span class="preview">（可选且有条件）在&#x200B;**工作区**&#x200B;选项卡上，将鼠标悬停在工作区卡片上，单击&#x200B;**更多**&#x200B;菜单，然后单击&#x200B;**固定**。</span>

   <span class="preview">工作区已固定到选项卡顶部。 所有其他工作区按字母顺序显示在固定工作区之后。</span>

1. <span class="preview">（可选且有条件）单击固定工作区或&#x200B;**更多**&#x200B;菜单上的&#x200B;**固定**&#x200B;图标![](assets/pin-icon.png)，然后单击&#x200B;**取消固定**&#x200B;以从选项卡顶部的固定工作区区域删除工作区。</span>

1. 要编辑工作区，请执行下列操作之一：

   * 将鼠标悬停在工作区信息卡上，然后单击该信息卡右上角的&#x200B;**更多**&#x200B;菜单![更多](assets/more-menu.png)
     或
   * 单击“工作区”页面右上角的&#x200B;**搜索**&#x200B;图标![搜索图标](assets/search-icon.png)可按名称搜索工作区，单击工作区卡可打开工作区，然后单击工作区名称右侧的&#x200B;**更多**&#x200B;菜单![更多菜单](assets/more-menu.png)。

   >[!TIP]
   >
   >您可以使用以下键盘组合从任何Workfront Planning页面打开全局搜索框并搜索工作区：
   >
   >* Ctrl+K for Windows
   >* 适用于Mac的⌘+K
   >
   >![全局搜索框](assets/global-search-box.png)

1. 单击&#x200B;**编辑**。

   此时会显示&#x200B;**编辑工作区**&#x200B;框。

   ![编辑工作区框](assets/edit-workspace-box.png)

1. 在&#x200B;**编辑工作区**&#x200B;框中更新以下信息：

   * 添加工作区的名称。<!--did they add a label for this field?-->
   * **描述**：添加有关工作区的信息。
   * Select用于与工作区关联的图标。

1. 单击&#x200B;**保存**&#x200B;以关闭“编辑工作区”框并应用更改。

1. （可选）要添加新工作区部分，请执行以下操作之一：

   * 单击工作区底部的&#x200B;**添加部分**。
   * 将鼠标悬停在节名称上，然后单击&#x200B;**更多**&#x200B;菜单![更多菜单](assets/more-menu.png)，然后单击&#x200B;**添加节上面**&#x200B;或&#x200B;**添加节下面**。

1. （可选）要更改节的位置，请执行下列操作之一：

   * 将鼠标悬停在区域名称上，单击&#x200B;**抓取**&#x200B;图标![抓取图标](assets/grab-icon.png)，然后将其拖放到右侧位置。
   * 将鼠标悬停在节名称上，然后单击&#x200B;**更多**&#x200B;菜单![更多菜单](assets/more-menu.png)，然后单击&#x200B;**上移**&#x200B;或&#x200B;**下移**。 部分在工作区中向上或向下移动。

1. （可选）要删除工作区部分，请执行以下操作：

   1. 将鼠标悬停在节名称上，然后单击&#x200B;**更多**&#x200B;菜单![更多菜单](assets/more-menu.png)，然后单击&#x200B;**删除**。<!--add screen shot when UI is final?-->
   1. Select新分区以将所有记录类型移动到该分区，然后单击&#x200B;**删除**。<!--check the button name; logged a bug to change it to "Delete" from "Delete section".-->

      所有记录类型都将移到选择部分，并删除该部分。

1. （可选）单击&#x200B;**添加记录类型**&#x200B;以将记录类型添加到工作区。

   有关信息，请参阅[创建记录类型](/help/quicksilver/planning/architecture/create-record-types.md)。

1. （可选）将鼠标悬停在记录类型卡片上，单击右上角的&#x200B;**更多**&#x200B;菜单![更多](assets/more-menu.png)，然后单击&#x200B;**编辑**&#x200B;以修改记录类型的外观。

   有关信息，请参阅[编辑记录类型](/help/quicksilver/planning/architecture/edit-record-types.md)。

1. （可选）将鼠标悬停在记录类型卡片上，单击右上角的&#x200B;**更多**&#x200B;菜单![更多](assets/more-menu.png)，然后单击&#x200B;**删除**&#x200B;以删除记录类型。

   有关信息，请参阅[删除记录类型](/help/quicksilver/planning/architecture/delete-record-types.md)。

1. （可选）按一下记录类型卡以将其拖放到新位置。 您可以将记录类型从一个工作区区域拖放到另一个工作区区域。

   ![在工作区中拖放记录类型](assets/drag-and-drop-record-types-in-a-workspace.png)

1. （可选）单击工作区右上角的&#x200B;**共享**&#x200B;以与他人共享工作区。

   有关信息，请参阅[共享工作区](/help/quicksilver/planning/access/share-workspaces.md)。
