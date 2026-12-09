---
product-area: templates
navigation-topic: templates-navigation-topic
title: 复制和移动模板任务
description: 您可以将模板任务复制或移动到同一模板或其他模板。
author: Alina
feature: Work Management
exl-id: a2e09e63-5c88-460c-9996-3a39fbb82150
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/aOCabFAMwrIrdKvjbjYgGcVTV5tBPbCL-rIdjs3FB64
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '2554'
ht-degree: 3%
---
# 复制和移动模板任务

<!--Audited: 05/2026-->

您可以将模板任务从模板复制到另一个模板，也可以将其移动到同一模板中的其他模板或位置。

## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 包</td> 
   <td> <p>“任一”</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront许可证</td> 
   <td> <p>标准</p>
   <p>规划</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">访问级别配置</td> 
   <td> <p>编辑对模板的访问权限</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">对象权限</td> 
   <td> <p>管理模板的权限。</p> <p>您无法共享模板任务。</p> </td> 
  </tr> 
 </tbody> 
</table>

有关此表中信息的更多详细信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan*</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>Plan </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations*</td> 
   <td> <p>Edit access to templates</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to a template.</p> <p>You cannot share a template task.</p> </td> 
  </tr> 
 </tbody> 
</table>
-->

## 复制或移动模板任务的注意事项

复制模板任务时，请考虑以下事项：

* 以下信息不会传输到复制的任务：

  * 里程碑

* 在复制过程中，您可以选择将某些与模板任务关联的项复制到复制的任务。 但是，默认情况下，以下对象不会传输到复制的任务：

  * 用户评论

* 复制模板任务时，自定义表单将随模板任务一起复制。 仅当您选择复制自定义数据时，自定义字段中的信息才会传输到新模板任务中。

* 默认情况下，以下项目会传输到复制的模板任务：

  * 子任务

移动模板任务时，请考虑以下事项：

* 默认情况下，以下信息会传输到已移动的任务：

  * 自定义表单和自定义字段信息
  * 子任务
  * 用户评论

* 以下信息未传输到已移动的任务：

  * 里程碑。

* 可以在使用相同存储模型的模板之间复制或移动模板任务。 您还可以将模板任务从旧版Workfront存储模板复制或移动到Adobe云存储模板。 您无法将模板任务从Adobe云存储模板复制或移动到旧版Workfront存储模板。 您的Workfront实例可能没有这两种类型的文档存储。

  有关详细信息，请参阅[Adobe云存储的不同之处](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)中的[对象可移植性](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability)。

* 将模板任务从旧版Workfront存储模板复制到Adobe云存储模板时：

  * 子任务包含在副本中。
  * 不会复制文档、文件夹、验证和工作批准。
  * 不会复制注释上的文档附件。

* 将模板任务从旧版Workfront存储模板移动到Adobe云存储模板时：

  * 子任务随模板任务一起移动。
  * 文档、文件夹、验证和批准工作流仍保留在原始模板上。
  * 已删除工作审批和解析对象链接。
  * 注释上的文档附件将被删除。

* 将模板任务从旧版Workfront存储模板复制或移动到Adobe云存储模板时，如果模板任务及其子任务的名称不遵循Workfront云存储命名规则，则Adobe会自动重命名这些任务。 有关详细信息，请参阅[Adobe云存储的不同之处](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)中的[对象命名规则](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules)。

## 复制模板任务

您可以复制单个模板任务，也可以批量复制多个模板任务。

1. 转到包含要复制的模板任务或模板任务的模板。
1. 单击左侧面板中的&#x200B;**模板任务**。
1. 执行下列操作之一：
   * 单击模板任务的名称以将其打开。
   * Select列表中的一个或多个模板任务。
1. （视情况而定）单击模板任务列表顶部或模板任务名称右侧的&#x200B;**更多**&#x200B;菜单![更多图标](assets/more-icon.png)（如果您已打开任务），然后单击&#x200B;**复制到**&#x200B;或&#x200B;**复制**（具体取决于您从何处访问“复制”选项）。
此时将打开“复制模板任务”框。
   ![复制模板任务框](assets/copy-template-task-box-unshimmed.png)
