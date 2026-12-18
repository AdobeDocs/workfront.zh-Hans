---
title: 审核日志概述
user-type: administrator
product-area: system-administration;user-management
navigation-topic: create-and-manage-users
description: 作为Adobe Workfront管理员，您可以使用审核日志跟踪过去90天内系统中触发的用户更改。
author: Alina
feature: System Setup and Administration
role: Admin
exl-id: 6adb4146-42fd-4eda-b46f-c61d7ff71df6
TQID: 'https://experienceleague.adobe.com/b8KE8bhRtjvjNMP7PITNODthh1ihA-RufLVZZFo427A'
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4957f3f7f5c299a052244809ed80d805a24c2a99
workflow-type: tm+mt
source-wordcount: '1661'
ht-degree: 3%
---
# 审核日志概述

<!--Audited: 08/2025-->

作为Adobe Workfront管理员，您可以使用下述审核日志跟踪过去90天内系统中触发的用户更改。

有关查看和筛选您想要在这些审核日志中查看内容的说明，请参阅[查看和导出审核日志](../../../administration-and-setup/add-users/create-and-manage-users/view-and-export-audit-logs.md)。

## 可在审核日志中找到的信息

每个审核日志条目中记录了以下字段：

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">日期和时间</td> 
   <td>操作发生的时间。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">日志类型</td> 
   <td>审核日志的类型，如访问级别或自定义表单。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">用户名</td> 
   <td> <p>执行操作的用户的名称。</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">操作</td> 
   <td> 用户执行的操作，如更改、创建和删除。 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">对象</td> 
   <td> 因操作而受影响的对象的名称。 </td> 
  </tr> 
  <tr> 
   <td role="rowheader">详细信息</td> 
   <td>有关操作的其他详细信息。 将鼠标悬停在文本上可阅读完整消息。</td> 
  </tr> 
  <tr> 
   <td role="rowheader">IP 地址</td> 
   <td> <p>执行操作时执行操作的用户的IP地址。</p> <p>IP地址对于某些系统操作不可用。</p> </td> 
  </tr> 
 </tbody> 
</table>

## 审核日志类型和触发这些类型的操作

