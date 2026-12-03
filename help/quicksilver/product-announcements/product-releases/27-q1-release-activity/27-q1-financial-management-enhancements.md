---
title: 2027年第一季度财务管理增强功能
description: 2027年第一季度财务管理增强功能
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 9a7d78f5d4d248a7335e9ae53e72c42b5eb2a9f0
workflow-type: tm+mt
source-wordcount: '366'
ht-degree: 0%
---

# 2027年第一季度财务管理增强功能

本页介绍了在2027年第一季度发布到“预览”环境时执行的Financial Management增强功能。 如上所述，这些增强功能将在“生产”环境中提供。

有关2027年第一季度发布周期中此时可用的所有更改列表，请参阅[&#x200B; 2027年第一季度发布概述](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md)。

## 用户的工作角色生效日期

>[!NOTE]
>
>预览： 2026年12月3日
>生产快速发布： 2026年12月17日
>适用于所有人的生产： 2027年1月21日

您现在可以为用户授予不同时间段的不同工作角色。 编辑用户配置文件时，单击&#x200B;**按日期定义角色**，选择主要角色和其他角色，输入每个角色的分配百分比，并选择角色生效的日期。 您可以设置将来的开始日期、查看用户以前的角色以及删除日期定义。

Workfront在计算财务信息时，会使用在工作日期处于活动状态的工作角色。 例如，如果用户是初级Designer，那么即使在该用户被提升为高级Designer后，其记录的小时数仍按Junior Designer费率计算成本和计费。 有效日期工作角色用于资源计划员中的实际成本和收入、计划成本和收入、人员配备计划和每小时成本。

直接在用户配置文件上设置的成本费率或记帐费率的优先级仍高于工作角色费率。

有关详细信息，请参阅[编辑用户配置文件](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md)和[收入和成本层次结构概览](/help/quicksilver/manage-work/projects/project-finances/overview-revenue-cost-hierarchy.md)。

<!--

## Apply markup to billable expenses

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now apply markup to billable expenses. When an expense is marked as Billable, the billable amount, based on the calculation strategy you select, is added to the Planned Revenue and Actual Revenue of the project, and the markup is applied when you bill clients.

You can select one of the following calculation strategies:

* Pass-through: The cost is billed to the client with no markup.
* Flat amount: A set amount is billed to the client, regardless of the cost.
* Markup percent: The cost is increased by the specified percent, and the increased amount is billed to the client.
* Markup fixed: The cost is increased by the specified amount, and the increased amount is billed to the client.

Administrators can add expense types, with markup, to a rate card. When the rate card is attached to a project, the expense types and their markup are applied to the project. You can also set the calculation strategy and billing rate on individual project and task expenses, which overrides the markup from the rate card.

For more information, see [Overview of billable expenses, revenue, and markup](/help/quicksilver/manage-work/projects/project-finances/expense-markup-overview.md), [Manage project expenses](/help/quicksilver/manage-work/projects/project-finances/manage-project-expenses.md), and [Manage rate cards](/help/quicksilver/administration-and-setup/manage-enterprise-operations/manage-rate-cards.md).

-->

## 停用汇率

>[!NOTE]
>
>预览： 2026年12月3日
>生产快速发布： 2026年12月17日
>适用于所有人的生产： 2027年1月21日

系统管理员现在可以从汇率列表中停用货币。

停用而不是删除货币可让您稍后再次激活。

已停用的货币不会显示为列表选项。 例如，无法将已停用的货币设置为项目的默认货币。 如果项目在停用之前以该货币和汇率设置，则该货币将保留在项目中。

有关信息，请参阅[设置汇率](/help/quicksilver/administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md)。