1. （可选）重命名&#x200B;**模板任务名称**&#x200B;字段中的模板任务。

   >[!TIP]
   >
   >选择复制列表中的多个模板任务时，此字段将灰显且不可编辑。 您可以将鼠标悬停在“模板任务名称”字段上，此时将显示所有选定模板任务的列表。

1. 开始在&#x200B;**Select目标模板**&#x200B;字段中键入要复制到其中的&#x200B;**目标模板**&#x200B;的名称，然后当该模板显示在列表中时将其选定。

   >[!TIP]
   >
   >也可以开始键入参照编号或输入模板的ID。 这可帮助您区分具有相同名称的模板。

   默认情况下，将显示当前模板名称。 如果要复制同一模板中的模板任务，请保留此字段不变。

   >[!TIP]
   >
   >您可以将模板任务复制到具有相同存储模型的模板，也可以从旧版Workfront存储模板复制到Adobe云存储模板。 您无法将模板任务从Adobe云存储模板复制到旧版Workfront存储模板。 您的Workfront实例可能没有这两种类型的文档存储。
   >
   >有关详细信息，请参阅[Adobe云存储的不同之处](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)中的[对象可移植性](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability)。


1. （视情况而定）如果您无权访问选定的模板，请单击&#x200B;**请求访问权限**&#x200B;以请求对目标模板的访问权限。
1. （视情况而定）如果您有权将模板任务添加到目标模板上的某个模板任务，请继续将模板任务复制到选定的目标模板，而不请求访问权限。

1. 单击左侧面板中的&#x200B;**选项**，然后取消选择不想与模板任务一起复制的模板任务属性。 默认情况下，将选择所有选项。

   >[!TIP]
   >
   >取消选择&#x200B;**Select all**&#x200B;将取消选择所有选项。

   取消选择以下选项以不将它们转移到复制的模板任务。 下表描述了取消选择这些选项时会发生的情况：

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
    <tr> 
      <td role="rowheader">全部选择</td> 
      <td>取消选择此选项可在将模板任务复制到其新位置时，从模板任务中删除所有信息。 </td> 
     </tr>
     <tr> 
      <td role="rowheader">约束</td> 
      <td> <p>根据模板计划模式设置，模板任务限制设置为尽可能早或尽可能迟。</p> <p> 选中后，模板任务的当前限制将转移到复制的模板任务。 </p> 
      <p><b>注释</b>

   当将具有日期特定限制的模板任务复制到另一个模板，并且该模板任务的限制日期在新模板的日期之外时，模板任务限制会更改为尽可能早或尽可能晚或者调整模板的计划起始日期或计划完成日期。

   以下是特定于日期的约束示例：
   <ul>
      <li> 必须开始时间</li>
      <li> 必须完成时间</li>
      <li> 开始时间不早于</li>
      <li> 开始时间不晚于</li>
      </ul>
     </td> 
     </tr> 
     <tr> 
      <td role="rowheader">分配</td> 
      <td> <p>将从模板任务中删除所有工作分配。 </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">审批流程</td> 
      <td><p>所有审批流程都将从模板任务中删除。</p>
      <p>将模板任务从旧版Workfront存储模板复制到Adobe云存储模板时，此选项被取消选择并且不可用。</p></td> 
     </tr>

   <tr> 
      <td role="rowheader">所有前置任务</td> 
      <td> <p>这意味着依赖项不会延续到复制的模板任务。 </p> <p>选中后，将保留复制模板任务组中的前置任务，并删除其他前置任务。</p> </td> 
     </tr>
     <tr> 
      <td role="rowheader">自定义数据</td> 
      <td> <p>清除自定义字段的值，并将自定义表单传输到复制的模板任务。 </p> <p>选中后，自定义字段的表单和值都会转移到复制的模板任务。 </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">财务信息</td> 
      <td>删除所复制的模板任务的财务信息，Workfront将模板任务“成本类型”更新为“无成本”，将模板任务“收入类型”更新为“不可开单”。
      </td> 
     </tr> 
     <tr> 
      <td role="rowheader">文档</td> 
      <td> <p>附加到模板任务的文档不会转移到复制的模板任务。 这包括版本、验证和链接文档。</p> <p><b>注释</b></p>

   <p>这不包括文档审批。 复制模板任务时，绝不能复制文档审批。</p>
      <p>将模板任务从旧版Workfront存储模板复制到Adobe云存储模板时，此选项被取消选择并且不可用。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">提醒通知</td> 
      <td>模板任务提醒不会转移到复制的模板任务。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">费用</td> 
      <td>登录到模板任务的费用不会转移到复制的模板任务。 </td> 
     </tr>  
    </tbody> 
   </table>


