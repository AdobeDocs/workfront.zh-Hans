---
user-type: administrator
product-area: system-administration;setup
navigation-topic: exchange-rates
title: 设置汇率
description: 汇率影响Workfront的所有金融元素。 基础货币是整个系统中所有项目的默认货币。
feature: System Setup and Administration
role: Admin
author: Lisa
exl-id: 149c08de-fd3a-465a-afd1-0b53012d30d8
TQID: 'https://experienceleague.adobe.com/7D54XR0cFqGEbzYzRh9dWHVEKj0xZLR-GYLIe5-0NMo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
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
source-git-commit: 6160084b5c3bafd50c86fe70b40bc02b184b0553
workflow-type: tm+mt
source-wordcount: '1085'
ht-degree: 3%
---
# 设置汇率

{{preview-fast-release-general}}

<!--
<p data-mc-conditions="QuicksilverOrClassic.Draft mode">*** DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS. **</p>
-->


作为Adobe Workfront管理员，您可以在Workfront中设置货币汇率。 这包括以下内容：

* 设置Workfront系统的默认货币
* 在Workfront中更新汇率以匹配当前汇率
* 为多种货币配置汇率（这样做可让用户为各个项目选择默认货币）

汇率影响Workfront的所有金融元素。 基本货币是整个系统内所有项目和报表的默认货币，除非为给定项目或工作角色覆盖基本货币。 当前的基本货币或默认货币在列表中以图标![默认货币图标](assets/default-icon.png)表示。 在报表或列表中查看财务信息时，您也可以选择以系统中可用的货币显示财务信息，这些货币与项目的基本货币或项目的基本货币不同。 有关详细信息，请参阅[创建具有唯一汇率的财务数据报表](../../../reports-and-dashboards/reports/creating-and-managing-reports/create-financial-data-reports-unique-exchange-rates.md)。

有关在Workfront中为项目和工作角色覆盖基本货币的更多信息，请参阅以下文章：

* [更改项目货币](../../../manage-work/projects/project-finances/change-project-currency.md)
* [创建和管理工作角色](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)

设置汇率的方式会影响用户是否可以修改给定项目的汇率。

>[!IMPORTANT]
>
>Workfront中的汇率不是动态的；在汇率发生更改时，必须更新您设置的值。

## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Adobe Workfront 包</td> 
   <td><p>设置汇率：任何Workfront或Workflow包</p>
       <p>要将有效日期应用于汇率：工作流Ultimate包</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront许可证</td> 
   <td><p>标准</p>
       <p>规划</p></td>
  </tr> 
  <tr> 
   <td>访问级别配置</td> 
   <td>系统管理员</td> 
  </tr> 
 </tbody> 
</table>

有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 设置汇率

{{step-1-to-setup}}

1. 单击&#x200B;**项目首选项** > **汇率**。
1. 单击&#x200B;**添加货币**。
1. 在&#x200B;**添加货币**&#x200B;框中，开始键入货币的名称，然后当它出现在下拉列表中时单击它。
1. 在&#x200B;**汇率**&#x200B;字段中，输入所选货币与系统中设置为基础货币的货币之间的汇率。
1. 单击&#x200B;**添加**&#x200B;以添加新货币及其汇率。
1. （可选）要更改基本（默认）货币，请执行下列操作之一：

   * Select货币名称旁边的复选框，然后在屏幕底部的操作栏中选择&#x200B;**设为默认值**。
   * 将鼠标悬停在货币名称上，然后单击显示的&#x200B;**更多**&#x200B;菜单。 然后，选择&#x200B;**设为默认值**。

     新的默认货币已更新，其图标为![默认货币图标](assets/default-icon.png)。

     >[!NOTE]
     >
     >无论列表如何排序，默认货币始终显示在列表中的第一个位置。

1. <span class="preview">（可选）若要停用汇率中使用的货币，请选中货币名称旁边的复选框，在屏幕底部的操作栏中选择&#x200B;**停用**，然后在确认框中单击&#x200B;**停用**。 您无法停用默认货币。</span>

   <span class="preview">取消激活货币而不是删除货币允许您稍后再次激活。 已停用的货币不会显示在列表中，并且无法将已停用的货币设置为项目上的默认货币。 如果在停用前使用货币和汇率设置了项目，则货币将保留在项目中。</span>

   <span class="preview">已停用的货币将&#x200B;**活动**&#x200B;框显示为未选中。 要重新激活货币，请选中货币名称旁边的复选框，在屏幕底部的操作栏中选择&#x200B;**激活**，然后在确认框中单击&#x200B;**激活**。</span>

1. （可选）要删除货币，请选中货币名称旁边的复选框，在屏幕底部的操作栏中选择&#x200B;**删除**，然后在确认框中单击&#x200B;**删除**。 不能删除默认货币。

## 设置货币汇率的有效日期

配置货币汇率的有效日期，以便汇率值在特定日期结束，而另一个汇率开始。 然后，在财务计算中使用正确日期的汇率。

>[!NOTE]
>
>配置生效日期汇率定义特定日期适用的系统汇率。 这并不意味着所有项目财务计算每天都使用不同的汇率。
>
>为项目启用&#x200B;**使用系统**&#x200B;中的生效日期汇率设置时，计划成本和收入使用在项目的&#x200B;**汇率日期**&#x200B;生效的系统汇率。 它们不会自动使用每日计划工作的有效率。
>
>有关将项目设置为使用系统级别日期有效汇率的信息，请参阅[编辑项目](/help/quicksilver/manage-work/projects/manage-projects/edit-projects.md#finance)。

{{step-1-to-setup}}

1. 单击&#x200B;**项目首选项** > **汇率**。
1. Select是列表中的货币，然后单击操作栏上的&#x200B;**管理日期**。
1. 在&#x200B;**（货币名称）日期有效汇率**&#x200B;对话框中，为当前汇率选择&#x200B;**结束日期**。

   或

   为新汇率选择&#x200B;**开始日期**。

   第一个汇率没有开始日期，最后一个汇率没有结束日期。 某些日期会自动添加。 例如，如果第一个汇率没有结束日期，并且您添加的汇率的开始日期为2025年12月1日，则结束日期为2025年11月30日，这样第一个汇率中就不会存在任何差额。

   ![有效汇率对话框](assets/euro-date-effective-rates.png)

1. 键入新的&#x200B;**汇率**&#x200B;值。
1. （可选）单击&#x200B;**添加日期有效汇率**&#x200B;以添加更多包含此货币有效日期的汇率。
1. 单击&#x200B;**保存**。

## 允许用户修改项目的默认货币

在满足以下条件时，用户可以修改项目的默认货币：

* 用户拥有对汇率具有管理访问权限的标准或计划许可证。

  有关详细信息，请参阅[授予用户对特定区域的管理访问权限](../../../administration-and-setup/add-users/configure-and-grant-access/grant-users-admin-access-certain-areas.md)。

* Workfront系统上启用了多种货币。

有关用户如何更改给定项目的默认货币的信息，请参阅[更改项目货币](../../../manage-work/projects/project-finances/change-project-currency.md)。

## 允许用户修改工作角色的默认货币

在满足以下条件时，用户可以修改工作角色的货币：

* 用户拥有对工作角色具有管理访问权限的标准或计划许可证。

  有关详细信息，请参阅[授予用户对特定区域的管理访问权限](../../../administration-and-setup/add-users/configure-and-grant-access/grant-users-admin-access-certain-areas.md)。

* Workfront系统中启用了多种货币。

有关用户如何更改给定工作角色的默认货币的信息，请参阅[创建和管理工作角色](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)。