* [所有日志类型](#all-log-types)
* [访问级别](#access-level)
* [企业配置文件](#business-profiles)
* [业务规则](#business-rules)
* [公司](#company)
* [条件](#condition)
* [自定义字段](#custom-field)
* [自定义表单](#custom-forms)
* [自定义分区](#custom-section)
* [汇率](#exchange-rate)
* [组](#group)
* [工作角色](#job-role)
* [Portfolio转换](#portfolio-conversion)
* [主要文件夹](#primary-folder)
* [优先级](#priority)
* [项目偏好设置](#project-preference)
* [严重性](#severity)
* [状态](#status)
* [沙盒刷新](#sandbox-refresh)
* [任务和问题首选项](#tasks-issues-preferences)
* [用户](#user)
  <!--* [Login Attempt](#login-attempt)-->

### 所有日志类型

审核日志记录以下内容：

* 成功登录
* 显式注销
* Workfront处理的登录失败事件，包括在Adobe Admin Console登录后从其身份验证服务收到的事件。

覆盖范围取决于身份验证流程。 这些日志并不是Adobe IMS或外部身份提供程序身份验证尝试失败的完整记录，并且并非每个会话到期或终止都必然被记录。

条目不区分浏览器和移动活动，也不一定代表全新的交互式登录。

当Workfront管理员使用登录身份时，生成的登录审核条目在“用户名”字段中显示“系统”，而不是单个用户名。 系统归因也用于其他系统上下文事件，其本身不会标识登录身份操作。

### 访问级别 {#access-level}

当用户执行以下操作之一时，系统会生成访问级别日志条目：

* 创建访问级别
* 删除访问级别
* 更改访问级别：

  * 修改许可证类型
  * 更改项目、任务、问题、项目组合、项目、报告、文档、用户或模板的权限

    >[!NOTE]
    >
    >系统不会记录对“财务数据”或以下访问类型中的任何权限更改：“查看”和“编辑”。
    >
    >例如，如果用户将Planner访问类型从查看更改为编辑，系统不会显示微调设置下拉菜单中包含的信息。

### 企业配置文件

当用户执行以下操作之一时，系统会生成业务配置文件审核日志条目：

* 创建业务配置文件
* 编辑业务配置文件：
* 删除业务配置文件

### 业务规则

Business Rules仅适用于已购买Ultimate Workfront包的客户。 有关详细信息，请参阅[创建和编辑业务规则](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/business-rules.md)。

当用户执行以下操作之一时，系统会生成一个Business Rule审核日志条目：

* 创建业务规则
* 编辑业务规则：

  * 重命名
  * 添加或删除表达式
  * 更改触发器

* 删除业务规则

### 公司 {#company}

当用户执行以下操作之一时，系统会生成一个“公司”审核日志条目：

* 创建公司
* 更改公司：

  * 重命名
  * 添加或删除成员
  * 添加、编辑或删除其组字段中的值
  * 添加或编辑工作角色的公司记帐费率
  * 删除工作角色的公司记帐费率
  * 将其设置为组织的主要公司
  * 附加或移除自定义表单

* 删除公司

有关状态的详细信息，请参阅[状态概述](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/statuses-overview.md)。

### 条件 {#condition}

当用户执行以下操作之一时，系统会生成“条件”审核日志条目：

* 创建条件
* 更改条件：

  * 更改名称
  * 更改颜色
  * 将其设置为默认值
  * 更改或删除条件的描述
  * 隐藏或显示条件

* 删除条件

有关配置工作角色的更多信息，请参阅[创建或编辑自定义条件](../../../administration-and-setup/customize-workfront/create-manage-custom-conditions/create-edit-custom-conditions.md)。

### 自定义字段 {#custom-field}

当用户执行以下操作之一时，系统会生成“自定义字段”审核日志条目：

* 创建自定义字段
* 更改自定义字段：

  * 更改API名称、标签、说明或格式
  * 更改显示类型

    仅当字段是以下类型之一时，此选项才可用：单行、段落、下拉列表、复选框、单选按钮

  * 更改字段大小

    仅当字段是以下类型之一时才可用：单行、段落、富文本

  * 添加、删除或隐藏字段选项
  * 编辑字段选择标签或值
  * 将字段选择配置为默认选中或不选中
  * 将下拉字段配置为允许多选或单选
  * 配置日期字段以显示或不显示时间
  * 编辑超链接或更改描述性文本字段中的值

* 删除自定义字段
* 共享自定义字段

### 自定义表单 {#custom-form}

当用户执行以下操作之一时，系统会生成自定义Forms审核日志条目：

* 创建自定义表单
* 更改自定义表单：

  * 更改名称或描述
  * 启用或禁用“活动”
  * 添加或删除字段或部分
  * 对于自定义部分，将更改其他设置下的设置
  * 将字段更改为必填或非必填字段
  * 更改自定义字段中的计算
  * 在说明悬停文本中隐藏或显示与计算字段关联的公式
  * 启用或禁用更新以前的计算
  * 添加或更改字段逻辑

    <!--   
     <li data-mc-conditions="QuicksilverOrClassic.Draft mode"><p>Adds or changes a filter for a typeahead field</p></li>   
     -->

* 删除自定义表单
* 共享自定义表单

### 自定义分区 {#custom-section}

当用户在自定义表单中执行以下操作之一时，系统会生成“自定义分区”审核日志条目：

* 创建自定义分区
* 更改自定义分区的名称或描述
* 删除自定义分区

有关自定义表单中自定义分区的信息，请参阅[创建自定义表单](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)。

### 汇率 {#exchange-rate}

当用户执行以下操作之一时，系统会生成一个汇率审核日志条目：

* 创建汇率
* 更改汇率：

  * 添加货币
  * 更改币种的汇率
  * 将货币设置为系统中所有项目和报表的基本（默认）货币

* 删除汇率

有关配置汇率的详细信息，请参阅[设置汇率](../../../administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md)。

### 组 {#group}

当用户执行以下操作之一时，系统会生成一个组审核日志条目：

* 创建组
* 删除组
* 更改组：

  * 添加或删除用户
  * 添加或删除子组

### 职位角色 {#job-role}

当用户执行以下操作之一时，系统会生成“工作角色”审核日志条目：

* 创建工作角色
* 更改工作角色：

  * 更改名称
  * 添加、更改或删除说明
  * 添加、更改或删除每小时成本（成本/小时）
  * 添加、更改或删除记帐费率（计费/小时）

* 删除工作角色

有关配置工作角色的更多信息，请参阅[创建和管理工作角色](../../../administration-and-setup/set-up-workfront/organizational-setup/create-manage-job-roles.md)。

### 项目组合转换

产品组合转换为使用企业存储时的记录。

有关信息，请参阅[Adobe云存储概述](/help/quicksilver/review-and-approve-work/esm-overview.md)。

### 主要文件夹

记录创建、重命名、移动、删除和共享对与任务、问题项目（存储Adobe云存储文档）关联的主文档文件夹所做的更改。


<!--

### Login Attempt {#login-attempt}

this filter was removed, no longer visible in the UI; however this information is still visible if you choose "All Log Types", so I moved what Garnik Nersisyan told me to update here to that section instead - see slack - https://workfront.slack.com/archives/CK10D8X53/p1795437469739109?thread_ts=1795162441.606009&cid=CK10D8X53
-->

<!--
Old note for this section:
Delete me October 2026
-->

<!--
Old text, Garnik asked me to replace it with the below text instead:

The system generates a Login Attempt audit log entry when a user does one of the following actions:

* Logs in, logs out, or fails a login attempt in Workfront (in a browser and in the mobile app)
* Logs in, logs out, or fails a login attempt in any Workfront integration (such as Workfront for Slack)
* Logs in or logs out of the Workfront API

Login Attempt Logs do not record when a Workfront administrator uses the Log In As feature.
-->

<!--

I got a slack from Miyuki Hazeyama and Garnik Nersisyan on Dec 2 that said this is still working, so I made the note available again (above) and I hid this note because they said this is inaccurate: 

>[!NOTE]
>
>Because all organizations have been onboarded to the Adobe Admin Console, this feature is no longer available.See your network or IT administrator if you need more information.
-->

<!-- 
this info is valid, per Garnik, but needs to be under All Log Types; I moved it there: 

The audit logs record the following: 

* A successful login
* An explicit logout
* A failed-login event processed by Workfront, including events received from its authentication service after Adobe Admin Console onboarding.

Coverage depends on the authentication flow. These logs are not a complete record of failed Adobe IMS or external identity-provider authentication attempts, and not every session expiration or termination is necessarily recorded. 

Entries do not distinguish browser from mobile activity and do not necessarily represent a fresh interactive login.

When a Workfront administrator uses Log In As, the resulting login audit entry displays System in the User Name field rather than an individual user's name. System attribution is also used for other system-context events and does not, by itself, identify a Log In As action.
-->


### 优先级 {#priority}

当用户执行以下操作之一时，系统会生成“优先级”审核日志条目：

* 创建优先级
* 更改优先级：

  * 更改名称
  * 更改颜色
  * 将其设置为默认值
  * 添加、更改或删除优先级的说明
  * 隐藏或显示优先级

* 删除优先级

有关配置优先级的详细信息，请参阅[创建和自定义优先级](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/create-customize-priorities.md)。

### 项目偏好设置 {#project-preference}

当用户执行以下操作之一时，系统会生成“项目首选项”审核日志条目：

* 创建自定义季度
* 更改项目偏好设置：

  * 锁定或解除锁定
  * 更改其中一个设置
  * 启用、禁用或编辑它
  * 编辑时间线计算

* 删除自定义季度

有关项目首选项的详细信息，请参阅[配置系统范围项目首选项](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md)。

### 严重性 {#severity}

当用户执行以下操作之一时，系统会生成严重性审核日志条目：

* 创建问题严重性
* 更改问题严重性：

  * 更改名称
  * 更改颜色
  * 将其设置为默认值
  * 更改或移除严重程度的描述
  * 隐藏或显示严重程度

* 删除问题严重程度

有关配置工作角色的更多信息，请参阅[创建或自定义问题严重程度](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/create-customize-issue-severities.md)。

### 沙盒刷新

记录沙盒刷新的计划和取消。 它不记录刷新的完成。

### 状态 {#status}

当用户执行以下操作之一时，系统会生成“状态”审核日志条目：

* 在系统或组级别创建状态
* 更改系统或组级别上的状态：

  * 重命名
  * 使其成为默认状态
  * 锁定或解除锁定
  * 隐藏或取消隐藏它
  * 更改颜色或描述

* 删除系统或组级别上的状态

有关状态的详细信息，请参阅[状态概述](../../../administration-and-setup/customize-workfront/creating-custom-status-and-priority-labels/statuses-overview.md)。

### 任务和问题首选项 {#tasks-issues-preferences}

当用户通过以下方式之一更改“任务和问题”首选项时，系统会生成“任务和问题首选项”审核日志条目：

* 锁定或解锁首选项
* 更改首选项的设置
* 更改任务、问题或请求的访问设置

有关任务和问题首选项的详细信息，请参阅[配置系统范围的任务和问题首选项](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-task-issue-preferences.md)。

### 用户 {#user}

当用户执行以下操作之一时，系统会生成“用户”审核日志条目：

* 创建用户

  <!--
  DRAFTED IN FLARE:
  Gevorg checking with Jonah on whether this note should be here:
  
  -->

  >[!NOTE]
  >
  >由于所有组织都已登记到Adobe Admin Console，因此该功能不再可用。如果需要更多信息，请咨询您的网络或IT管理员。

* 删除用户
* 更改用户的访问级别、公司、团队或组
* 激活用户
* 停用用户
