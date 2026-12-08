---
title: 配置文档集成
user-type: administrator
product-area: system-administration;workfront-integrations;setup
navigation-topic: administrator-integrations
description: 作为Adobe Workfront管理员，您可以配置文档集成以管理Workfront中的文档。
author: Courtney, Becky
feature: System Setup and Administration, Workfront Integrations and Apps, Digital Content and Documents
role: Admin
exl-id: cf5c4e3d-b45f-46cd-a938-22e412d1c491
TQID: 'https://experienceleague.adobe.com/RUHFPYpCgZq0qAMGB8-Na2olK7uHVtViIcygLUiTkSo'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
  - id: a1f87682-0525-5459-aa06-3560bb4c3b2a
    internal-label: Workfront Integrations and Apps
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: c4a58f26-aa43-4761-aafe-56f1e034d7d5
    internal-label: Adobe Workfront for Outlook
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '1184'
ht-degree: 4%
---
# 配置文档集成

{{highlighted-preview}}

<!-- Audited: 12/2023 -->

<!--
<p data-mc-conditions="QuicksilverOrClassic.Draft mode">***DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS. **</p>
-->

作为[!DNL Adobe Workfront]管理员，您可以配置文档集成以管理[!UICONTROL Workfront]中的文档。 您还可以配置[!UICONTROL Workfront]，使文档仅存储在文档服务应用程序中，而不存储在[!UICONTROL Workfront]本身中。 有关详细信息，请参阅[从外部应用程序链接文档](../../documents/adding-documents-to-workfront/link-documents-from-external-apps.md)中的[更新文档，并将文档从[!UICONTROL Workfront]链接到外部云提供商](../../documents/adding-documents-to-workfront/link-documents-from-external-apps.md#update-and-link-a-document-from-workfront-to-an-external-cloud-provider)。

>[!NOTE]
>
>若要允许[!DNL Workfront Proof]与[!DNL Workfront]服务器之间的开放通信，您可能需要将某些IP地址添加到您的。 有关详细信息，请参阅[配置防火墙的允许列表](../../administration-and-setup/get-started-wf-administration/configure-your-firewall.md)。

## 访问权限要求

+++ 展开可查看本文所述功能的访问权限要求。

<table>
  <tr>
   <td>Adobe Workfront 包
   </td>
   <td> <p>Prime或Ultimate</p>
    <p>工作流 Ultimate</p>
   </td>
  </tr>
    <tr>
   <td>Adobe Workfront 许可证
   </td>
   <td>标准
   <p>规划</p>
   </td>
  </tr>
   <tr>
   <td>访问级别配置
   </td>
   <td>您必须是[!DNL Workfront]管理员。
   </td>
  </tr>
</table>

有关此表中信息的更多详细信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++



## 受支持的集成

<!--DON'T DELETE, DRAFT OR HIDE THIS SECTION IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.-->

您可以配置以下集成来管理文档：

<!--
   Experience Manager Assets Essentials </p>
   -->

* [!DNL Workfront DAM]

* [!DNL Workfront Proof]

  从[!DNL Workfront Proof]链接校对允许您在[!DNL Workfront]内提供原本在[!DNL Workfront Proof]内创建的校对。

* [!DNL Microsoft SharePoint]

  有关与[!DNL SharePoint]集成的信息，请参阅[配置 [!DNL SharePoint] 集成](../../administration-and-setup/configure-integrations/configure-sharepoint-integration.md)。

* 第三方云文档提供商：

  * [!DNL Box]
  * [!DNL Dropbox]
  * [!DNL Dropbox Business]
  * [!DNL WebDAM]
  * [!DNL Microsoft OneDrive]
  * [!DNL Microsoft SharePoint]
  * [!UICONTROL Google驱动器]
  * Quip

  >[!TIP]
  >
  >您可以验证和批准从外部云提供商链接的文档，就像验证和批准直接上传到[!DNL Workfront]的文档一样。

* 其他文档提供程序（通过自定义文档集成）。

此外，您还可以通过第三方DAM集成来增强[!DNL Workfront]文档体验。 管理员必须启用这些功能，用户才能将服务链接到其[!DNL Workfront]帐户。

## 配置集成以管理文档

{{step-1-to-setup}}

1. 在左侧面板中，单击&#x200B;**[!UICONTROL 文档]** > **[!UICONTROL 云提供商]。**

1. （可选）要将文档存储在文档服务应用程序中，而不是存储在[!DNL Workfront]中，请选择&#x200B;**[!UICONTROL 阻止用户在[!DNL Workfront]]中存储文档。**

1. Select您希望启用的集成。
1. 单击&#x200B;**[!UICONTROL 保存]**。

如果您正在设置与[!DNL Workfront DAM]的集成，则可以启用[!DNL Workfront]以将元数据与文档包含在内。 有关映射元数据的信息，请参阅[设置元数据映射](../../administration-and-setup/configure-integrations/set-up-metadata-mapping.md)。

## 配置自定义文档集成

<!--
<p data-mc-conditions="QuicksilverOrClassic.Draft mode">(NOTE: ***DON'T DELETE, DRAFT OR HIDE THIS SECTION IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS. **)</p>
-->

自定义文档集成允许[!DNL Workfront]用户将文件链接到几乎任何系统的[!DNL Workfront]，前提是该系统能够与[!DNL Workfront]配合使用。

要使自定义集成可供用户使用，您首先需要构建集成。 有关如何生成与[!DNL Workfront]一起使用的集成的信息，请参阅[文档Webhooks API](../../wf-api/doc-wbhks-api/docu-webhook-api.md)。

构建自定义文档集成后，您可以将其提供给网站上的用户。

{{step-1-to-setup}}

1. 在左侧面板中，单击&#x200B;**[!UICONTROL 文档]** > **[!UICONTROL 自定义集成]**。

1. 单击&#x200B;**[!UICONTROL 添加自定义集成]**。
1. 输入以下信息以配置集成：

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL 名称]</td> 
      <td>自定义集成的名称。 这是用户在Workfront中使用集成时看到的名称。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL 基本API URL] </td> 
      <td>API调用的基本HTTP或安全HTTP URL。 例如， <code>https://&lt;documentprovider&gt;.com/api/v2</code></td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL 身份验证类型]</td> 
      <td> <p>对自定义集成进行授权的API调用时要使用的身份验证方法。</p> 
       <ul> 
        <li>如果选择<strong>[!UICONTROL OAuth]</strong>，请继续执行步骤5。</li> 
        <li>如果选择<strong>[!UICONTROL ApiKey]</strong>，请继续执行步骤6。</li> 
       </ul> </td> 
     </tr> 
    </tbody> 
   </table>

