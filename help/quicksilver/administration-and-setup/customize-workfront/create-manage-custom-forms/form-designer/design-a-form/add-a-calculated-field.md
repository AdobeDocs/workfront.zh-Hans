---
title: 将计算字段添加到表单
user-type: administrator
product-area: system-administration
navigation-topic: create-and-manage-custom-forms
description: 您可以添加计算自定义字段，在自定义表单附加到对象时，该字段使用现有数据生成新数据。
author: Lisa
feature: System Setup and Administration, Custom Forms
role: Admin
exl-id: 407aae49-4bc3-4364-a794-7e170a57a6d3
TQID: 'https://experienceleague.adobe.com/MkpKnVckztNvRWKb2rSDUzt8fnJMWIGKG4sYUmuefig'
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
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: a4641e0761e653ccc6925b4511336386dfadad64
workflow-type: tm+mt
source-wordcount: '2841'
ht-degree: 1%
---
# 将计算字段添加到表单

{{preview-fast-release-general}}

<!-- Audited: 5/2025 -->

您可以添加计算自定义字段，在自定义表单附加到对象时，该字段使用现有数据生成新数据。

计算自定义字段可以包含：

* 对单个内置字段的简单引用。

  >[!INFO]
  >
  >**示例：**&#x200B;要计算项目和任务产生的收入，您可以创建一个计算自定义字段，该字段包含内置字段“实际收入”。 当有人将自定义表单附加到项目或任务时，项目或任务的收入显示在字段中。

* 引用一个或多个字段的表达式。 这些可以是自定义字段、其他计算的自定义字段和内置字段。

  >[!INFO]
  >
  >**示例：**&#x200B;要计算项目和任务产生的利润，您可以创建一个名为Profit的计算自定义字段，该字段包含从收入中减去成本的数学表达式。
  >
  >为此，您可以使用数学表达式SUB（减）以及内置的Workfront字段Actual Cost和Actual Revenue。
  >
  >在以下步骤中，您可以看到如何构建类似于此示例的表达式。

>[!NOTE]
>
>对直接字段的更改会自动触发计算字段值的更新。 （直接字段是Workfront API Explorer中可用的字段，或者是附加到对象的自定义表单中的自定义字段。） 对引用或公式的更改需要手动重新计算字段值。

<span class="preview">若要在多个自定义表单中重用表达式，可在计算中引用公式常量。 有关详细信息，请参阅[创建和使用公式常量](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/formula-constants.md).</span>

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

有关信息，请参阅Workfront文档中的[访问要求](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)。

+++

## 在自定义表单中重用现有的计算自定义字段

您可以在属于不同对象的自定义表单上使用相同的计算自定义字段。 例如，您可以使用为任务自定义表单上的项目自定义表单创建的“利润”计算字段。

使用现有的已计算自定义字段时，计算不会转移到新表单中。 您必须在新自定义表单的同一字段上再次添加计算。

在新表单上，您还可以对同一字段进行不同的计算。 将计算自定义字段的名称保持相同可确保命名惯例的一致性和连贯性。

>[!IMPORTANT]
>
>更改计算表达式可能导致对象上的字段值过时。 要确保始终在这些字段中查看最新计算，请执行以下操作之一：
>
>* 在附加的自定义表单中保存已编辑数据的对象后，单击该对象主页上的&#x200B;**更多**&#x200B;图标![更多图标](assets/more-icon.png)，然后&#x200B;**重新计算自定义表达式**。
>* 批量编辑对象时，Select的&#x200B;**重新计算自定义表达式**&#x200B;选项。
>* 在自定义表单上编辑计算的自定义字段时，Select更新以前的计算选项。

要重用现有的计算自定义字段，请执行以下操作：

{{step-1-to-setup}}

1. 在左侧面板中，单击&#x200B;**自定义Forms**，然后单击&#x200B;**Forms**。

1. 单击&#x200B;**新建自定义表单**。

1. 在&#x200B;**新建自定义表单**&#x200B;对话框中，选择要将自定义表单附加到的对象类型，然后单击&#x200B;**继续**。
1. 单击屏幕左上角的&#x200B;**字段库**。

   ![字段库](assets/field-library.png)

1. 使用搜索框或展开&#x200B;**计算的**&#x200B;分区以找到所需的计算字段，然后将字段拖动到要在自定义表单中显示的位置。

1. （视情况而定）单击&#x200B;**检查冲突**&#x200B;以查看所有可能受更改此计算字段上的公式影响的对象。

   如果将包含相同计算字段的两个或多个表单附加到对象，则所有表单上的公式必须相同。 如果更改可能导致冲突，则不允许编辑公式。

