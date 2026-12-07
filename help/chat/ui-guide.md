---
description: 了解如何打开同事聊天、设置组织和沙盒、发送第一条消息以及自定义技能、集成服务器和内存。
title: 同事聊天入门
jira: KT-22106
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
source-git-commit: 9efe06fee621cfb7c86ba6c05a12ba40803671b7
workflow-type: tm+mt
source-wordcount: '2123'
ht-degree: 3%
---
# 同事聊天入门 {#ui-guide}

同事聊天功能允许您以简单的语言询问所需的内容，从而使用Adobe CX Enterprise数据和工具。 使用此页面打开“同事聊天”，发送您的第一条消息，并设置您的工作方式。

## 可用性

[!DNL Coworker] [!UICONTROL 聊天]可用作沉浸式体验、全页工作区以及某些[!DNL CX Enterprise]应用程序中的产品内体验。

下表显示了每个体验的可用位置。

| CX Enterprise应用程序 | 沉浸式体验 | 产品内体验 |
|---|---|---|
| Real-Time CDP | 现在可用 | 即将推出 |
| Adobe Journey Optimizer | 现在可用 | 即将推出 |
| Adobe Journey Optimizer B2B Edition | 现在可用 | 即将推出 |
| Adobe Campaign v8 | 现在可用 | 现在可用 |
| Customer Journey Analytics | 现在可用 | 现在可用 |
| Customer Journey Analytics B2B edition | 现在可用 | 现在可用 |
| Content Analytics | 现在可用 | 现在可用 |
| Marketing Campaign Analytics | 现在可用 | 即将推出 |
| Adobe Analytics | 现在可用 | 即将推出 |
| Workfront | 现在可用 | 现在可用 |
| 目标 | 现在可用 | 现在可用 |
| AEM | 现在可用 | 现在可用 |
| Marketo Engage | 现在可用 | 即将推出 |
| Marketo Optimizer | 现在可用 | 现在可用 |

## 登录到[!DNL Coworker] {#sign-in}

使用您的Adobe凭据登录到[!DNL Coworker]。

