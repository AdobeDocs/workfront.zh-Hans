---
user-type: administrator
product-area: system-administration;user-management
navigation-topic: organization-setup
title: 工作角色概述
description: 工作角色表示用户可能填充的功能能力或技能集。 本文介绍了Adobe Workfront中工作角色的各种用法。
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: dead6081-dfd2-4b1a-8be2-32a0ba813bc3
TQID: 'https://experienceleague.adobe.com/mnbklDR2PuLvTiu1QgzPih4Cp-jkZ2wy-pYj4-Qa5Zo'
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
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: d3382524-5489-431b-bde9-271ab257bc37
    internal-label: Workfront Scenario Planner
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b524776012c6437f9b753b437093ecfd8a8d387b
workflow-type: tm+mt
source-wordcount: '504'
ht-degree: 3%
---
# 工作角色概述

<!-- becky check me: Added the Preview notice below because this article now has highlighted date-effective job role content. The source says the date-effective-user-job-roles flag is currently on only for some customers (agency package, some sandboxes). Confirm whether the notice should instead say this is limited availability. Remove the notice and the preview highlighting when the feature is GA. -->

<div class="preview">此页面上高亮显示的信息是指尚未普遍可用的功能。 它仅在“预览”环境中对所有客户可用。</div>


工作角色表示用户可能填充的功能能力或技能集。 本文介绍了[!DNL Adobe Workfront]中工作角色的各种用法。

有关管理工作角色的更多信息，请参阅以下文章：

* [创建和管理工作角色](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)
* [删除职位角色](../../../administration-and-setup/set-up-workfront/organizational-setup/delete-job-roles.md)
* [取消激活工作角色](../../../administration-and-setup/set-up-workfront/organizational-setup/deactivate-job-roles.md)

您可以将工作角色用于以下目的：

* 您可以将用户与工作角色关联，以指明他们能够执行的技能。 您可以将一个用户与多个工作角色关联。 有关信息，请参阅[添加用户](../../../administration-and-setup/add-users/create-and-manage-users/add-users.md)和[编辑用户配置文件](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md)。
<!-- becky check me: Added the next bullet to point to date effective job roles. Confirm the wording and placement. -->

* <span class="preview">您可以为不同时间段的用户授予不同的工作角色。 然后，Workfront在计算成本和收入时，会使用在工作日期有效的工作角色。 有关信息，请参阅[编辑用户配置文件](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md)。</span>
* 使用[!DNL Workfront]资源管理工具时，必须将用户与工作角色关联。 在某些情况下，这是在[!DNL Workfront]中管理资源的先决条件。 有关信息，请参阅[资源管理入门](../../../resource-mgmt/resource-mgmt-overview/get-started-resource-management.md)。
* 您可以将工作角色添加到资源池。 与所添加角色关联的所有用户都将成为资源池的一部分。 有关信息，请参阅[创建资源池](../../../resource-mgmt/resource-planning/resource-pools/create-resource-pools.md)
* 您可将工作角色用作占位符，以便在您还不知道谁可能能够完成工作时将他们分配给工作项。

  例如，我们建议您在创建模板时将任务与工作角色关联，目前还不清楚哪个用户以后可能会分配到实际工作。 有关信息，请参阅以下文章：

  * [创建项目模板](../../../manage-work/projects/create-and-manage-templates/create-template.md)
  * [分配任务](../../../manage-work/tasks/assign-tasks/assign-tasks.md)
  * [分配问题](../../../manage-work/issues/manage-issues/assign-issues.md)

* 您可以将工作角色与项目、任务或问题审批流程关联，任何能够履行工作角色的用户都可以做出审批决定。 有关详细信息，请参阅[为工作项创建批准流程](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md)。
* 您可以与工作角色共享以下对象：

  * 项目
  * 任务
  * 问题
  * 项目组合
  * 项目群
  * 模板
  * 模板任务
  * 报告
  * 仪表板

    有关共享对象的信息，请参阅[共享对象权限概述](../../../workfront-basics/grant-and-request-access-to-objects/sharing-permissions-on-objects-overview.md)。

* 在构建请求队列时，您可以将工作角色与工艺路线规则关联。 有关信息，请参阅[创建路由规则](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md)。
* 您可以将布局模板分配给工作角色。 已分配工作角色作为主要角色的任何人都可以根据分配的布局模板查看[!DNL Workfront]。

  >[!NOTE]
  >
  >如果用户为其用户配置文件分配了布局模板，则该模板优先于分配给其主要工作角色的模板。 有关详细信息，请参阅[将用户分配给布局模板](../../../administration-and-setup/customize-workfront/use-layout-templates/assign-users-to-layout-template.md)。

* 使用[!DNL Adobe Workfront Scenario Planner]时，您可以将工作角色分配给计划和计划以管理资源的可用性。 这需要[!DNL Scenario Planner]的额外许可证。 有关详细信息，请参阅[开始使用 [!DNL Scenario Planner]](../../../scenario-planner/get-started-with-scenario-planning.md)。

