---
user-type: administrator
product-area: system-administration
navigation-topic: configure-system-defaults
title: 编辑和创建风险类型
description: 您可以在计划阶段为项目添加风险，以在批准任何工作之前确定潜在障碍。 风险是可能会阻止项目按时完成或在预算内完成的事件。
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: f929806f-9087-4b64-be4b-70bbceaaeab0
TQID: 'https://experienceleague.adobe.com/KwUrEyHt6dqTcmP3JrTObsfvkcjP9q7O6-msiBuZVP4'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '558'
ht-degree: 5%
---
# 编辑和创建风险类型

<!--Audited: 03/2025-->

<!--DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.-->

<!--remove preview and production references-->

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

Adobe Workfront具有许多默认风险类型，您可以在计划阶段与项目关联，以在批准任何工作之前确定潜在障碍。

风险是可能会阻止项目按时完成或在预算内完成的事件。

除了默认风险类型之外，您还可以添加新的风险类型以反映组织中的需求。

您可以将风险类型与项目风险关联，以识别项目可能遇到的风险类型。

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
   <td>[!DNL Adobe Workfront] 许可证</td> 
   <td><p>[!UICONTROL 标准版]</p>
       <p>[!UICONTROL 计划]</p></td>
  </tr> 
  <tr> 
   <td>访问级别配置</td> 
   <td>[!UICONTROL 系统管理员]</td> 
  </tr> 
 </tbody> 
</table>

有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 风险类型

风险类型是用于风险分类的标签，用于对它们进行分类以用于报告目的。

作为[!DNL Workfront]管理员，您可以在&#x200B;[!UICONTROL **设置**]&#x200B;区域中创建[!UICONTROL 风险类型]。

设置风险类型后，它们对于您的系统通用。

所有项目所有者均可为他们的项目使用相同的风险类型。

## 编辑和创建风险类型

默认情况下，[!DNL Workfront]中已存在某些风险类型。


您可以执行以下操作来增加Workfront实例中的风险类型数量：

* [编辑现有风险类型](#edit-existing-risk-types)
* [创建风险类型](#create-risk-types)

### 编辑现有风险类型 {#edit-existing-risk-types}

{{step-1-to-setup}}

1. 单击&#x200B;**[!UICONTROL 风险类型]**。
1. Select要编辑的风险类型。
1. 单击列表底部蓝色栏上的&#x200B;**[!UICONTROL 编辑]**&#x200B;图标。

   将打开&#x200B;[!UICONTROL **编辑风险类型**]&#x200B;框。

   ![编辑风险类型框](assets/edit-risk-type-box.png)

   >[!TIP]
   >
   >在风险类型列表中双击风险类型的名称或描述时，可以内联编辑风险类型信息。

1. （可选）更改风险类型的名称和描述。

   **[!UICONTROL Name]**&#x200B;和&#x200B;**[!UICONTROL Description]**&#x200B;字段的字符限制为50个字符。

1. 单击&#x200B;**[!UICONTROL 保存更改]。**

1. （可选）要删除风险类型，请在列表中选择该风险类型，单击&#x200B;[!UICONTROL **删除**]&#x200B;图标，然后单击&#x200B;[!UICONTROL **是，删除它**]。 风险类型已删除，无法恢复。

1. （可选）要导出风险类型列表，请单击&#x200B;[!UICONTROL **导出**]。 您可以导出到以下文件类型：

* Excel (xlsx)
* CSV

  <!--
      * PDF
      * Excel
      * Tab Delimited
    -->


  <!--
    PM confirmed that these lists should be the same: https://workfront.slack.com/archives/C05DPT67BD3/p1788465805975249?thread_ts=1788436678.273019&cid=C05DPT67BD3 
      <div class="preview">
      * In the Preview environment: 
        * CSV
        * XLSX 
      </div>
    -->

<!--
  >[!TIP]
  >
  >In the Production environment, you can first select a limited number of risk types, and then export them for a smaller list.
  ><span class="preview">This capability has been removed from the Preview environment.</span> 
-->

<!--
not sure if this should be logged as a bug because it's not working with the new Gtable list in Preview??
-->

### 创建风险类型 {#create-risk-types}

除了默认风险类型外，您还可以创建其他风险类型。

{{step-1-to-setup}}

1. 单击&#x200B;**[!UICONTROL 风险类型]**。

1. 单击&#x200B;**[!UICONTROL 新建风险类型]**&#x200B;以打开&#x200B;[!UICONTROL **新建风险类型**]&#x200B;框

   或

   单击风险类型列表底部的&#x200B;[!UICONTROL **新行**]&#x200B;以添加内联风险类型。

   ![新风险类型框](assets/new-risk-type-box.png)

1. （视情况而定）如果您打开&#x200B;**新风险类型**&#x200B;框，请为风险类型添加&#x200B;**[!UICONTROL 名称]**（必需）和&#x200B;**[!UICONTROL 描述]**（可选）。

   **[!UICONTROL Name]**&#x200B;和&#x200B;**[!UICONTROL Description]**&#x200B;字段的字符限制为50个字符。

1. 单击&#x200B;**[!UICONTROL 创建风险类型]**，

   或者，如果您使用内联编辑来添加风险类型，请在完成时单击&#x200B;**[!UICONTROL Enter]**。

   >[!TIP]
   >
   >要编辑自定义风险类型，请参阅本文中的[[!UICONTROL 编辑现有]风险类型](#edit-existing-risk-types)部分。

## 将风险与项目中的风险类型相附加

您可以使用风险类型来标记添加到项目的风险。

有关如何向项目添加风险的更多信息，请参阅[创建和编辑项目中的风险](../../../manage-work/projects/define-a-business-case/create-edit-risks-on-projects.md)。