1. （视情况而定）如果您为&#x200B;**[!UICONTROL 身份验证类型]**&#x200B;选择了&#x200B;**[!UICONTROL OAuth]**&#x200B;身份验证，请输入以下信息：

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">[!UICONTROL 身份验证 URL]</td> 
      <td>用于用户身份验证的完整URL。 在OAuth配置过程中，[!DNL Workfront]将用户导航到此地址。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL 令牌端点URL]</td> 
      <td>用于检索 OAuth 令牌的完整 API URL。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL 客户端 ID]</td> 
      <td>此集成的OAut客户端ID。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL 客户端密钥]</td> 
      <td>此集成的OAut客户端密钥</td> 
     </tr> 
     <tr> 
      <td role="rowheader">[!UICONTROL 请求参数]</td> 
      <td> <p>输入要附加到每个API调用的查询字符串的可选值。 例如，access_type=offline。</p> <p>要添加多个请求参数，请单击<strong>+添加请求参数</strong>。</p> </td> 
     </tr> 
    </tbody> 
   </table>

   >[!TIP]
   >
   >显示在[!UICONTROL 自定义集成]页底部的[!DNL Workfront]重定向URI列出了用于向外部文档提供程序注册此集成的URI。

1. （视情况而定）如果您为&#x200B;**[!UICONTROL 身份验证类型]**&#x200B;选择了&#x200B;**[!UICONTROL ApiKey]**&#x200B;身份验证，请输入由自定义文档提供程序颁发的API密钥。

   [!DNL Workfront]使用此API密钥向文档提供商进行授权的API调用。

1. （可选） <span class="preview">要启用大文件支持，请在&#x200B;**[!UICONTROL 大文件支持]**&#x200B;部分中选择&#x200B;**[!UICONTROL 为大文件启用分块上载]**，然后在&#x200B;**[!UICONTROL 分块上载阈值(MB)]**&#x200B;字段中输入最大分块大小（以MB为单位）。 此字段接受最多100 MB的值。 启用后，超过25 MB的文件将按此大小的块上传，而不是在单个请求中上传。</span>

1. 单击&#x200B;**[!UICONTROL 保存]**&#x200B;以创建集成。