1. （可选）单击左侧面板中的&#x200B;**Select Parent**，然后在目标模板中选择要成为所复制模板任务的父级的模板任务。

   >[!TIP]
   >
   >当选择在列表中复制多个模板任务时，所有选定的模板任务都会成为选定父级的子级，并添加到现有子级任务之后。

   通过执行以下操作之一，为父级Select：

   * 在模板任务列表中，选择模板计划中的父项之一。
   * 单击搜索图标![搜索图标](assets/search-icon.png)并按名称搜索父模板任务。

   模板任务应显示在列表中。

1. 找到父级按钮后，对其执行Select操作。

   如果不选择父模板任务，则模板任务将作为主模板任务而不是子任务进行复制，并放置在目标模板上模板任务列表的末尾。

1. 单击&#x200B;**复制模板任务**。

   复制的模板任务现在位于指定的模板上，是选定父模板任务的子任务，或者是模板上的最后一个模板任务。


## 移动模板任务

您可以将模板任务移动到同一模板中的另一个模板任务或移动到另一个模板。 您可以批量移动一个模板任务或多个模板任务。

1. 转到包含要移动的模板任务或模板任务的模板。
1. 单击左侧面板中的&#x200B;**模板任务**。
1. 执行下列操作之一：
   * 单击模板任务的名称以将其打开。
   * Select列表中的一个或多个模板任务。
1. （视情况而定）单击模板任务列表顶部或模板任务名称右侧的&#x200B;**更多**&#x200B;菜单![更多图标](assets/more-icon.png)（如果您已打开该任务），然后单击&#x200B;**移动到**&#x200B;或&#x200B;**移动**（取决于您从何处访问“移动”选项）。
将打开“移动模板任务”框。
   ![移动模板任务框](assets/move-template-task-box-unshimmed.png)

1. （可选）重命名&#x200B;**模板任务名称**&#x200B;字段中的模板任务。

   >[!TIP]
   >
   >当选择在列表中移动多个模板任务时，此字段将灰显且不可编辑。 您可以将鼠标悬停在模板任务名称字段上，此时将显示所有选定模板任务的列表。

1. 在&#x200B;**Select目标模板**&#x200B;字段中开始键入要将模板任务移动到其中的&#x200B;**目标模板**&#x200B;的名称，然后当该模板任务显示在列表中时将其选定。

   >[!TIP]
   >
   >* 也可以开始键入参照编号或输入模板的ID。 这可帮助您区分具有相同名称的模板。
   >
   >* 您可以将模板任务移动到具有相同存储模型的模板，或从旧版Workfront存储模板移动到Adobe云存储模板。 您无法将模板任务从Adobe云存储模板移动到旧版Workfront存储模板。 您的Workfront实例可能没有这两种类型的文档存储。
   >
   >有关详细信息，请参阅[Adobe云存储的不同之处](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)中的[对象可移植性](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability)。

1. （视情况而定）如果您无权访问目标模板，请单击&#x200B;**请求访问权限**&#x200B;以请求对模板的访问权限。
1. （视情况而定）如果您有权将模板任务添加到目标模板上的某个模板任务，请继续将模板任务移动到选定的目标模板，而不请求访问权限。

