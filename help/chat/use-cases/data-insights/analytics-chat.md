---
title: 通过同事聊天开始分析数据
description: 设置Adobe CX Enterprise Coworker Chat以分析Customer Journey Analytics或Adobe Analytics数据，然后按照某个示例查找客户流失情况。
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
source-git-commit: ecab23a3f926ad159a9f02e65e37b3cdcf8dcb23
workflow-type: tm+mt
source-wordcount: '2208'
ht-degree: 4%
---
# 开始使用同事聊天分析数据

设置Adobe CX Enterprise Coworker Chat以分析您的Customer Journey Analytics数据视图或Adobe Analytics报表包，然后遵循工作示例。 有关可以使用同事聊天执行的操作的概述，包括用例、技能和最佳实践，请参阅[使用同事聊天分析数据](/help/chat/use-cases/data-insights/analytics-overview.md)。 若要在Customer Journey Analytics Analysis Workspace的聊天面板中使用同事，请参阅Customer Journey Analytics指南中的[使用同事的产品内体验](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-workspace/coworker)。

在开始之前，请先了解同事聊天界面和自定义选项，然后确保同事已连接到Customer Journey Analytics或Adobe Analytics以及相关的数据视图或报表包。

## 开始之前

### 数据访问和权限

同事聊天从Customer Journey Analytics或Adobe Analytics继承权限。 您只能访问Analysis Workspace中可供您访问的数据视图、报表包、维度、量度和区段。

### 界面和配置选项

在使用“同事聊天”处理Customer Journey Analytics或Adobe Analytics数据之前，了解如何登录并管理以下功能的配置选项：

* 聊天输入
* 对话
* 市场
* 集成服务器
* 记忆
* 插件
* 技能
* 等等

有关详细信息，请参阅[同事聊天用户界面指南](/help/chat/ui-guide.md)。

## 验证Analytics集成

同事Chat通过集成连接到Customer Journey Analytics和Adobe Analytics。 在开始之前，请确保已连接产品的集成。

1. 在Co-worker中，在左边栏中选择&#x200B;[!UICONTROL **自定义**]。

1. 在&#x200B;[!UICONTROL **集成**]&#x200B;选项卡Select，然后确保已连接的服务器列表中有&#x200B;[!UICONTROL **cja-mcp**]&#x200B;和&#x200B;[!UICONTROL **aa-mcp**]。

   使用搜索字段可快速筛选可用集成的列表。

   ![自定义页面上的“集成”选项卡，已筛选以显示aa-mcp](assets/coworker-mcp-aa.png)