1. （可选）重复上一步以添加任何其他字段。

   >[!NOTE]
   >
   >您最多可以在单个自定义表单上添加500个字段和小部件。 但是，当表单中存在超过100个时，可能会发生性能下降，具体取决于表单的复杂性。
   >
   >
   >复杂表单的示例包括带有层叠参数的表单、计算的自定义数据字段以及单个字段中的多个值选项。

1. 要保存更改，请单击&#x200B;**应用**，然后转到其他部分以继续构建表单。

   或

   单击&#x200B;**保存并关闭**。

## 添加新计算字段

>[!IMPORTANT]
>
>在创建新的计算自定义字段之前，请确定要包含的现有字段，以便您确保计算所需的数据存在于Workfront中。

{{step-1-to-setup}}

1. 在左侧面板中，单击&#x200B;**自定义Forms**，然后单击&#x200B;**Forms**。

1. 单击&#x200B;**新建自定义表单**。

1. 在&#x200B;**新建自定义表单**&#x200B;对话框中，选择要将自定义表单附加到的对象类型，然后单击&#x200B;**继续**。

1. 在屏幕左侧，找到&#x200B;**已计算**，并将其拖动到画布上的某个部分。

   ![将字段拖到节](assets/drag-field-to-section.png)

1. 在屏幕右侧，配置可用于要添加的自定义字段类型的选项：

   <table style="table-layout:auto"> 
    <col> 
    </col> 
    <col> 
    </col> 
    <tbody> 
     <tr> 
      <td role="rowheader">标签</td> 
      <td>为字段键入标签。 这是用户使用自定义表单时将看到的内容。 Workfront在报表中引用了自动填充的字段<b>API名称</b>。</td> 
     </tr> 
     <tr> 
      <td role="rowheader" id="instructions">说明</td> 
      <td> 默认情况下，您为该字段创建的公式存储在此处。 您可以添加文本以提供有关字段及其公式的附加信息。 这可以通过两种方式派上用场： 
       <ul> 
      <li><p>提醒我们这个公式是什么以及它如何运作的。 如果您打算在多个表单上使用此计算自定义字段，这会特别有用。</p> </li> 
      <li> <p>用户将鼠标悬停在该字段上时可以看到工具提示。 您可以在此处添加任何您希望他们在工具提示中看到的文本。</p> <p>如果您不希望他们在工具提示中查看公式（这可能会让他们感到困惑），您可以隐藏该公式。</li> 
       </ul> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">格式化</td> 
      <td> <p>您希望存储和显示字段结果的格式。</p> <p>如果该字段将用于数学计算，请始终使用<strong>数字</strong>或<strong>货币</strong>格式。 选择<strong>数字</strong>或<strong>货币</strong>时，系统会自动截断以0开头的数字。</p> 
      <p><b>重要信息</b>：在选择格式之前，请考虑新字段的正确格式。 保存自定义表单后无法编辑格式字段。 此外，选择错误的格式可能会影响报告和列表分组中的未来计算和汇总值。</p>
      <p><strong>注意</strong>：采用<strong>货币</strong>格式的计算字段不应包含引号。 （例如，使用800.00而不是“800.00”。） 由于货币类型的语言格式存在细微差异，使用引号可能会导致意外后果。</p></td>
     </tr>
     <tr>
      <td>标记为收藏</td>
      <td><span class="preview">Select此选项可让字段在列表和报表中构建筛选器、视图和分组时显示为建议字段，并显示在表单设计器中的字段库的顶部。</span></td>
     </tr>
     <tr>
      <td>活动</td>
      <td><p>此选项默认处于打开状态。<p><p>将字段设置为“不活动”时，该字段将从报表、筛选器和视图中排除，并且在自定义表单字段库中不再可用。</p></td>
     </tr>
     <tr>
      <td>自动权限</td>
      <td><p>启用此选项可允许财务权限自动来自公式中使用的字段。 权限定义显示在下面的“财务权限类型”字段中。</p><p>需要访问公式中的所有字段。 例如，如果计算字段使用两个字段，一个具有计费权限，另一个具有成本权限，则用户必须具有查看这两个字段的权限才能查看计算值。</p></td>
     </tr>
     <tr>
      <td>财务权限类型</td>
      <td><p>当自动权限字段关闭时，您可以选择用户查看或编辑此自定义字段之前必须具有的财务权限类型。 计算字段允许使用任何格式。 公式中使用的字段决定了此字段是否有效。 如果权限字段为空，则公式中的字段不支持财务权限。</p>
      <ul>
      <li><p><strong>不需要权限：</strong>所有用户都可以看到此字段</p></li>
      <li><p><strong>常规：</strong>用户必须具有编辑或查看常规财务的权限</p></li>
      <li><p><strong>帐单：</strong>用户必须具有编辑或查看记帐费率的权限</p></li>
      <li><p><strong>成本：</strong>用户必须具有编辑或查看成本费率的权限</p></li>
      </ul>
      <p>有关详细信息，请参阅<a href="/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/restrict-access-to-financial-data.md">限制对自定义字段中的财务数据的访问</a>。</p>
      </td>
     </tr>
    </tbody> 
   </table>

