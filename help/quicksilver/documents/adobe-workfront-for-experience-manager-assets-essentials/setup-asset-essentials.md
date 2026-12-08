---
product-area: documents;workfront-integrations
navigation-topic: adobe-workfront-for-experince-manager-asset-essentials
title: 配置Experience Manager Assets Essentials集成
description: 将您的工作与Experience Manager Assets Essentials中的内容连接起来。
author: Courtney
feature: Digital Content and Documents, Workfront Integrations and Apps
exl-id: abaa76e2-bbf1-47d0-8bdc-4e950df4f7ea
TQID: 'https://experienceleague.adobe.com/4ZNz4MKc5hvipk8bFpnPZIuWMrDLHjH-UdNiaJuY5WA'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: a1f87682-0525-5459-aa06-3560bb4c3b2a
    internal-label: Workfront Integrations and Apps
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '689'
ht-degree: 3%
---
# 配置 Experience Manager Assets Essentials 集成

将您的工作与Experience Manager Assets Essentials中的内容连接起来&#x200B;：

* 将资源和元数据从Adobe Workfront推送到Experience Manager Assets &#x200B; Essentials
* 将Experience Manager Assets Essentials中的资源关联到Workfront中的项目和任务&#x200B;。
* 促进推送到Experience Manager Assets Essentials的资源的版本控制工作流

>[!NOTE]
>
>您还可以跨组织ID将多个Experience Manager Assets存储库连接到一个Workfront环境，或将多个Workfront环境连接到一个Experience Manager Assets存储库。 对于要设置的每个集成，请按照本文中的配置说明进行操作。<br>
>此功能在新的“文档”区域中不可用。

## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。

<table>
  <tr>
   <td><strong>Adobe Workfront包</strong>
   </td>
   <td>“任一”
   </td>
  </tr>
  <tr>
   <td><strong>Adobe Workfront许可证</strong>
   </td>
   <td>
   <p>标准</p>
   <p>规划</p>
   </td>
  </tr>
  <tr>
   <td><strong>其他产品</strong>
   </td>
   <td>您必须安装了Experience Manager Assets as a Cloud Service或Assets Essentials，并且您必须作为用户添加到产品中。
   </td>
  </tr>
  <tr>
   <td><strong>Experience Manager权限</strong>
   </td>
   <td>您必须具有Experience Manger集成中目标文件夹的写入权限。
   </td>
  </tr>
  <tr>
   <td><strong>访问级别配置</strong>
   </td>
   <td>您必须是Workfront管理员才能配置Experience Manager集成。 配置后，具有Standard或Plan许可证的用户可以在单个项目上设置链接文件夹。
   </td>
  </tr>
</table>

有关此表中信息的更多详细信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。



+++

## 设置集成

{{step-1-to-setup}}

1. 左侧面板中的Select **文档** ![文档图标](assets/document-icon.png)，然后选择&#x200B;**Experience Manager Assets**。
1. 单击&#x200B;**添加Experience Manager集成**。

将打开&#x200B;**Experience Manager Assets**&#x200B;框。

1. 指定以下内容：

   <table>
   <tr>
      <td><strong>名称</strong>
      </td>
      <td>在“文档”区域的“新增”按钮中，输入您希望用户看到的名称。
      </td>
   </tr>
   <tr>
      <td><strong>导航URL</strong>
      </td>
      <td>系统会自动填充导航URL。 此URL用于从主菜单链接到组织的Assets Essentials实例以进行快速访问。
      </td>
   </tr>
   <tr>
      <td>
      <strong>Experience Manager Assets存储库</strong>
      </td>
      <td>
      系统会自动填充与您的组织ID关联的Experience Manager存储库。
      </td>
   </tr>
   </table>

1. 单击&#x200B;**保存**&#x200B;或转到本文中的[设置元数据（可选）](#set-up-metadata-optional)部分。


## 设置元数据（可选）

将Workfront对象数据映射到Experience Manager Assets中的资源媒体字段。 元数据在首次从Workfront推送资源时映射。


### 先决条件

在开始之前，您必须

* 在Experience Manager Assets Essentials中配置元数据架构，如[配置Adobe Workfront和Experience Manager Assets之间的资源元数据映射](https://experienceleague.adobe.com/zh-hans/docs/experience-manager-cloud-service/content/assets/integrations/configure-asset-metadata-mapping)中所述。
* （可选）在Workfront中配置自定义表单字段。 Workfront提供了许多内置自定义字段。 但是，您也可以创建自己的自定义字段。 有关详细信息，请参阅[创建自定义表单](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)。

## 支持的Workfront和Experience Manager Assets字段

### AEM关键词

您可以将任何Workfront支持的字段映射到Experience Manager Assets Essentials中的关键字。

要将字段链接到关键字，请在元数据映射区域的Experience Manager Assets字段下拉列表中选择`xcm:keywords`。

要将多个单行文本字段映射到关键字，请在元数据映射的Workfront端和Experience Manager Assets端分别输入一个以逗号分隔的关键字值列表，`xcm:keywords`。 每个字段值都映射到单独的关键字。 您可以使用计算字段将多个Workfront字段组合到一个以逗号分隔的文本字段中。

<!--
Look for essentials article
For more information on keywords in Experience Manager Assets, including how to create and manage keywords, see [Administering Tags]( https://experienceleague.adobe.com/docs/experience-manager-64/administering/contentmanagement/tags.html?lang=zh-Hans).
-->


### 资源

元数据在首次从Workfront推送资源时映射。 在首次将资源发送到Experience Manager Assets Essentials时，具有内置或自定义字段的文档会自动映射到指定字段。

1. 在&#x200B;**Workfront字段**&#x200B;列中，选择一个内置或自定义Workfront字段。

   >[!NOTE]
   >
   >您可以将单个Workfront字段映射到多个Experience Manager Assets字段。 您无法将多个Workfront字段映射到一个Experience Manager Assets字段。

1. 在&#x200B;**Experience Manager**&#x200B;字段中，选择一个Experience Manager Assets字段。

   要将Workfront字段映射到Experience Manager Assets标记，请选择`xcm:keywords`。

1. 根据需要重复步骤1和2。
   ![启用元数据](assets/metadata-assets-essentials.png)
1. 单击&#x200B;**保存**&#x200B;或转到本文中的[设置链接文件夹（可选）](#set-up-linked-folders-optional)部分。


## 设置链接的文件夹（可选）

{{setup-linked-folder}}
