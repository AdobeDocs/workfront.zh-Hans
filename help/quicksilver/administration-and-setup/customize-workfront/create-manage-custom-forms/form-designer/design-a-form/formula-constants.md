---
title: 创建和使用公式常量
user-type: administrator
product-area: system-administration
navigation-topic: create-and-manage-custom-forms
description: 公式常量是全局定义的、可重用的表达式，可在计算字段中引用。
author: Becky
feature: System Setup and Administration, Custom Forms
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: a4641e0761e653ccc6925b4511336386dfadad64
workflow-type: tm+mt
source-wordcount: '716'
ht-degree: 3%
---
# 创建和使用公式常量

{{preview-fast-release-general}}

<!-- BECKY CHECK ME: Confirm the preview/fast-release tag and release timing. -->

公式常量是全局定义的、可重用的表达式，可以在Adobe Workfront的计算字段中引用。

与计算字段类似，公式常量有三个组成部分：

* **名称：**&#x200B;创建常量后无法更改的唯一标识符。
* **表达式：**&#x200B;有效的公式表达式。
* **描述：**（可选）公式常量的用途。

与计算字段不同（计算字段的表达式在特定自定义表单中定义），公式常量是全局定义的。 您可以跨多个自定义表单重用相同的表达式，而无需复制计算逻辑。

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
  <tr> 
   <td>访问级别配置</td> 
   <td> <p>对自定义表单的管理访问权限</p> </td> 
  </tr>  
 </tbody> 
</table>

<!-- BECKY CHECK ME: Access requirements copied from the calculated fields article. Confirm they apply to formula constants. -->

有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 创建公式常量

{{step-1-to-setup}}

1. 在左侧面板中，单击&#x200B;**自定义Forms**，然后单击&#x200B;**公式常量**。

   “公式常量”页显示现有公式常量的列表。

1. 单击&#x200B;**新建公式常量**。
1. 输入公式常量的唯一名称。

   保存公式常量后不能更改名称。
1. 输入有效的表达式。
1. （可选）输入说明。
1. 单击&#x200B;**保存**。

<!-- BECKY CHECK ME: Confirm the navigation path (Setup > Custom Forms > Formula constants) and the button labels. -->

>[!INFO]
>
>**示例：**&#x200B;以下公式常量计算项目的计划开始日期与自定义发布日期之间的天数。
>
><table style="table-layout:auto">
>&gt; <col>
>&gt; <col>
>&gt; <tbody>
>&gt;  <tr><td role="rowheader">名称</td><td>DaysUntilRelease</td></tr>
>&gt;  <tr><td role="rowheader">表达式</td><td><code>DATEDIFF({DE:releaseDate}, {plannedStartDate})</code></td></tr>
>&gt;  <tr><td role="rowheader">描述</td><td>计算计划开始日期与发布日期之间的天数。</td></tr>
>&gt; </tbody>
>&gt;</table>
>
>此表达式将本机字段(`plannedStartDate`)和自定义字段(`releaseDate`)组合在一起。

<!-- BECKY CHECK ME: Confirm the DATEDIFF argument order and that the result is the number of days. -->

## 在计算字段中使用公式常量

1. 打开自定义表单。
1. Select计算字段。
1. 单击&#x200B;**最大化**&#x200B;以打开计算编辑器。
1. 在编辑器的右侧找到&#x200B;**公式常量**&#x200B;部分。
1. 单击公式常量以将其插入到表达式中，或直接在表达式编辑器中输入其引用。

公式常量引用使用`{CONST:constantName}`语法，与使用`{DE:fieldName}`语法的自定义字段引用类似。

<!-- BECKY CHECK ME: Confirm the "Formula constants" section name and its location in the calculation editor. -->

>[!INFO]
>
>**示例：**&#x200B;要引用DaysUntilRelease公式常量，请输入`{CONST:DaysUntilRelease}`。
>
>还可以将公式常量与其他函数、字段和运算符组合。 例如，以下表达式检查发布前的天数是否超过30：
>
>`IF({CONST:DaysUntilRelease} > 30, "Extended", "Standard")`

有关计算字段的详细信息，请参阅[将计算字段添加到表单](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/add-a-calculated-field.md)。

## 在公式常量中使用本机字段和自定义字段

计算字段与其自定义表单的对象类型相关联，因此其表达式只能引用这些对象类型支持的字段。 例如，您可以在用户自定义表单的计算字段中使用本机字段`{firstName}`，但不能在项目自定义表单中使用。

公式常量未与特定对象类型关联。 定义一个字段时，可以引用系统中的任何本地或自定义字段。

在表达式中使用公式常量时，对象类型限制仍然适用。 例如，名为FullName的公式常量具有以下表达式：

`CONCAT({firstName}, " ", {lastName})`

您可以在用户自定义表单的计算字段中使用此常量。 您无法在Project自定义表单上使用它，因为Project对象类型不支持引用的字段。

全局定义公式常量不会覆盖对象类型限制。

## 嵌套公式常量

公式常量可以引用其他公式常量。 这使您可以将复杂的计算分解为更小的、可重用的表达式。

>[!INFO]
>
>**示例：** ReleaseDurationInWeeks公式常量引用DaysUntilRelease公式常量以周为单位计算持续时间。
>
>名称： `ReleaseDurationInWeeks`
>
>表达式： `{CONST:DaysUntilRelease} / 7`

## 编辑公式常量

创建公式常量后，不能更改其名称。 您可以更新其表达式。

编辑公式常量时，“编辑”对话框会列出在其计算字段表达式中引用该常量的自定义表单。

在保存更改时，**应用于现有计算**&#x200B;复选框控制是否使用更新的表达式重新计算现有计算字段值：

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">已选定</td> 
   <td>保存后，将重新计算附加了受影响自定义表单的所有现有对象的计算。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">未选择</td> 
   <td>保存时，现有的计算字段值不会更改。 后续计算使用更新的表达式。</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether formula constants can be deleted, and whether recalculation on many objects is delayed. -->

## 公式常量限制

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">名称唯一性</td> 
   <td>每个公式常量必须具有唯一的名称。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">名称修改</td> 
   <td>创建常量后不能更改名称。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">每个计算表达式的常量</td> 
   <td>最多100个。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">嵌套常量深度</td> 
   <td>最多10个级别。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">对象类型兼容性</td> 
   <td>使用常量的对象类型必须支持所有引用的字段。</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether the 100-constant maximum counts nested constants. -->
