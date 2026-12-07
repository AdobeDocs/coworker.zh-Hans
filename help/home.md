---
title: Adobe CX Enterprise Coworker概述
description: 了解Adobe CX Enterprise Coworker，它是一个AI支持的团队成员，可自动执行整个组织的客户体验和营销工作流。
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
source-git-commit: 0400523f673d561b8c30d90ada92b0fc03765f37
workflow-type: tm+mt
source-wordcount: '1374'
ht-degree: 16%
---
# CX Enterprise Coworker概述 {#overview}

[!DNL Coworker]是一个由AI提供支持的团队成员，可重新想象组织、团队和个人的工作性质。 它自动化了客户体验和营销工作流程，使组织能够专注于实现业务目标和改善成果，而不是协调任务。 作为代理引擎， Co-worker采用了一种创新的方法来实现业务流程自动化。 它通过将企业上下文、数据、智能、协作和执行代理技能结合在一起，并内置治理和人为监督，提高了AI模型的性能和准确性。

Co-worker专为运行复杂、跨职能客户体验工作流的组织而构建。 它将同事聊天和同事项目结合到一起，使从业人员能够在同事体验中从单个任务移动到完整的多团队工作流。 治理、批准和人力监督从一开始就集成在一起。 了解有关[Adobe for Business](https://business.adobe.com/cn/products/cx-enterprise-coworker.html)的更多信息。

<div id="recs-overview-body-1"></div>

## 构建基块 {#building-blocks}

除另有注明外，同事聊天和同事项目共享以下构建基块。 即将推出同事项目。

* **企业工具：**&#x200B;通过不断循环的推理、技能选择、执行和验证（包括错误恢复和并行执行），将您的目标变为已完成的工作。
* **技能：**&#x200B;使用纯Markdown中的可重用行动手册执行常见客户体验任务。
* **MCP连接器：**&#x200B;使用内置连接器或您自己的连接器，通过可控访问跨Adobe和外部系统操作。
* **治理：**&#x200B;通过审批关卡、从Adobe组织继承的权限、运行操作前的检查以及审核跟踪保持控制。
* **内存：**&#x200B;明确保存受支持的专业首选项和工作默认值，然后在对话间相关时自动应用它们。
* **Collaboration（仅限同事项目）：**&#x200B;将每个利益相关者都放在一个项目线程中，将审阅、审批和代理输出连接到从简报到启动的工作中。

## 选择体验

您定义了一个目标，然后由同事工作并执行这些步骤。 选择适合您团队工作方式的体验。

| 体验 | 使用它可以 | 可用性 |
| --- | --- | --- |
| [同事[!UICONTROL 聊天]](./chat/overview.md) | 用自然语言跨多个Adobe应用程序询问见解、内容和操作。 | 通过您的Adobe客户团队授予许可。 请参阅[检查可用性](#chat-availability)。 |
| 团队的[同事](./coworker-for-teams/overview.md) | 作为一支灵活的小型营销团队，从营销活动目标转向协调执行。 | 免费试用至2026年12月31日。 仅限北美。 |
| [同事项目](/help/projects/overview.md) | 跨团队协调工作流，共享进度、批准和治理。 | 可用性有限。 有关未来可用性的信息，请联系您的Adobe客户代表。 |

## 同事聊天

同事聊天是一种用于完成客户体验工作的对话界面。 Co-worker Chat会以简单的语言描述您需要的内容，从而规划工作，在您的Adobe和联网系统中运行，并返回结果以供您审批。 有关详细信息，请参阅[同事聊天概述](./chat/overview.md)。

### 检查可用性 {#chat-availability}

现在在以下应用程序中提供了同事聊天：

* Real-Time CDP
* Adobe Journey Optimizer
* Adobe Campaign v8
* Customer Journey Analytics
* Adobe Analytics
* Adobe Target
* AEM
* Workfront
* Marketo Engage

Real-Time CDP、Adobe Journey Optimizer和Customer Journey Analytics的B2B版本即将推出。

有关应用程序提供的沉浸式体验和产品内体验，请参阅[开始使用同事聊天](./chat/ui-guide.md#availability)。 有关兼容应用程序的完整列表，请参阅[兼容的CX Enterprise应用程序](./chat/overview.md#compatible-cx-enterprise-applications)。

### 启用同事聊天

要启用同事聊天，您的组织需要访问Adobe CX Enterprise Coworker。 启用通常涉及以下内容：

* **许可：**&#x200B;请联系您的Adobe客户代表或销售团队，以确认您拥有正确的许可证和权利。
* **入门：** Adobe的企业支持或专业服务团队为您的环境配置同事，设置与Adobe应用程序的集成，并定义治理和审批工作流。
* **访问：**&#x200B;在[Admin Console](https://experienceleague.adobe.com/zh-hans/docs/core-services/interface/administration/admin-console)中为您的团队分配角色并分配对同事功能的访问权限。

启用同事后，请参阅[开始使用同事聊天](./chat/ui-guide.md)以打开同事聊天，发送您的第一条消息并查看响应。

### 自定义同事聊天

根据团队的工作方式定制同事聊天。 从[自定义概述](./customizations/overview.md)开始，或直接转到以下主题之一：

* [技能](./customizations/skills/what-are-skills.md)
* [集成](./customizations/integrations/understanding-integrations-in-coworker.md)
* [插件](./customizations/plugins/what-are-plugins.md)
* [记忆](./customizations/memory/what-is-memory.md)

若要将同事聊天连接到外部工具或服务，请将其添加为&#x200B;**[!UICONTROL 自定义项]** > **[!UICONTROL 用户]** > **[!UICONTROL 集成]**&#x200B;下的服务器。 有关每个字段的步骤和说明，请参阅[连接服务器](./chat/ui-guide.md#server)。

## 团队同事

Co-worker for Teams是一款独立的应用程序，适用于希望快速站起来运行营销活动的小型、敏捷营销团队。 它不是其他CX Enterprise应用程序的一部分。 该版本提供免费试用，直至2026年12月31日，仅在北美提供。 有关访问步骤，请参阅[如何访问](./coworker-for-teams/overview.md#how-to-access)。

团队的同事包括[Marketo Engage](./coworker-for-teams/connectors/marketo.md)和[HubSpot](./coworker-for-teams/connectors/hubspot.md)的连接器。

要开始配置，请参阅以下文章：

* [团队同事概述](./coworker-for-teams/overview.md)
* [创建电子邮件营销活动](./coworker-for-teams/create-an-email-campaign.md)
* [用例](./coworker-for-teams/use-cases.md)
* [提示最佳实践](./coworker-for-teams/prompting-best-practices.md)

## 了解详情

观看视频并参加实时讲座，以培养您的同事技能。

### 观看同事聊天视频

观看这些播放列表，了解同事聊天的基础知识以及如何通过技能、集成、插件和内存对其进行自定义。

<!--
CARDS
* https://experienceleague.adobe.com/zh-hans/playlists/coworker-get-started-with-chat
   {title = Get started with CX Enterprise Coworker Chat}
   {description = Learn the value of CX Enterprise Coworker Chat and start executing use cases.}
   {cta = Watch}
   {image = https://video.tv.adobe.com/v/3498575?captions=chi_hans&format=jpeg}    
*  https://experienceleague.adobe.com/zh-hans/playlists/coworker-customize-chat
    {title = Customize CX Enterprise Coworker Chat}
    {description = Learn how Coworker can be customized with reusable skills, enterprise integrations, plugins, and memory to deliver context-aware, personalized, and business-specific AI experiences that fits how your team works.}
    {cta = Watch}
    {image = https://video.tv.adobe.com/v/3502340?captions=chi_hans&format=jpeg}
-->
<!-- START CARDS HTML - DO NOT MODIFY BY HAND -->
<div class="columns">
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Get started with CX Enterprise Coworker Chat">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/zh-hans/playlists/coworker-get-started-with-chat" title="CX Enterprise Coworker Chat入门" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://video.tv.adobe.com/v/3498575?captions=chi_hans&format=jpeg" alt="CX Enterprise Coworker Chat入门"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/zh-hans/playlists/coworker-get-started-with-chat" target="_blank" rel="referrer" title="CX Enterprise Coworker Chat入门">开始使用CX Enterprise Coworker Chat</a>
                    </p>
                    <p class="is-size-6">了解CX Enterprise Coworker Chat的价值并开始执行用例。</p>
                </div>
                <a href="https://experienceleague.adobe.com/zh-hans/playlists/coworker-get-started-with-chat" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">观看</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Customize CX Enterprise Coworker Chat">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/zh-hans/playlists/coworker-customize-chat" title="自定义CX Enterprise Coworker Chat" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://video.tv.adobe.com/v/3502340?captions=chi_hans&format=jpeg" alt="自定义CX Enterprise Coworker Chat"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/zh-hans/playlists/coworker-customize-chat" target="_blank" rel="referrer" title="自定义CX Enterprise Coworker Chat">自定义CX Enterprise Coworker Chat</a>
                    </p>
                    <p class="is-size-6">了解如何使用可重用技能、企业集成、插件和内存自定义同事，以提供适合您团队工作方式的上下文感知、个性化和特定于业务的AI体验。</p>
                </div>
                <a href="https://experienceleague.adobe.com/zh-hans/playlists/coworker-customize-chat" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">观看</span>
                </a>
            </div>
        </div>
    </div>
</div>
<!-- END CARDS HTML - DO NOT MODIFY BY HAND -->


<div id="recs-overview-body-2"></div>
<div id="recs-overview-body-3"></div>
<div id="recs-overview-body-4"></div>
<div id="recs-overview-body-5"></div>
<div id="recs-overview-body-6"></div>

### 加入Experience League LIVE

观看“同事解锁”系列的按需视频，了解组织如何使用同事简化客户体验工作。 每个会议都包括关于加速工作流、寻找见解和自动化任务的实用用例、实时演示和专家指导。

<!--
CARDS
* https://experienceleague.adobe.com/zh-hans/on-demand-events/exl-live-episode-09-24-26
  {title = Transforming CX Workflows with Adobe CX Enterprise Coworker}
  {description = Explore real-world use cases that demonstrate how organizations can put Coworker to work to uncover insights, create audiences, optimize journeys, and deliver customer experiences faster and more efficiently.}
  {cta = Watch}
*  https://experienceleague.adobe.com/zh-hans/on-demand-events/exl-live-episode-10-08-26
  {title = Audience and Journey B2C capabilities in Coworker}
  {description = See how Coworker can execute end-to-end workflows for customer experience orchestration, increasing productivity and simplifying otherwise technical or complex tasks.}
  {cta = Watch}
-->
<!-- START CARDS HTML - DO NOT MODIFY BY HAND -->
<div class="columns">
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Transforming CX Workflows with Adobe CX Enterprise Coworker">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/zh-hans/on-demand-events/exl-live-episode-09-24-26" title="用Adobe CX Enterprise Coworker转换CX工作流" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://video.tv.adobe.com/v/3503884/?format=jpeg&nocache=1791907736815" alt="用Adobe CX Enterprise Coworker转换CX工作流"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/zh-hans/on-demand-events/exl-live-episode-09-24-26" target="_blank" rel="referrer" title="用Adobe CX Enterprise Coworker转换CX工作流">使用Adobe CX Enterprise Coworker转换CX工作流</a>
                    </p>
                    <p class="is-size-6">探索真实用例，这些用例演示组织如何让同事努力发掘见解、创建受众、优化历程以及更快、更高效地提供客户体验。</p>
                </div>
                <a href="https://experienceleague.adobe.com/zh-hans/on-demand-events/exl-live-episode-09-24-26" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">观看</span>
                </a>
            </div>
        </div>
    </div>
    <div class="column is-half-tablet is-half-desktop is-one-third-widescreen" aria-label="Audience and Journey B2C capabilities in Coworker">
        <div class="card" style="height: 100%; display: flex; flex-direction: column; height: 100%;">
            <div class="card-image">
                <figure class="image x-is-16by9">
                    <a href="https://experienceleague.adobe.com/zh-hans/on-demand-events/exl-live-episode-10-08-26" title="Co-worker中的受众和历程B2C功能" target="_blank" rel="referrer">
                        <img class="is-bordered-r-small" src="https://video.tv.adobe.com/v/3504278/?format=jpeg&nocache=1791907736813" alt="Co-worker中的受众和历程B2C功能"
                             style="width: 100%; aspect-ratio: 16 / 9; object-fit: cover; overflow: hidden; display: block; margin: auto;">
                    </a>
                </figure>
            </div>
            <div class="card-content is-padded-small" style="display: flex; flex-direction: column; flex-grow: 1; justify-content: space-between;">
                <div class="top-card-content">
                    <p class="headline is-size-6 has-text-weight-bold">
                        <a href="https://experienceleague.adobe.com/zh-hans/on-demand-events/exl-live-episode-10-08-26" target="_blank" rel="referrer" title="Co-worker中的受众和历程B2C功能">同事中的受众和历程B2C功能</a>
                    </p>
                    <p class="is-size-6">了解同事如何执行端到端工作流程以实现客户体验编排，从而提高生产效率并简化其他技术性或复杂的任务。</p>
                </div>
                <a href="https://experienceleague.adobe.com/zh-hans/on-demand-events/exl-live-episode-10-08-26" target="_blank" rel="referrer" class="spectrum-Button spectrum-Button--outline spectrum-Button--primary spectrum-Button--sizeM" style="align-self: flex-start; margin-top: 1rem;">
                    <span class="spectrum-Button-label has-no-wrap has-text-weight-bold">观看</span>
                </a>
            </div>
        </div>
    </div>
</div>
<!-- END CARDS HTML - DO NOT MODIFY BY HAND -->

## AI平台

使用[!DNL Adobe CX Enterprise Coworker for AI Platforms]获取AI工具中的营销见解。

* [适用于AI平台的Adobe CX Enterprise Coworker](/help/ai-platforms.md)