1. （视情况而定）如果未列出该集成，请选择&#x200B;[!UICONTROL **添加服务器**]&#x200B;以添加它。

   有关详细信息，请参阅入门指南中的[连接服务器](/help/chat/ui-guide.md#server)。

## 连接到正确的数据视图或报表包

数据视图是Customer Journey Analytics中的一个容器，可确定如何解释数据。 报表包是Adobe Analytics中的一个容器，用于保存从您的网站和应用程序中收集的数据。

您可能有权访问Customer Journey Analytics中的各种数据视图或Adobe Analytics中的报表包。 每个报表都可能包含不同的维度和量度，Co-worker在分析数据时可以使用这些维度和量度。

### 决定您要使用的数据视图或报表包

告诉同事您要回答的问题类型，并询问您有权访问哪些数据视图或报告包来提供该信息。 您还可以[将报表默认值保存在内存](#add-a-data-view-or-report-suite-preference-in-memory)中。

**您：**

>[!BEGINSHADEBOX]

我感兴趣的是了解客户在客户历程中的流失情况。 Customer Journey Analytics中我可以访问哪些数据视图，以便回答此问题？

>[!ENDSHADEBOX]

**同事聊天响应：**

>[!BEGINSHADEBOX]

您有权访问三个数据视图。 `Customer lifecycle`数据视图包含以下维度和量度，最适合回答您的问题。

>[!ENDSHADEBOX]

**您：**

>[!BEGINSHADEBOX]

很好，让我们使用该数据视图。

>[!ENDSHADEBOX]

**同事聊天响应：**

>[!BEGINSHADEBOX]

好的，我将使用`Customer lifecycle`数据视图来回答此聊天会话中未来的问题。

>[!ENDSHADEBOX]

### 保存报表默认值 {#add-a-data-view-or-report-suite-preference-in-memory}

明确要求Co-worker Chat记住您的默认数据视图或报表包。 例如，要求它记住您的默认数据视图为`Customer lifecycle`。

您还可以请求数据集、维度和过滤器的首选项。 Co-worker会评估每个请求的首选项是否有效。

当同事保存首选项时，在聊天中查看确认卡或通知。 在以后的对话中，同事会在相关时应用保存的默认值。

保存的首选项不会授予数据访问权限或定义量度。 有关支持的首选项和排除项，请参阅[Co-worker中的内存](/help/customizations/memory/what-is-memory.md)。

## 示例：查找客户流失的位置

您可以请求Co-worker Chat使用您的数据分析任何业务问题。

例如，作为营销经理、营销人员或增长负责人，您可能想要了解客户在哪里放弃了购买路径，为什么选择购买，以及可以采取哪些措施来推动更高转化率。

>[!NOTE]
>
>下图是虚构的retailer [!DNL TechPulse Electronics]的示例数据，用于显示对话的形状。

### 您可以询问的问题类型

您不需要知道“流失可视化”是什么，或者哪个量度属于哪个时间段。 相反，请用简单的语言描述您关心的结果：

* “在采购途中，我们在哪里失去了一些人？”
* “从产品到结账，我的完全转化funnel是什么？”
* “在购物车和购买之间，哪些营销渠道的泄露最多？”
* “在移动设备或台式机上放弃购物车的情况更糟糕吗？”
* “来自付费社交网站的人与来自电子邮件的人转化率是否不同？”

### 对话

#### &#x200B;1. 从业务问题开始

**您：**

>[!BEGINSHADEBOX]

在采购途中，我们在哪里失去了一些人？

>[!ENDSHADEBOX]

**同事聊天响应：**

请注意，Co-worker Chat会选择正确的可视化图表，对接触点进行排序，甚至添加建议的后续步骤。

>[!BEGINSHADEBOX]

![Funnel表，显示从会话到购买的每一步的会话计数、转化率和流失率](../../assets/coworker-funnel-response.png)

这是一个funnel问题 — 让我运行转化funnel，以查看购买路径上哪里出现了流失。

这是你失去人的地方：

| funnel步骤 | Count | 转换为下一个 | 流失 |
| --- | --- | --- | --- |
| Sessions | 137,476 | 45.0%查看产品 | 55%的访客没有浏览产品 |
| 产品查看次数 | 61,845 | 添加到购物车的55.0% | 45%浏览但未添加 |
| 购物车加货次数 | 34,045 | 购买16.4% | 83.6%放弃购物车 |
| 购买 | 5,582 | – | – |

**重要发现：要购买的购物车是您最大的漏洞**

28,463人将商品添加到购物车，但从未完成购买。 这是购物车到购买车的83.6%的流失率 — 迄今为止最大的故障点。

**这告诉您有关优先级的内容：**

| 优先级 | 问题 | 机会规模 |
| --- | --- | --- |
| #1 | 放弃购买（下降83.6%） | 28,463位买家失踪 |
| #2 | 会话到产品查看（55%从不浏览） | 75,631场未参与产品的会议 |
| #3 | 购物车产品查看（45%未添加） | 27,800个有兴趣但未提交 |

**建议的后续步骤：**

1. 按营销渠道划分购物车放弃率 — 某些渠道是否带来了意图较低的流量，这些流量会添加到购物车但从未购买？
1. 查看按设备类型划分的购物车放弃率 — 移动设备结账是否会造成摩擦导致转化率下降？
1. 确定哪些产品最容易被放弃 — 定价问题？ 送货惊喜？

**您想让我深入了解其中的哪些内容？** 渠道划分会直接告诉您哪些营销活动会带来“几乎买家”而不是实际买家。

>[!ENDSHADEBOX]

#### &#x200B;2. 钻到泄密处

**您：**

>[!BEGINSHADEBOX]

好，我们来按营销渠道细分

>[!ENDSHADEBOX]

**同事聊天响应：**

>[!BEGINSHADEBOX]

![Funnel表，显示按营销渠道细分的转化率和流失率](../../assets/coworker-funnel-response2.png)

有一个自定义&#x200B;**营销渠道**&#x200B;维度。 让我提取funnel，然后计算每个渠道的转化率，并识别每个渠道在哪里泄露。

**裁决：泄漏不是特定于渠道的**

这个发现很能说明问题。 以下是每个渠道的funnel细分：

| 渠道 | Sessions | 目标产品视图 | 购物车添加 | 要购买 | 总体转化 | 收入/会话 |
| --- | --- | --- | --- | --- | --- | --- |
| 付费搜索 | 43,958 | 45.1% | 54.6% | 16.6% | 4.09% | $499.58 |
| 自然搜索 | 31,492 | 44.9% | 54.9% | 16.9% | 4.17% | $494.76 |
| 直接 | 25,245 | 43.6% | 55.4% | 15.8% | 3.82% | $497.29 |
| 电子邮件地址 | 17,586 | 45.3% | 55.4% | 16.2% | 4.07% | $501.13 |
| 付费社交 | 12,684 | 45.4% | 55.7% | 16.0% | 4.03% | $512.17 |
| 显示 | 6,511 | 45.3% | 55.7% | 16.2% | 4.09% | $501.45 |

**关键技巧：**

1. 所有渠道的购物车到购买量下降一致是不良的(83-84%)。 这意味着，问题不在于流量质量 — 每个渠道都在以类似的速度将人们转化为购物车。 泄露的原因在于您的结账体验本身，而非营销。
1. 没有渠道在转化方面明显好或坏。 总转化率在3.8%和4.2%之间紧密地集群，每个会话的收入几乎相同（495美元至512美元）。
1. 在数量影响最大的地方：付费搜索以绝对值计算损失的人数最多（9,015个购物车放弃率），其次是有机搜索（6,449个损失率）。 这些是最大的美元价值机会，因为它们带来了最多的流量。

**这从战略上说明了什么**

营销渠道正在做他们的工作 — 它们都在让人们对它们感兴趣并以类似的速度增加购物车。 问题出在营销的下游：你的结账和支付流就是资金流失的地方。

**建议的下一个调查：**

1. 按产品类别细分移动购物车放弃率 — 对于高价商品是否更糟糕（表明存在移动支付信任问题）？
1. 看看哪些营销渠道带来的移动流量最多 — 您是否在花付费媒体资金将人们送入一个支离破碎的移动funnel中？
1. 检查是否存在页面或网站区域信号 — 我们能否看到移动设备用户在放弃前最后点击的结账页面？

**您下一步要探索哪个角度？**

>[!ENDSHADEBOX]

#### &#x200B;3. 继续调查

**您：**

>[!BEGINSHADEBOX]

有意思。 让我们尝试按设备类型划分。

>[!ENDSHADEBOX]

**同事聊天响应：**

>[!BEGINSHADEBOX]

![显示按设备类型划分的转化率和流失率的Funnel表](../../assets/coworker-funnel-response3.png)

**找到它：移动签出已中断**

在结账之前，各个设备中的funnel都是相同的 — 随后，移动设备会跌落悬崖：

| 设备 | Sessions | 目标产品视图 | 购物车添加 | 要购买 | 总体转化 |
| --- | --- | --- | --- | --- | --- |
| 桌面 | 70,172 | 44.9% | 54.8% | 23.2% | 5.70% |
| 平板电脑 | 13,855 | 44.7% | 55.6% | 14.3% | 3.56% |
| 移动 | 53,449 | 44.9% | 55.3% | 8.1% | 2.02% |

**确凿证据**

| 量度 | 桌面 | 移动 | 间隙 |
| --- | --- | --- | --- |
| 购物车到购买率 | 23.2% | 8.1% | 15个百分点 |
| 手机是 | — | 差2.8倍 | — |
| 弃用的购物车 | 13,274 | 12,178 | 绝对体积几乎相同 |

在移动设备上浏览和添加到购物车体验都很好（相同的浏览率约为45%，添加到购物车的率约为55%）。 人们也同样感兴趣和参与。 但是，移动设备结账流程中的某些内容正在阻止转化。

**收入机会**

如果移动结帐的转化率与台式机的转化率相同，您将额外获得约1,991次购买 — 通过修复一次体验，总购买量增加了35%。

**可能发生的情况**

数据模式（同等参与度、灾难性结账下降）是以下方面的经典信号：

* 小屏幕上的付款表单摩擦（自动填写问题、表单布局）
* 结账时出现意外成本（运费、税费）导致贴纸震动
* 来宾签出不可用或移动设备上的登录墙
* 在移动设备上进行支付处理期间出现页面加载或超时问题

**建议的后续步骤：**

1. 按产品类别细分移动购物车放弃率 — 对于高价商品是否更糟糕（表明存在移动支付信任问题）？
1. 看看哪些营销渠道带来的移动流量最多 — 您是否在花付费媒体资金将人们送入一个支离破碎的移动funnel中？
1. 检查“holiday_flash_sale”营销活动是否具有更好的结账转化 — 紧迫性驱动的营销活动可能会克服结账摩擦

**您想要了解哪些，或者这些证据是否足以提供给您的UX和签出团队？**

>[!ENDSHADEBOX]

#### &#x200B;4. 把它变成一个决定

**您：**

>[!BEGINSHADEBOX]

那我该怎么办？

>[!ENDSHADEBOX]

**同事聊天响应：**

>[!BEGINSHADEBOX]

根据数据显示的情况，我将重点介绍以下内容：

* **修复移动结帐 — 这不是渠道问题。** 每个渠道都在以相似且健康的比率将人们转化为购物车，因此广告支出在整体上发挥作用。 收入将会丢失，特别是在该修补程序所属的移动结账流程中。
* **开始付款并形成摩擦。** 这些是意图高远的移动购物者放弃购物的最常见原因。 提供移动钱包选项和缩短表格通常是最快的优势。
* 修复后&#x200B;**重新检查。** 结账后出货情况发生变化，请观察移动设备的购物车到购买率是否向桌面机的23.2%移动。

希望我将它另存为项目以便您可以跟踪它，或者在移动购物车购买次数低于阈值时设置警报？

>[!ENDSHADEBOX]

### 发生的操作

在四个直白的问题中，同事帮助我们：

* 构建多步转化funnel并将购物车到购买标记为最大漏洞
* 排除营销渠道是造成这一情况的原因 — 每个渠道的泄露速度几乎相同
* 将实际问题隔离到移动结账中，并以购买量增加35%来量化修复
* 放弃进行特定的修复以确定优先级：移动支付和表单摩擦。 以台式机的23.2%转化率为基准

## 在Analysis Workspace中打开可视化图表

Co-worker创建可视化图表后，您可以在Analysis Workspace中打开该可视化图表，以便进行更深入的分析并更精细地控制。 该可视化图表会在Customer Journey Analytics或Adobe Analytics的新Analysis Workspace项目中打开，具体取决于数据源。

要在新的Analysis Workspace项目中打开可视化图表，请执行以下操作：

1. 在Co-worker中创建的任何可视化图表旁边，选择下列选项之一：

   * [!UICONTROL **在CJA中分析**]&#x200B;以基于Customer Journey Analytics数据视图的可视化图表
   * [!UICONTROL **在Analysis Workspace中分析**]&#x200B;以了解基于Adobe Analytics报表包的可视化图表

1. 在Analysis Workspace中打开可视化图表后，您可以使用拖放浏览器界面进行修改、进一步构建分析等。 在Customer Journey Analytics中，您还可以创建受众。

1. （可选）与您选择的任何人共享您的Workspace项目。

   有关Analysis Workspace的更多信息，请参阅Customer Journey Analytics文档中的[Analysis Workspace概述](https://experienceleague.adobe.com/zh-hans/docs/analytics-platform/using/cja-workspace/home)或Adobe Analytics文档中的[Analysis Workspace概述](https://experienceleague.adobe.com/zh-hans/docs/analytics/analyze/analysis-workspace/home)。

## 后续步骤

有关更多用例、“同事聊天”用于分析数据的技能以及编写提示的最佳实践，请参阅[使用同事聊天分析数据](/help/chat/use-cases/data-insights/analytics-overview.md)。