## 使用文档集成

有关用户如何使用验证的信息，请参阅[创建验证](../../review-and-approve-work/proofing/creating-proofs-within-workfront/create-proofs-in-wf.md)。

有关用户如何在配置第三方文档集成后使用这些集成的信息，请参阅[链接来自外部应用程序的文档](../../documents/adding-documents-to-workfront/link-documents-from-external-apps.md)。

### 将[!DNL Workfront]配置为将元数据发送到[!UICONTROL [!DNL Workfront] DAM] {#configure-workfront-to-send-metadata-to-workfront-dam}

<!--
<p data-mc-conditions="QuicksilverOrClassic.Draft mode">(NOTE: ***DON'T DELETE, DRAFT OR HIDE THIS SECTION IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS. **) </p>
-->

将文档从[!DNL Workfront]发送到[!DNL Workfront DAM]时，您还可以发送与该文档关联的信息。 有关文档的信息作为元数据映射到[!DNL Workfront DAM]。

信息仅单向映射，从[!DNL Workfront]到[!DNL Workfront DAM]，并且仅在文档上载到[!DNL Workfront DAM]时传输。 将来对Workfront字段所做的任何更改都不会在上传文档后更新[!DNL Workfront DAM]中的元数据字段。\
您可以将同一[!DNL Workfront]字段映射到各种[!DNL Workfront DAM]字段，但不能对多个[!DNL Workfront]字段使用同一[!DNL Workfront DAM]字段。

如果您必须配置多个[!DNL Workfront]字段以导出到一个[!DNL Workfront DAM]字段，请先在[!DNL Workfront]中创建计算自定义字段以显示对象的所有单个自定义字段。 然后，将计算的[!DNL Workfront]字段映射到一个[!DNL Workfront DAM]字段。\
有关计算自定义字段的详细信息，请参阅[将计算字段添加到表单](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/add-a-calculated-field.md)。

该映射会影响任何用户从[!DNL Workfront]上传到[!UICONTROL Workfront] DAM的所有文档。

作为[!DNL Workfront]管理员，您必须在Workfront中启用[!DNL Workfront DAM]，然后才能映射元数据映射过程的字段。

要将[!DNL Workfront]配置为将元数据发送到[!DNL Workfront DAM]，请执行以下操作：

{{step-1-to-setup}}

1. 单击&#x200B;**[!UICONTROL 文档]** > **[!UICONTROL 元数据映射]**。

1. 在用于映射的&#x200B;**[!UICONTROL Select Source字段]**&#x200B;字段中，开始键入要映射到[!DNL Workfront DAM]的Workfront字段的名称，然后在列表中看到该字段时将其选定。
1. 在映射的&#x200B;**[!UICONTROL Select目标字段]**&#x200B;中，选择要使用选定[!DNL Workfront]字段中的信息填充的[!DNL Workfront DAM]字段。

   >[!NOTE]
   >
   > 有权发送给[!DNL Workfront DAM]的用户在将其元数据上传到[!DNL Workfront DAM]时，会使用映射到此处的[!DNL Workfront]字段更新其元数据。

1. 单击&#x200B;**[!UICONTROL 添加映射]**。

1. 继续添加更多[!UICONTROL Workfront]字段和相应的[!DNL Workfront DAM]字段。

### 删除映射字段

{{step-1-to-setup}}

1. 展开&#x200B;**[!UICONTROL 文档]**，然后单击&#x200B;**[!UICONTROL 元数据映射]**。

1. 在字段列表中，选择要从元数据映射中删除的任何字段。
1. 单击&#x200B;**[!UICONTROL 删除]**。

   这些字段将从元数据映射中删除，并且其中包含的信息不会随上载的文档一起传输到[!DNL Workfront DAM]。


## 限制

### Google Drive集成

* 将链接的文件夹添加到Workfront时，不再自动添加该文件夹中的文件。
  * 您可以将Google文件夹添加到Workfront而不包含这些文件，然后将单个文件添加到Workfront。 这些文件将自动添加到Workfront的Google文件夹中。
    或
  * 您可以在Workfront中创建“文档”文件夹，然后选择Google文件夹中的所有文件并将其添加到Workfront文件夹。


* Google Drive文档集成支持从Google Drive的“我的驱动器”区域添加文件。 无法从共享驱动器添加文件夹或映像。 了解有关[Google共享驱动器](https://support.google.com/a/users/answer/7212025?hl=en)的更多信息。
