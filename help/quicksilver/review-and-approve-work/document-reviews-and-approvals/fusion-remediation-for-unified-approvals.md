---
product-area: documents
navigation-topic: approvals
title: 更新Workfront Fusion方案以进行统一审查和批准
description: 在您的组织采用Workfront云存储并统一审查和批准时，清点、分类和修复基于旧版Workfront Proofing构建的Adobe Fusion场景。
author: Courtney
feature: Work Management, Digital Content and Documents
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 090bfa3ad1685d5f760abd7ddb0763290a4e9304
workflow-type: tm+mt
source-wordcount: '855'
ht-degree: 0%
---
# 更新Workfront Fusion方案以进行统一审查和批准

当您的组织迁移到Adobe云存储时，某些Workfront Fusion方案需要更新才能使用使用Adobe云存储的项目。 使用Workfront Proof、创建项目或使用文档的场景最有可能受到影响。 仅适用于旧版Workfront存储项目的方案仍可照常使用。

Fusion迁移评估技能通过Adobe Workfront Fusion MCP服务器读取场景，并告诉您哪些场景需要更改以及下一步要做什么。 您可以在受支持的AI代理平台（如Claude、ChatGPT或Copilot）中使用它。

在Workfront管理员为您的方案使用项目的组打开Adobe云存储之前，运行评估。 这样您就有时间先更新受影响的场景。

有关您的组织迁移到Adobe云存储时所做更改的摘要，请参阅[在Adobe云存储上迁移到Workfront](/help/quicksilver/review-and-approve-work/workfront-storage.md)。

## 先决条件

在使用技能之前，您必须：

* 使用Adobe Workfront Fusion MCP服务器将Fusion连接到AI代理平台。 有关信息，请参阅Workfront Fusion文档中的[配置Adobe Workfront Fusion MCP服务器](https://experienceleague.adobe.com/zh-hans/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server)。
* 拥有活动的Adobe Workfront Fusion许可证并访问要审查的Fusion组织。
* 拥有Fusion用户角色和团队角色，这些角色可授予对要审阅的方案的访问权限。
* 有权访问支持Claude、ChatGPT或Copilot等技能的MCP兼容的人工智能代理平台。

>[!IMPORTANT]
>
>该技能仅读取您的场景。 它不会创建、运行、更新或删除它们。


## 安装技能

在AI代理平台中安装该技能一次，然后开始新对话以使用它。

* **Claude**：在“自定义”>“技能”中上传技能文件。 有关详细信息，请参阅克劳德文档中的[在Claude中使用技能](https://support.claude.com/en/articles/12512180-use-skills)。
* **ChatGPT**：在“插件”>“技能”中上传技能。 有关详细信息，请参阅ChatGPT文档中的ChatGPT中的[技能](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)。
* **Copilot**：将技能添加到您的Copilot代理或工作区。 有关更多信息，请参阅以下文章：
  * 在Microsoft Copilot Studio文档中[向代理添加现有技能](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing)
  * [在GitHub Copilot文档中添加GitHub Copilot的代理技能](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)

要确认已安装技能，请要求座席列出其可用的技能。

## 您可以使用该技能做什么

安装技能后，请让工程师用自然语言查看您的场景。 您可以运用该技能执行以下操作：

* **查看单个方案。** 了解某个方案是否受影响、原因以及如何修复它。 我们建议从一个方案开始。
* **查看所有方案。** 获得一份摘要，其中按场景所需的关注度对场景进行分组，以便您能够规划工作。
* **查找使用Workfront Proof的方案。** 这些情况最有可能需要重建。
* **清除后续步骤。** 对于每个受影响的方案，该技能说明了是更新、重建方案，还是使用审批模板等本机功能替换方案。
* **在生成新方案时对其进行检查。** 审查您将来创建的方案，确保它们可以与Adobe云存储配合使用以及统一审查和批准。

### 示例提示

* *在迁移到Adobe云存储之前，使用Fusion迁移评估技能查看我的活动方案，并告知我哪些方案需要更改。*
* *我的哪些方案使用Workfront Proof？*
* *此方案需要什么才能用于Adobe云存储项目？*

如果您可以访问多个Fusion组织，则可以在对话期间切换组织。 要求代理列出您的组织，然后要求它切换到要审阅的组织。 例如： _切换到营销运营组织_。

当您重建场景时，我们建议使用Adobe Workfront统一审查和批准连接器。 有关详细信息，请参阅Workfront Fusion文档中的[Adobe Workfront统一审阅和批准模块](https://experienceleague.adobe.com/zh-hans/docs/workfront-fusion/using/references/apps-and-their-modules/adobe-connectors/workfront-review-and-approvals-modules)。

>[!NOTE]
>
>有时，技能无法确定场景的后续步骤。 发生这种情况时，请联系Workfront客户支持。 告诉他们您已使用Fusion迁移评估技能，并包含该技能针对该方案的调查结果。

## 下载技能

[下载Fusion迁移评估技能](assets/fusion-acs-ura-migration.zip)

## 相关文章

* [配置Adobe Workfront Fusion MCP服务器](https://experienceleague.adobe.com/zh-hans/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server)
* [在Adobe云存储上迁移到Workfront](/help/quicksilver/review-and-approve-work/workfront-storage.md)
* [统一审查和批准概述](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/document-approvals-overview.md)
* [统一审查和批准入门](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md)