1. 在&#x200B;**计算**&#x200B;框中，开始生成计算：
   1. 单击&#x200B;**最大化**&#x200B;以打开计算编辑器并构建计算。
      计算通常以表达式开头，后跟括号，其中包含将自定义表单附加到对象时要引用的字段。

      每个字段都必须用大括号括起来。 当您开始键入字段名称时，系统会提供建议，您可以选择一个来将其插入到计算中。

      +++ **展开以查看计算自定义字段中所需的语法**

      每个字段都必须使用下面解释的语法，每个字段名称两侧都应使用大括号。 当您开始键入字段名称时，系统会提供建议，您可以选择一个来将其插入到计算中。 如果在计算中输入的数据不正确，则会出现警告消息，提醒您。 除非编辑计算以包含有效字段和有效计算表达式，否则无法保存表单。

      >[!NOTE]
      >
      >目前，系统仅在您开始键入您希望在自定义表单将附加到的对象上引用的字段名称时提出建议。 不建议使用父对象中的字段。

      **用大括号括住字段名称**

      * 如果您希望计算引用内置字段，则该字段的名称必须用大括号括起来。

        例如：`{actualRevenue}`

        字段名称区分大小写，且必须准确显示在计算中Workfront系统中的显示方式。

        导航到[Workfront API Explorer](https://developer.adobe.com/workfront/api-explorer/)，识别可用于计算的字段名称。

      * 如果您希望计算引用自定义字段，则该字段的名称必须用大括号括起来，并在括号内加上`DE:`。

        例如：`{DE:Profit}`

        系统列出了键入`DE:`时可以选择的所有自定义字段。

        * 如果您希望计算在自定义表单附加到对象时引用将从&#x200B;*parent*&#x200B;对象提取数据的字段，则必须在字段名称前面加上父对象的对象类型，并且必须用大括号括起来。

        例如，如果自定义表单配置为处理任务，并且您希望字段在表单附加到任务时计算父对象的实际收入，则需要将`Project`表示为该字段的对象类型：

        `{project}.{actualRevenue}`

        或者，如果是自定义字段：

        `{project}.{DE:profit}`

        **分隔带句点的项目**

        在计算自定义字段中引用相关对象时，必须使用句点分隔对象名称和属性。

        例如，在任务类型自定义表单中，要在计算自定义字段中显示“Portfolio所有者”的名称，应键入以下内容：

        `{project}.{porfolio}.{owner}`

        这将确定以下内容：从自定义表单（任务）的对象中，您可以访问与任务（项目）相关的下一个对象。 从那里，您可以访问项目（项目组合）的下一个相关对象，然后引用为项目组合对象（所有者）定义的字段

        用于引用自定义字段的&#x200B;**名称语法**

        在计算的自定义字段中引用其他自定义字段时，需要输入该字段在Workfront用户界面中显示的名称。

        例如，要在标记为执行发起人的自定义字段中引用所选选项，应键入以下内容：

        `{DE:Executive sponsor}`

        >[!NOTE]
        >
        >内部查找字段的语法与其他类型的字段的语法略有不同，因为您需要在末尾添加`:name`。
        >
        >例如，要在名为“执行发起人”的自定义内部查找字段中引用选定的选项，您需要键入：
        >
        >`{DE:Executive sponsor}.{name}`
        >
        >对于使用预输入字段的相同示例，您需要键入：
        >
        >`{DE:Executive sponsor:name}`


        **多对象自定义表单中计算的自定义字段**

        在多对象自定义表单中，所选对象类型必须与表单的计算自定义字段中引用的至少一个字段兼容。 与对象不兼容的字段在表单上将显示不适用。

        为确保计算字段显示所有对象类型的正确结果，必须使用`$$OBJCODE`为每个对象类型定义计算。

        >[!INFO]
        >
        >**示例：**
        >
        >在配置为处理项目、任务和问题的自定义表单中，您可以使用以下公式来显示对象类型：
        >
        >`IF($$OBJCODE="PROJ","This is a project",IF($$OBJCODE="TASK","This is a task","This is an issue"))`
        >
        >在项目上，该字段将显示“这是一个项目”；在任务上，该字段将显示“这是一个任务”；而在问题上，该字段将显示“这是一个问题”。


        >[!INFO]
        >
        >**示例：**&#x200B;尽管项目中没有“任务负责人：姓名”字段，但有一个内置的“所有者”字段（该字段会自动使用创建项目的人员的姓名填充，除非有人手动更改此名称）。
        >
        >因此，在您的自定义负责字段中，当自定义表单附加到项目时，您可以使用如下所示的`$$OBJCODE`来引用“所有者”字段，当表单附加到任务时，使用“分配给：姓名”字段：
        >
        >`IF($$OBJCODE="PROJ",{owner}.{name},{assignedTo}.{name})`

        有关`$$OBJCODE,`等变量的详细信息，请参阅[通配符筛选器变量概述](/help/quicksilver/reports-and-dashboards/reports/reporting-elements/understand-wildcard-filter-variables.md)。

        **计算自定义字段的自动更新**

        出现以下情况时，会自动重新计算对象中已计算的自定义字段：

        * 对象上的某些内容发生了变化，例如每日时间线计算。
        * 有人编辑对象上计算自定义字段引用的另一个字段。
        * 计算表达式为空，并且字段包含一个值 — 这会将值设置为null。

          >[!NOTE]
          >
          ><div>在附加到对象的自定义表单中，计算自定义字段中的日期和时间语句通过协调世界时(UTC)进行计算和保存，而不是通过为组织的实例和用户配置文件设置的时区配置进行计算和保存。 自定义表单中的计算根据每个用户的各个时区生成。</div>

        +++

   1. 单击大文本框，然后单击&#x200B;**表达式**&#x200B;和&#x200B;**字段**，它们可用于将其添加到计算中。

      展开&#x200B;**字段**&#x200B;下的对象名称以查看该对象的所有可用字段。 此列表限制为200项。 如果您知道字段名称，则可以搜索它。

      您也可以在大文本框中开始键入表达式或字段，然后在显示时将其选定。 每个项目都以“F”（表示字段）或“E”（表示表达式）显示。

      <span class="preview">若要插入可重复使用的表达式，请在&#x200B;**公式常量**&#x200B;节中选择公式常量。 有关详细信息，请参阅[创建和使用公式常量](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/formula-constants.md).</span>

      如果键入左圆括号，则会自动添加右圆括号。

      +++ **展开以查看有用的提示**

      >[!TIP]
      >
      >您可以执行以下任一操作以获得有关计算的帮助：
      > 
      >* 将鼠标悬停在计算中的表达式上，可查看说明和显示其使用方式的示例。 <!--and a **Learn More** link to more information in the article [Overview of calculated data expressions](/help/quicksilver/reports-and-dashboards/reports/calc-cstm-data-reports/calculated-data-expressions.md).-->
      >  ![表达式帮助文本](assets/hover-expression-help-text.png)
      >* 使用颜色编码标识已添加的组件。 表达式以蓝色显示，字段以绿色显示。
      >  字段表达式的![颜色](assets/colors-fields-expressions.png)
      >* 查找计算错误（红色下划线）。 您可以将鼠标悬停在突出显示的错误上以显示其原因的简短描述。
      >  ![错误帮助](assets/error-help.png)
      >* 在计算下面的区域中，预览现有Workfront对象的结果。
      >  ![预览计算](assets/preview-calc.png)
      >* 使用左侧显示的行号在长计算中引用表达式。

      +++

   1. 完成计算自定义字段的计算后，单击&#x200B;**最小化**。

   1. （可选）使用以下任意选项进一步配置计算出的自定义字段：

      <table style="table-layout:auto">
   <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">添加逻辑</td> 
      <td>可添加显示逻辑以确定是否根据用户在填写表单时在前面的多选字段（下拉列表、复选框或单选按钮）中所做的选择显示计算字段。 有关详细信息，请参阅<a href="/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md">将逻辑规则添加到自定义表单和字段</a>。 <p>仅当表单上计算的自定义字段前面至少有一个复选框、单选按钮或下拉字段时，此选项才可用。 </p> <p>跳过逻辑和其他逻辑类型对计算的自定义字段不可用。</p> <p><b>注意：</b>显示逻辑隐藏的自定义字段会保留其值，并且仍包含在诸如CONCAT之类的表达式中。</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">更新以前的计算</td> 
      <td>编辑现有的计算自定义字段时，可选择此选项，以在保存自定义表单时触发计算中的更新。 在保存自定义表单时，此操作只发生一次。 执行此操作后，选项会返回到其禁用状态。</td> 
     </tr> 
     <tr> 
      <td role="rowheader">在说明中显示公式</td> 
      <td>如果您希望填写自定义表单的用户在将鼠标悬停在该字段上时能够查看该字段的公式，请保持启用此选项。 有关详细信息，请参阅此表前面<a href="#instructions" class="MCXref xref">指令</a>的相关信息。</td> 
     </tr> 
    </tbody> 
   </table>

1. 要保存更改，请单击&#x200B;**应用**，然后转到其他部分以继续构建表单。

   或

   单击&#x200B;**保存并关闭**。
