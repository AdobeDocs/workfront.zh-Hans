---
title: 2027年第一季度管理员增强功能
description: 2027年第一季度管理员增强功能
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 19024c853245ac50d6935ecb999ba611ee5db091
workflow-type: tm+mt
source-wordcount: '1179'
ht-degree: 0%
---

# 2027年第一季度管理员增强功能

本页介绍了管理员在2027年第一季度发布中对“预览”环境所做的增强。 如上所述，这些增强功能将在“生产”环境中提供。

有关2027年第一季度发布周期中此时可用的所有更改列表，请参阅[&#x200B; 2027年第一季度发布概述](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md)。

## 用于在批量编辑中应用高级显示逻辑的新系统首选项

>[!NOTE]
>
>预览： 2026年12月3日
>生产快速发布： 2026年12月17日
>适用于所有人的生产： 2027年1月21日
>[!BADGE 工作流程Prime或更高版本]{type=Informative}

现在，您可以使用系统首选项中的新设置来配置批量编辑对象时高级显示逻辑是否正常工作。

选择&#x200B;**在批量编辑中启用高级显示逻辑**&#x200B;时，将在批量编辑对象期间计算并应用高级显示逻辑。 字段的可见性和行为可根据配置的规则和条件动态控制。

未选择该选项时，逻辑不会应用于批量选定对象上的字段。

目前，选项仅适用于高级显示逻辑，不适用于任何其他逻辑类型。

有关详细信息，请参阅[配置系统首选项](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md)和[将逻辑规则添加到自定义表单和字段](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md)。

## 将基本显示逻辑转换为高级显示逻辑

>[!NOTE]
>
>预览： 2026年12月3日
>生产快速发布： 2026年12月17日
>适用于所有人的生产： 2027年1月21日
>[!BADGE 工作流程Prime或更高版本]{type=Informative}

如果将基本显示逻辑应用于自定义表单上的字段，并且启用了高级逻辑选项，则现有的基本逻辑会自动转换为高级显示逻辑公式。 您无需重新创建逻辑。

有关详细信息，请参阅[将逻辑规则添加到自定义表单和字段](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md)。

## 在布局模板中将自定义应用程序添加为固定页面

>[!NOTE]
>
>预览： 2026年12月3日
>生产快速发布： 2026年12月17日
>适用于所有人的生产： 2027年1月21日

系统用户当前能够转到Workfront中的自定义应用程序，并将其设置为个人固定页面。 通过此增强功能，管理员可以将自定义应用程序作为固定页面添加到布局模板中。

自定义应用程序必须单独创建，才能在布局模板中用作固定页面选项。

有关详细信息，请参阅[使用布局模板自定义固定页面](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-pinned-pages.md)和[使用Adobe App Builder为Workfront创建自定义应用程序](/help/quicksilver/app-builder/app-builder.md)。

<!--

## Control MCP tools access by access level

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now control what each user can do through the Workfront MCP server by setting an MCP tools access level on each access level. Choose from No access, Read, Create, or Update/Delete. Users see, and can call, only the MCP tools their access level allows.

You can set the access for a single access level or for multiple access levels at once.

The Read-only MCP tools and Write MCP tools options in System Preferences have been replaced by MCP tools access levels.

For more information, see [Grant access to MCP tools](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-mcp-tools.md).

## Share companies

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now share companies in Adobe Workfront, the same way you share other objects such as projects and tasks. Users with permission to share companies can grant other users, teams, roles, groups, companies, or business profiles View or Manage permissions on a company. You can also set whether only invited people can access a company or everyone in the system can view it, and copy a link to a company to send to someone.

Administrators can control who can share companies by enabling the Share option for companies in an access level.

For more information, see [Share a company](/help/quicksilver/workfront-basics/grant-and-request-access-to-objects/share-a-company.md) and [Grant access to companies](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-companies.md).

-->

## 自定义季度更改

>[!NOTE]
>
>预览： 2026年12月3日
>生产快速发布： 2026年12月17日
>适用于所有人的生产： 2027年1月21日

“设置”中的“自定义季度”区域已重命名为“日期和事件”。

根据贵公司已购买的包，作为系统管理员，您可能会遇到以下情况：

* 对于具有Workfront包的客户，“设置”中的“自定义季度”区域已重命名为“日期和事件”。 对于这些客户，此区域中的功能没有更改。
* 对于具有Workfront和规划包的客户，除了将“自定义季度”区域重命名为“日期”和“事件”外，还向新区域添加了以下三个部分：
  * 自定义季度
  * 地区节假日
  * 自定义事件

您现在可以在其他区域（包括假日或自定义事件）中配置自定义日历。 假日和自定义事件显示在Workfront Planning的时间轴和日历视图中。 它们在Workfront中不可见。

有关详细信息，请参阅[配置自定义季度、日期和事件](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)。

## 公式常量

>[!NOTE]
>
>预览： 2026年12月2日
>生产快速发布：待定
>为所有人生产：待定

管理员现在可以创建公式常量：可在计算字段中引用的全局定义的可重用表达式。 在&#x200B;**设置** > **自定义Forms** > **公式常量**&#x200B;中定义一次表达式，然后在多个自定义表单的计算字段中使用{CONST:constantName}语法引用该表达式，而不会重复计算逻辑。 公式常量还可以引用其他公式常量。

<!-- NEEDS HELP LINK: the CSV release note has an empty link "For more information, see []()." Add the article before publishing. -->

## 时间表配置文件和小时类型列表的界面更新

>[!NOTE]
>
>预览： 2026年11月19日
>生产快速发布： 2026年11月19日
>适用于所有人的生产： 2026年11月19日
>[!BADGE 超出计划]{type=Neutral}

我们更新了“设置”部分中时间表配置文件和小时类型列表的外观，并将其转换为增强列表。

有关信息，请参阅[使用增强列表](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md)。

## 可用于Workfront Planning的环境升级

>[!NOTE]
>
>生产和沙盒快速发布： 2026年11月12日
>适用于每个人的生产、预览、沙盒： 2026年12月17日
>[!BADGE 超出计划]{type=Neutral}

>[!NOTE]
>
>Workfront Planning的环境促销活动仅适用于除工作流包外还购买了Workfront Planning包的客户。 已购买Workfront Planning作为独立产品的客户无法使用此功能。

Workfront管理员现在可以将Workfront Planning工作区及其对象从一个环境提升到另一个环境，因此您不再需要手动重建配置。 这样可节省时间并减少手动设置带来的错误。

不属于导出工作区的记录、自动化和字段无法提升。

此功能需要Prime或Ultimate Workflow和Planning包、标准许可证以及Workfront管理员访问权限。

有关信息，请参阅[为Workfront Planning使用环境升级](/help/quicksilver/planning/general/planning-environment-promotion.md)。

## 删除附加自定义表单的权限

>[!NOTE]
>
>预览： 2026年10月29日
>生产快速发布： 2026年11月12日
>适用于所有人的生产： 2027年1月21日

共享自定义表单时，您现在可以为具有表单管理访问权限的用户设置权限，以从表单附加到的对象中删除表单。

有关详细信息，请参阅[共享自定义表单](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/share-access-to-a-custom-form.md)。

## 将自定义字段标记为特色字段

>[!NOTE]
>
>预览： 2026年10月29日
>生产快速发布： 2026年12月17日
>适用于所有人的生产： 2027年1月21日

现在，您可以在字段列表或自定义表单设计器中将自定义字段标记为特色字段。 当您使用某些列表和报告（例如项目、任务和问题列表）并构建筛选器、视图和分组时，这些字段显示在&#x200B;**精选字段**&#x200B;部分中的可用字段列表顶部。

标记为精选的字段也会显示在表单设计器中的字段库的顶部。

有关详细信息，请参阅[创建自定义表单](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)。

## 更改格式时在自定义字段上验证的值

>[!NOTE]
>
>预览： 2026年10月29日
>生产快速发布： 2026年11月12日
>适用于所有人的生产： 2027年1月21日

现在，当您将现有文本自定义字段格式更改为数字或货币时，系统会检查是否存在不兼容的值。

如果该字段的现有值全部为数字，则系统只是更新字段格式。 但是，如果任何现有值为非数字，系统会显示一条警告消息，指出保存字段时将清除不兼容的值。

有关详细信息，请参阅[创建自定义表单](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)。

## 更改历史记录现在跟踪画布功能板对象

>[!NOTE]
>
>预览： 2026年10月29日
>生产快速发布： 2026年10月29日
>为每个人生产：2026年10月29日
>[!BADGE 超出计划]{type=Neutral}

更改历史记录现在会记录对画布功能板的更改。 您可以查看是谁创建、更新或删除了功能板或报表，以及何时创建、更新或删除了功能板或报表以及更改了哪些内容。

要开始跟踪画布仪表板更改，必须在设置>更改跟踪>配置中配置&#x200B;**仪表板**、**报表**&#x200B;和&#x200B;**报表配置**&#x200B;对象。

有关详细信息，请参阅[查看和管理更改历史记录](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/view-and-manage-change-history.md)。
