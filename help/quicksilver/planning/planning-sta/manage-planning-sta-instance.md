---
title: 将Adobe Workfront Planning实例作为独立产品进行管理
description: 本文介绍了当您的组织购买了Adobe Workfront Planning作为独立产品时，如何管理其首选项和客户信息。
author: Alina
feature: Workfront Planning
recommendations: noDisplay, noCatalog
role: User, Admin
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
source-wordcount: '731'
ht-degree: 1%
---

# 将Adobe Workfront Planning实例作为独立产品进行管理

<!--

Add to this article the  "Administrator experience" section in this document, after Lilit proof it: https://adobe-my.sharepoint.com/:w:/r/personal/alinaw_adobe_com/_layouts/15/Doc.aspx?sourcedoc=%7B0EC828A2-7D86-42B5-B262-C79017BCF02A%7D&file=Without%20pricing_WFP_Standalone_Documentation.docx&action=default&mobileredirect=true

-->

>[!IMPORTANT]
>
>本文中的信息是指Adobe Workfront Planning（作为独立产品购买时）。 当您的公司购买了仅限Adobe Workfront Planning的软件包，但没有购买Workfront Workflow软件包时，请参阅本文。
>
>有关与Workfront包一起购买时的Adobe Workfront Planning的信息，请参阅[Adobe Workfront Planning入门](/help/quicksilver/planning/general/planning-overview.md)。

<span class="preview">此页面上高亮显示的信息引用了尚未公开的功能。 它仅在“预览”环境中对所有客户可用。 在发布到“预览”版之后，启用了“快速发布”的客户的生产环境中每月还会提供相同的功能。</span>

<span class="preview">有关快速发布的信息，请参阅[为您的组织启用或禁用快速发布](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)。</span>

作为Workfront规划管理员，您可以管理Adobe Workfront规划实例。

除了以其他用户身份登录之外，您还可以为Workfront Planning配置以下设置：

