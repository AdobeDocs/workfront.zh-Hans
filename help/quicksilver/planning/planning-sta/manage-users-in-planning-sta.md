---
title: 在Adobe Workfront Planning中作为独立产品管理用户
description: 本文介绍了将Planning作为独立产品购买时，如何在Adobe Workfront Planning中管理用户和团队。
author: Alina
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
source-git-commit: 794654629c4ae17208182ce05ff7a1211bf9ec64
workflow-type: tm+mt
source-wordcount: '850'
ht-degree: 0%
---

# 在Adobe Workfront Planning中作为独立产品管理用户

>[!IMPORTANT]
>
>本文中的信息是指Adobe Workfront Planning（作为独立产品购买时）。 当您的公司购买了仅限Adobe Workfront Planning的软件包，但没有购买Workfront Workflow软件包时，请参阅本文。
>
>有关与Workfront包一起购买时的Adobe Workfront Planning的信息，请参阅[Adobe Workfront Planning入门](/help/quicksilver/planning/general/planning-overview.md)。
>

您可以在Adobe Workfront Planning中作为独立产品管理用户，其方式与在Adobe Workfront中管理用户类似。

在Workfront Planning中可分配用户的访问级别存在一些限制。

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
   <td role="rowheader"><p>Adobe Workfront规划包</p></td> 
   <td> 
<p>任何Workfront Planning作为独立包</p>

</td> </tr>
  <tr> 
   <td role="rowheader"><p>Adobe Workfront许可证</p></td> 
   <td><p>规划管理员</p>
   </td> 
  </tr>

</tbody> 
</table>

有关将Workfront作为独立包所需的访问权限的更多信息，请参阅[将Adobe Workfront计划作为独立产品所需的访问权限](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md)。
+++    

## Adobe Workfront Planning中的访问级别

作为独立产品购买时，您可以在Workfront Planning中为用户分配以下访问级别：

* 规划管理员
* 规划标准

有关每次访问中包含的功能的详细信息，请参阅[作为独立产品的Adobe Workfront Planning所需的访问](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md)。

在Workfront Planning中作为独立产品使用访问级别时，请考虑以下事项：

<!--* In the Production environment: modify indent here*******-->

* 您不能在Workfront Planning中创建或修改访问级别。 它们已预配置。

* 将用户添加到Adobe Admin Console后，系统会自动将用户分配到Workfront Planning中的此访问级别，并且无法在Planning中编辑其访问级别。 将用户作为管理员添加到Adobe Admin Console时，会自动将他们分配为Planning中的系统管理员。
* 在将Planning标准访问级别添加到Admin Console后，您只能将其分配给Planning中的用户。 这是您可以手动分配给用户的唯一访问级别。

<!--
<div class="preview">

* In the Preview environment:

    * You can configure and assign custom access levels in Workfront Planning. 

    * After you add a user to the Adobe Admin Console, you can assign them a custom access level in Planning. 
    * You can only assign a Planning Standard license to an access level in Planning. This is the only license available to assign to an access level in Planning when purchased as a standalone product. 

        For information, see [Manage your instance of Adobe Workfront Planning as a standalone product](/help/quicksilver/planning/planning-sta/manage-planning-sta-instance.md). 

</div>
-->

## 在Workfront Planning中作为独立产品管理用户

1. 作为Planning管理员，执行下列操作之一：

   * 如果您是新的Workfront Planning客户，您将收到来自Adobe Workfront的电子邮件，提醒您现在在Adobe Workfront中有一个帐户。 使用电子邮件中的链接登录到Admin Console。

   * 如果您是现有的Workfront规划管理员，并且希望将其他人添加到您的帐户，请登录到Admin Console。

   有关信息，请参阅[在Adobe Admin Console中管理用户](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md)。

1. 在Admin Console中，通过下列选项卡之一开始添加用户：

   * **管理员**：在Planning中将用户自动创建为Planning管理员用户。
   * **用户**：您必须在Workfront Planning中分配访问级别。

1. （视情况而定）从Adobe CX Enterprise主页登录到Workfront。

   Workfront Planning将打开。
1. 单击&#x200B;**主菜单** > **用户** > **新用户**。

   ![Planning独立版中的新用户框](assets/new-user-box-planning-sta.png)

1. 在&#x200B;**新用户**&#x200B;框中，更新以下信息：

   * **名字**：与您添加到Admin Console中的姓名相同。
   * **姓氏**：与您添加到Admin Console中的姓名相同。
   * **电子邮件地址（用户名）**：您添加到Admin Console的电子邮件相同。
   * **用户处于活动状态**：要指示用户处于活动状态，可以登录Workfront Planning并可以分配给记录，请打开该设置。
   * **访问级别**：非管理员用户的Select Planning Standard。 这是唯一的选择。

     >[!TIP]
     >
     >将已设置为Admin Console管理员的用户添加为用户，将自动为该用户添加Planning管理员访问级别。 无法编辑此内容。

   * **团队**：从下拉菜单中，选择要与用户关联的团队。 必须先创建团队，然后才能将团队分配给用户。

     有关信息，请参阅[管理团队](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md)。

1. 单击&#x200B;**立即上传**&#x200B;添加个人资料图片，然后单击&#x200B;**保存**。

1. 单击&#x200B;**保存**&#x200B;或&#x200B;**添加人员并开始另一个**&#x200B;以保存用户并添加另一个。

   用户已添加，将收到一封用于登录Workfront Planning的电子邮件。
1. （可选）要编辑现有用户，请执行下列操作之一：

   * 将鼠标悬停在列表中的用户名上，然后单击&#x200B;**更多**&#x200B;菜单![更多](assets/more-menu.png) > **编辑用户**
   * Select列表中的用户，然后单击页面底部蓝色工具栏上的&#x200B;**编辑用户**。
1. （可选）要删除用户，请执行下列操作之一：

   * 将鼠标悬停在列表中的用户名上，然后单击&#x200B;**更多**&#x200B;菜单![更多](assets/more-menu.png) > **删除用户**
   * Select列表中的团队，然后单击页面底部蓝色工具栏上的&#x200B;**删除用户**
1. 单击&#x200B;**删除**&#x200B;以进行确认。
1. （可选）要停用用户，请执行以下操作之一：

   * 将鼠标悬停在列表中的用户名上，然后单击&#x200B;**更多**&#x200B;菜单![更多](assets/more-menu.png) > **停用**
   * 在列表中Select团队，然后单击页面底部蓝色工具栏上的&#x200B;**取消激活**
1. 单击&#x200B;**停用**&#x200B;以确认。

   要保留您工作的历史记录，我们建议停用而不是删除用户。