1. 使用您的Adobe ID [登录](https://experienceleague.adobe.com/zh-hans/docs/core-services/interface/experience-cloud#sign-in-to-cx-enterprise)到CX Enterprise。

   登录后，您可以从[!DNL CX Enterprise]应用程序菜单或使用直接链接打开[!DNL Coworker]：

   * 从[!DNL CX Enterprise]中，单击应用程序选择器菜单![产品菜单图标](./assets/apps-icon.png)，然后单击&#x200B;**[!DNL Coworker]**。

   * 若要使用直接链接，请转到[https://experience.adobe.com/#/coworker](https://experience.adobe.com/#/coworker)。

1. 若要开始聊天，请单击导航边栏中的&#x200B;**[!UICONTROL 新建聊天]**。

## 了解同事聊天的基础知识

>[!VIDEO](https://video.tv.adobe.com/v/3498575?captions=chi_hans&learn=on)

## 指定您的同事首选项 {#preferences}

在界面的左下角，您可以指定选项和首选项，以确定聊天对话可以联系的数据、技能和连接工具。

![组织](./assets/get-started-organizations.png)

| 设置/选项 | 使用它可以 |
| --- | --- |
| 帐户名称和电子邮件 | 确认用于登录的Adobe帐户。 |
| **[!UICONTROL 通知]** （铃铛图标） | 查看您的[通知](https://experienceleague.adobe.com/zh-hans/docs/core-services/interface/features/account-preferences#subscribe-to-notifications-in-experience-cloud)。 |
| **[!UICONTROL 主题]** | 在浅色和深色主题之间切换。 |
| **[!UICONTROL 应用设置]** | 查看帐户详细信息和工作区设置。 |
| **[!UICONTROL 首选项]** | 打开您的帐户[首选项](https://experienceleague.adobe.com/zh-hans/docs/core-services/interface/features/account-preferences)。 箭头指示页面在Co-worker外部打开。 |
| **[!UICONTROL 组织]** | 选择要使用的IMS [组织](https://experienceleague.adobe.com/zh-hans/docs/core-services/interface/administration/organizations)。 菜单显示当前组织，复选标记标识列表中选定的组织。 |
| **[!UICONTROL 沙盒]** | 选择要使用的Experience Platform [沙盒](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/sandbox/home)。 菜单显示当前沙盒及其类型，例如&#x200B;**Prod**。 |
| **[!UICONTROL CX应用程序]** | 转到与您的帐户连接的其他CX Enterprise应用程序。 |
| **[!UICONTROL 注销]** | 注销您的Adobe帐户。 |

## 了解同事功能 {#interface-features}

同事有两个主要区域：左侧导航边栏和填充屏幕其余部分的聊天窗口。 要折叠导航边栏以使其仅显示图标，请单击产品名称旁边的折叠图标。

* 导航边栏：

  ![同事左侧导航](./assets/get-started-left-navigation.png)

* 聊天窗口（此处显示，并打开&#x200B;**[!UICONTROL 聊天]**&#x200B;页面）：

  ![同事聊天](./assets/get-started-canvas.png)

从导航边栏中，您可以通过以下功能与同事聊天并返回最近的工作：

| 选项 | 使用它可以 |
| --- | --- |
| **[!UICONTROL 新聊天]** | 开始对话。 [!UICONTROL 同事聊天]将您当前的聊天保存到您的历史记录。 |
| **[!UICONTROL 主页]** | 返回问候语、输入框和建议的提示。 |
| **[!UICONTROL 聊天]** | 搜索、固定、存档或删除过去的对话。 |
| **[!UICONTROL 项目]** | 打开“同事聊天”在对话中创建的工件。 |
| **[!UICONTROL 体验上下文]** | 将同事连接到您现有的Adobe应用程序（如Marketo Engage）和其他企业系统，以便他们能够访问所有相关的客户和帐户数据并对其进行推理。 |
| **[!UICONTROL 自定义项]** | 管理技能、集成、市场、插件和内存。 |
| **[!UICONTROL 最近访问]** | 打开您的最新对话。 单击&#x200B;**[!UICONTROL 查看全部]**&#x200B;以打开“聊天”页面。 |
| **[!UICONTROL 已固定]** | 打开你主演的对话。 单击&#x200B;**[!UICONTROL 查看全部]**&#x200B;可在“聊天”页面上查看它们。 |

## 向 Coworker 询问任何问题 {#message}

在同事主页上，您可以根据同事聊天在沙盒中可以执行的操作，键入问题或选择建议的提示。

要向同事提问：

1. [打开同事](#sign-in)。
1. 执行以下操作之一：

   * 在&#x200B;**[!UICONTROL 下给您]**&#x200B;建议的Select提示。 Co-worker Chat将其添加到输入框中，您可以在其中编辑它。
   * 在&#x200B;**[!UICONTROL 向同事询问任何内容]**&#x200B;框中输入您自己的请求。

1. （可选）添加上下文，选择同事聊天如何响应或听写您的消息。 请参阅[添加上下文并选择响应样式](#input-options)。
1. 单击&#x200B;**[!UICONTROL 发送]**。

>[!TIP]
>
>建议的提示将显示同事聊天支持的任务类型，例如在沙盒之间移动架构、在历程中发现异常以及验证数据集。

若要将Co-worker Chat指向沙盒中的特定对象，请在输入框中键入&#x200B;**+**，然后单击架构、历程、数据集或其他对象。 这叫做实体提及。 它会告诉同事聊天确切地说您指的是哪个对象。

## 添加上下文并选择响应样式 {#input-options}

输入框下方的工具栏控制您附加的内容、“同事聊天”处理任务的方式以及您看到的任务的工作量。

| 控件 | 使用它可以 |
| --- | --- |
| **[!UICONTROL +]**（附加） | 向消息中添加文件或沙盒对象。 |
| **[!UICONTROL 计划模式]** | 在同事聊天采取行动之前，查看分步计划。 |
| **[!UICONTROL 成绩单视图]**（标记为当前视图，如&#x200B;**[!UICONTROL Normal]**） | 选择您看到的“同事聊天”活动量。 |
| **[!UICONTROL 麦克风]** | 听写您的留言。 再次单击以停止录制。 |
| **[!UICONTROL 发送]**（箭头图标） | 发送您的消息。 在输入消息之前，控件不可用。 Co-worker Chat响应时，此控件将变为&#x200B;**[!UICONTROL Stop]**，从而中断响应。 |

### 附加文件或对象

当同事聊天需要更多信息来完成工作时，附加文件或对象。

1. 在输入框中单击&#x200B;**[!UICONTROL +]**。
1. 单击下列选项之一：

   * **[!UICONTROL 附加文件]**：上载一个供同事聊天阅读和参考的文件。
   * **[!UICONTROL 添加数据或对象]**：引用沙盒中的对象，如数据集或架构，因此Co-worker Chat对您的实时数据有效。

### 在同事聊天采取行动之前查看计划 {#plan-mode}

对于更改数据的复杂任务或任务，请使用“计划”模式。 当“计划”模式打开时，“同事聊天”会提出计划并等待您的批准，然后才执行计划。 当“计划”模式关闭时，“同事聊天”会立即开始工作。

1. 单击输入工具栏中的&#x200B;**[!UICONTROL 计划模式]**&#x200B;以将其打开。
1. 发送您的消息。
1. 审查计划并批准它以继续。

### 选择成绩单视图

成绩单视图控制了Co-worker Chat的推理和工具活动在对话中的显示量。

1. 在输入工具栏中，单击成绩单视图控件。 它显示当前视图，如&#x200B;**[!UICONTROL 普通]**。
1. 单击视图：

   | 查看 | 您所看到的内容 |
   | --- | --- |
   | **[!UICONTROL 正常]** | 关键思维步骤和工具活动的摘要。 |
   | **[!UICONTROL 焦点]** | 大部分是答案。 同事聊天会隐藏大多数中间步骤。 |
   | **[!UICONTROL 详细]** | 每个思考步骤、技能载入、文件读取和查询。 |

## 查看响应

Chat同事会实时显示其工作，然后返回答案。 响应可能包括其推理、所用工具的记录、工件和摘要。

![包含响应和输入框的对话](./assets/get-started-message.png)

当响应较长时，单击响应上显示的箭头可跳到结尾。 “同事聊天”在输入框下方显示以下通知：“响应是使用AI生成的，可能不准确。 在使用之前请检查。” 在响应之前，请查看响应。

### 关注活动

在“同事聊天”工作期间，您可以关注并验证其功能。 在&#x200B;**[!UICONTROL 普通]**&#x200B;视图中，其活动的一行摘要显示在答案上方，例如“已加载3个技能，读取1个文件和2个其他步骤”。 单击摘要可将其展开，而展开任意条目可查看更多详细信息。 这些条目包括：

* **考虑对象**：包含同事聊天推理的可折叠块以及所用时间。
* **已加载的技能**：用于任务的专用功能同事聊天。
* **读取文件**&#x200B;和&#x200B;**已运行1个查询**： Co-worker Chat读取的文件和已运行的查询，以及每个查询所用的时间。

>[!TIP]
>
>将&#x200B;**[!UICONTROL 成绩单视图]**&#x200B;设置为&#x200B;**[!UICONTROL 详细]**&#x200B;以查看每个步骤，或设置为&#x200B;**[!UICONTROL 集中]**&#x200B;以隐藏每个步骤。

### 使用工件

“同事聊天”将结果（如受众表）显示为响应中的工件卡。 您可以从表工件的信息卡中以CSV文件格式下载表工件。 如果响应包含多个项目，请使用&#x200B;**[!UICONTROL Previous]**&#x200B;和&#x200B;**[!UICONTROL Next]**&#x200B;在它们之间移动。

### 使用摘要

在工件下方，同事聊天将说明结果的含义，突出显示重要调查结果，并建议后续操作。 使用这些建议继续对话。

### 评级和复制响应

每个响应都包含可用于提供反馈或重用内容的控件。

* 单击&#x200B;**[!UICONTROL 向上缩略图]**&#x200B;或&#x200B;**[!UICONTROL 向下缩略图]**&#x200B;对响应进行评级。 您的评级有助于改进未来的答案。
* 单击&#x200B;**[!UICONTROL 复制]**，然后选择&#x200B;**[!UICONTROL 复制为Markdown]**&#x200B;以保留格式，或者选择&#x200B;**[!UICONTROL 复制为纯文本]**&#x200B;以将其删除。

## 管理您的聊天

您的聊天历史记录会保留过去的对话，以便您能够返回这些对话。 单击导航边栏中的&#x200B;**[!UICONTROL 聊天]**&#x200B;以将其打开。 对话按日期分组，每一行显示标题和轮次数。

在“聊天”页面上，您可以：

* 在&#x200B;**[!UICONTROL 按标题搜索]**&#x200B;中输入名称以查找对话。
* 单击&#x200B;**[!UICONTROL 显示固定]**&#x200B;以仅查看您收看的对话。
* 单击&#x200B;**[!UICONTROL 显示已存档的]**&#x200B;以查看已存档的对话。
* 单击&#x200B;**[!UICONTROL 新建聊天]**&#x200B;开始对话。

若要固定、重命名、存档或删除对话，请单击对话行上的行菜单(**[!UICONTROL ...]**)并选择选项。

## 自定义同事聊天

[!UICONTROL 自定义项]是您控制[!UICONTROL 同事聊天]功能的地方。 单击导航边栏中的&#x200B;**[!UICONTROL 自定义项]**，然后选择选项卡： **[!UICONTROL 技能]**、**[!UICONTROL 集成]**、**[!UICONTROL 市场]**、**[!UICONTROL 插件]**&#x200B;或&#x200B;**[!UICONTROL 内存]**。

### 添加和查看技能

技能是“同事聊天”在应用时自动使用的专用功能。 您也可以在聊天中键入&#x200B;**/**&#x200B;以自己开始一项技能。 “**[!UICONTROL 技能]**”选项卡列出了所有已安装的技能。

1. 在&#x200B;**[!UICONTROL 技能]**&#x200B;选项卡上，单击&#x200B;**[!UICONTROL 添加技能]**&#x200B;以从新来源安装技能。
1. 在&#x200B;**[!UICONTROL 搜索]**&#x200B;中输入名称以查找技能。
使用视图切换可在网格和列表布局之间切换。
1. Select是一种技能，用于查看Co-worker Chat使用插件时它所属的插件及其包含的文件。

1. （可选）单击&#x200B;**[!UICONTROL 查看SKILL.md]**&#x200B;阅读完整的技能定义，或单击&#x200B;**[!UICONTROL 删除Source]**&#x200B;卸载技能。

### 连接服务器 {#server}

Server A集成将同事聊天连接到外部工具和服务，例如Adobe Journey Optimizer、Adobe Campaign v8、Real-Time CDP、Target和Workfront。

1. 导航到&#x200B;**[!UICONTROL 自定义项]** > **[!UICONTROL 用户]** > **[!UICONTROL 集成]**

   ![服务器选项卡](./assets/get-started-customizations.png)

   **[!UICONTROL 集成]**&#x200B;选项卡列出了已连接的服务器和活动连接数。 每个信息卡都会显示服务器名称、其端点，以及描述其所提供内容的标记。

1. 在自定义项上，单击&#x200B;**[!UICONTROL 添加服务器]**。

   ![添加集成](./assets/get-started-add-integrations.png)

1. 填写以下字段和选项：

   * **[!UICONTROL 服务器名称]**（必需）：输入可在集成列表中标识该服务器的名称，例如`github`或`slack`。
   * **[!UICONTROL Source URL或命令]**（必需）：输入同事聊天连接的地址，例如`https://mcp.example.com/sse`。
   * **[!UICONTROL 连接类型]**： Select服务器用于与同事聊天通信的协议： **[!UICONTROL SSE]** （服务器发送的事件）或&#x200B;**[!UICONTROL HTTP]**。 默认值为&#x200B;**[!UICONTROL SSE]**。
   * **[!UICONTROL 工具超时（秒）]**：设置同事聊天在此服务器上等待工具响应的时间，然后停止请求。 默认值为60秒。
   * **[!UICONTROL 身份验证]**： Select Co-worker Chat如何向服务器证明其身份。 默认值为&#x200B;**[!UICONTROL 无]**，它不发送任何凭据。 如果服务器需要凭据，则使用Select作为另一种方法。
   * **[!UICONTROL 标头]**：单击&#x200B;**[!UICONTROL 添加标头]**&#x200B;将每个请求都发送到服务器时额外的HTTP标头（如API密钥）。 此选项是可选的。

1. 单击&#x200B;**[!UICONTROL 添加]**。

### 添加市场

Marketplace是插件的注册表，您可以从中浏览和安装。 在&#x200B;**[!UICONTROL 市场]**&#x200B;选项卡上，单击&#x200B;**[!UICONTROL 添加市场]**&#x200B;以注册一个新市场。 使用&#x200B;**[!UICONTROL 搜索]**&#x200B;或按组筛选以缩小列表范围。 状态为&#x200B;**就绪**&#x200B;的商城可供安装。

### 管理插件

插件将技能和服务器捆绑在一起，以便您能够一起安装和管理它们。 **[!UICONTROL 插件]**&#x200B;选项卡显示已安装的插件。

* 单击&#x200B;**[!UICONTROL 浏览市场]**&#x200B;以查找新插件。
* 按市场筛选，以查看每个插件的来源。
* 单击&#x200B;**[!UICONTROL 卸载]**&#x200B;可删除插件及其捆绑的所有内容。

### 管理内存

明确要求Co-worker Chat记住受支持的专业首选项和工作默认值。 在以后的对话中，同事会在相关时自动应用保存的首选项。

转到&#x200B;**[!UICONTROL 自定义设置]** > **[!UICONTROL 内存]**&#x200B;以查看已保存的内存、删除这些内存或在用户级别禁用内存。

要编辑偏好设置，请让同事聊天在聊天中更新它。

有关支持的示例和范围边界，请参阅[Co-worker中的内存](/help/customizations/memory/what-is-memory.md)。

<!-- Draft review: Source conversation inspection, category filters, and saved history controls remain unconfirmed. -->