* [自定义季度或<span class="preview">日期和事件</span>](#configure-dates-and-events)

<!--
<div class="preview">

* Access Levels

</div>
-->

* [客户信息](#configure-customer-info)
* [首选项](#configure-your-systems-preferences)
* 团队

  有关信息，请参阅[在Adobe Workfront Planning中将团队作为独立产品进行管理](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md)。
* 用户

  有关信息，请参阅[在Adobe Workfront Planning中作为独立产品管理用户](/help/quicksilver/planning/planning-sta/manage-users-in-planning-sta.md)。

将Workfront Planning配置为独立产品与在Adobe Workfront中配置某些设置类似。 但是，Workfront Planning中的可用信息存在限制。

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

## 以其他用户身份登录。

作为Planning管理员，您可以以其他用户身份登录以解决他们的问题。 在Workfront Planning中以其他用户身份登录与在Workfront中以其他用户身份登录类似。

以其他用户身份登录：

1. 在Workfront Planning中以系统管理员身份登录。
1. 单击&#x200B;**主菜单**&#x200B;图标![主菜单](assets/main-menu-shell.png)。
1. 单击&#x200B;**以**&#x200B;身份登录。

有关详细信息，请参阅[以其他用户身份登录](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/log-in-as-another-user.md)。


## 配置日期和事件

您可以为系统配置自定义季度、自定义周数、<span class="preview">假日和自定义事件。 然后，它们便在记录的时间线视图中可用。</span>

要配置自定义季度、周、节假日和事件，请执行以下操作：

1. 在Workfront Planning中以系统管理员身份登录。
1. 单击&#x200B;**主菜单**&#x200B;图标![主菜单](assets/main-menu-shell.png)。
1. 单击&#x200B;**日期和事件**，然后选择以下选项之一：

   * **自定义季度**：如果贵组织的季度基于日历日期以外的特定条件（如工作日或购物日），则您可能希望创建自定义季度。

     您最多可以为您的Workfront Planning实例配置100个季度。 您可以在时间线视图中使用这些自定义季度。

     在Workfront Planning中配置自定义季度与在Workfront中配置自定义季度类似。

   <div class="preview">

   * **区域假日**：您可以将假日添加到组织的日历中。
   * **自定义事件**：您可以添加组织内唯一的、可能影响团队可用性的事件。

     有关详细信息，请参阅[为Adobe Workfront计划配置自定义季度](/help/quicksilver/planning/architecture/configure-dates-and-events-for-planning.md)。

   </div>

<!--
<div class="preview">

## Access Levels

<span class="preview">As a Planning administrator, you can control what users can see and do in the product. From the Access levels area in Setup, you can create, configure, and assign access levels to users. Planning as a standalone product includes a default Planning Standard license type. Access levels are available to all existing and new Planning customers.</span>

To configure access levels: 

1. Log in as a System administrator in Workfront Planning. 
1. Click the **Main Menu** icon ![Main Menu](assets/main-menu-shell.png).
1. Click **Access Levels**. 

1. Select the access level you want to copy and customize, then click **Copy**.

   Or

   If you are editing an existing access level, select the access level by clicking the box at the left of that access level, then click **Edit**.

1. In the box that displays, update the following to configure the custom access level:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Name</td> 
      <td> <p>Type a name for your access level. </p> <p>If you just copied an access level to create a new one, the default name is Access Level Name (Copy), where Access Level Name is the access level you copied.</p> <p><strong>Tip</strong>: We recommend that you include the original name of the access level in the name of the copy. For example, at ACME company, a copy of the Standard access level might be named ACME Standard.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Description </td> 
      <td>Type a description for the access level. It's helpful to list here what an user with this access level will be able to access.</td> 
     </tr> 
   
    </tbody> 
   </table>

1. Select any of the following: 


   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     
     <tr> 
      <td role="rowheader">View only updates in which they have been included in the conversation</td> 
      <td> Enables users to see only comments where their name or the name of their team has been included. <p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Never allow users to delete comments </td> 
      <td> Prevents users from deleting the comments they make on items.  <p><b>NOTE</b>:</p> <p>No one can delete the comments of other users.</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">Disable Ideation space</td> 
      <td>
      <p>Select this setting to allow users to access Ideation space.</p> 
      <p>This is selected by default.</p>
      <p>For more information, see <a href="/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md" class="MCXref xref">Get started with Ideation space for Adobe Workfront Planning </a>.</p>
      <p>This is selected by default.</p>
      </td> 
     </tr>
     <tr>
      <td role="rowheader">Disable the CX Coworker panel in Workfront</td> 
      <td>
      <p>Select this setting to allow users to access the Coworker panel.</p> 
      <p>For more information, see <a href="/help/quicksilver/ai-in-workfront/coworker-in-workfront/use-coworker-in-workfront.md" class="MCXref xref">Use CX Enterprise Coworker in Workfront</a>.</p>
      <p><b>NOTE:</b></p>
      <p>Not all customers have access to Coworker.</p>
      </td> 
     </tr>
      
     
    
    </tbody> 
   </table>

  
1. Click **Save**.

   After the access level is created, you can assign it to a user (unless it is a System Administrator access level). 
   
   For more information, see [Edit a user's profile](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md). 
   
   For information about how an Adobe administrator assigns a System Administrator access level to a users, see the section [Create system administrators in Workfront with the Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md#create-system-administrators-in-workfront-with-the-adobe-admin-console). in the article Manage users in the Adobe Admin Console.

</div>

-->

## 配置客户信息

在配置Adobe Workfront Planning产品时，您可以在设置的“客户信息”部分中管理有关您的组织的详细信息。

在Workfront Planning中配置“客户信息”部分与在Workfront中配置类似。

1. 在Workfront Planning中以系统管理员身份登录。
1. 单击&#x200B;**主菜单**&#x200B;图标![主菜单](assets/main-menu-shell.png)。
1. 单击&#x200B;**系统**，然后单击&#x200B;**客户信息**。

   有关详细信息，请参阅[配置系统的基本信息](/help/quicksilver/administration-and-setup/get-started-wf-administration/configure-basic-info.md)。


## 配置系统的首选项

作为Planning管理员，您可以为Workfront Planning系统配置首选项。

您在“设置”的“系统首选项”区域所做的更改将影响您系统中的所有用户，以及他们在Workfront Planning中的体验。

我们建议您在Workfront Planning期间将系统首选项配置为独立的产品实施，并且在此之后仅偶尔会重新访问它们。

配置Workfront Planning系统首选项与在Workfront中配置它们类似。

1. 在Workfront Planning中以系统管理员身份登录。
1. 单击&#x200B;**主菜单**&#x200B;图标![主菜单](assets/main-menu-shell.png)。
1. 单击&#x200B;**系统**，然后单击&#x200B;**首选项**。

   有关详细信息，请参阅[配置系统首选项](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md)。