1. 单击左侧面板中的&#x200B;**选项**，然后取消选择不想与模板任务一起复制的模板任务属性。 默认情况下，将选择所有选项。

   >[!TIP]
   >
   >* 选项部分仅在选择目标模板后可用。
   >* 取消选择&#x200B;**Select all**&#x200B;将取消选择所有选项。

   取消选择下列选项以不将信息传送到已移动的模板任务。 下表描述了取消选择这些选项时会发生的情况：

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
    <tr> 
      <td role="rowheader">全部选择</td> 
      <td>取消选择此选项可在将模板任务移动到其新位置时，从模板任务中删除所有信息。 </td> 
     </tr>
     <tr> 
      <td role="rowheader">约束</td> 
      <td> <p>根据模板计划模式设置，模板任务限制设置为尽可能早或尽可能迟。</p> <p> 选中后，模板任务的当前限制将转移到已移动的模板任务。 </p>

   <p><b>注释</b>

   当将具有日期特定约束的模板任务移动到另一个模板，并且模板任务的约束日期在新模板的日期之外时，模板任务约束会更改为尽可能早或尽可能晚或者调整模板的计划起始日期或计划完成日期。

   以下是特定于日期的约束示例：
   <ul>
      <li> 开始于</li>
      <li> 必须完成时间</li>
      <li> 开始时间不早于</li>
      <li> 开始时间不晚于</li>
      </ul>

   </td> 
     </tr> 
     <tr> 
      <td role="rowheader">分配</td> 
      <td> <p>将从模板任务中删除所有工作分配。 </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">审批流程</td> 
      <td><p>所有审批流程都将从模板任务中删除。</p>
      <p>将模板任务从旧版Workfront存储模板移动到Adobe云存储模板时，此选项被取消选择并且不可用。</p></td> 
     </tr>

   <tr> 
      <td role="rowheader">所有前置任务</td> 
      <td> <p>这意味着依赖关系不会随着移动的模板任务而延续。 </p> <p>选中后，将保留移动模板任务组中的前置任务，而删除其他前置任务。</p> </td> 
     </tr>
     <tr> 
      <td role="rowheader">自定义数据</td> 
      <td> <p>清除自定义字段的值，并且随移动的模板任务传输自定义表单。 </p> <p>选中后，自定义字段的表单和值都会随移动的模板任务一起转移。 </p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">财务信息</td> 
      <td>已删除已移动模板任务的财务信息，Workfront将模板任务“成本类型”更新为“无成本”，将模板任务“收入类型”更新为“不可记帐”。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">文档</td> 
      <td> <p>附加到模板任务的文档不会随移动的模板任务一起转移。 这包括版本、验证和链接文档。</p>

   <p><b>注释</b></p>

   <ul><li>
      <p>这不包括文档审批。 移动模板任务时，绝不能移动文档审批。</p> </li>
      <li>如果您选择不随模板任务移动文档，则文档将被删除并放入回收站30天。 管理员可以恢复它们，它们将在移动的模板任务中恢复。

   如果模板任务在移动后被删除，则恢复文档将放置在恢复它们的管理员用户页面的“文档”区域中。 </li> </ul>

   <p>将模板任务从旧版Workfront存储模板移动到Adobe云存储模板时，此选项被取消选择并且不可用。 文档将保留在原始模板上。</p>

   </td> 
     </tr> 
     <tr> 
      <td role="rowheader">提醒通知</td> 
      <td>模板任务提醒未传输到已移动的模板任务。 </td> 
     </tr> 
     <tr> 
      <td role="rowheader">费用</td> 
      <td>模板任务记录的费用未与移动的模板任务一起转移。 </td> 
     </tr>  
    </tbody> 
   </table>

1. （可选）单击左侧面板中的&#x200B;**Select Parent**，然后在目标模板中选择要成为所移动模板任务的父级任务的模板任务。

   >[!TIP]
   >
   >当选择在列表中移动多个模板任务时，所有选定的模板任务都会成为选定父级的子级，并添加到现有子级任务之后。

   通过执行以下操作之一，为父级Select：

   * 在模板任务列表中，选择模板计划中的父项之一。
   * 单击搜索图标![搜索图标](assets/search-icon.png)并按名称搜索父模板任务。

   模板任务应显示在列表中。

1. 找到父级按钮后，对其执行Select操作。

   如果不选择父模板任务，则模板任务将作为主模板任务而不是子任务移动，并放置在目标模板上模板任务列表的末尾。

1. 单击&#x200B;**移动模板任务**。

   移动的模板任务现在位于指定的模板上，并且是选定父模板任务的子任务，或者是模板上的最后一个模板任务。
