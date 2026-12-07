---
title: 协同工作内存
description: 了解Co-worker Memory中支持的首选项及其在对话中的用法。 探索工作默认值、响应样式和内存范围边界。
role: User, Developer
level: Beginner, Intermediate
last-substantial-update: 2026-09-22
jira: KT-22451
source-git-commit: 4569461e6d184b263b5a08f7b0837c59cd7962d5
workflow-type: tm+mt
source-wordcount: '586'
ht-degree: 0%
---

# Co-worker内存

使用Adobe CX Enterprise Coworker中的内存保存跨对话支持的专业首选项和工作默认值。 明确要求同事记住某个偏好设置，以便您无需重复此操作。

当与以后的对话相关时，同事会自动应用保存的首选项。 它不会自动根据推断出的习惯或平常的谈话创造记忆。

<!-- Publication review: Target release is December 16, 2026, for all Coworker customers. Coordinate publication with the release. Capacity limits remain unconfirmed. -->

## 支持的首选项 {#understanding-memory}

将首选项保存在这四个组中。 每个示例都明确请求首选项以供将来使用。

| 偏好设置组 | 支持的内容 | 示例请求 |
| --- | --- | --- |
| 角色和标识 | 专业角色、职务、团队或首选名称。 | 请记住，我是一名营销策略师。 |
| 工作上下文/默认值 | 默认工作区、沙盒、数据集、数据视图、报表包、环境或时区，以及报表首选项。 | 请记住，我的默认时区是美国/丹佛。 |
| 响应/交互样式 | 语调、简洁、说明详细信息或响应结构。 | 在详细解释之前，请始终给我一个简短的总览。 |
| 输出和工件格式 | 首选投放格式，如表、图表或文件。 | 请记住，我更喜欢在表格中得出结果。 |

角色和身份涵盖专业上下文，而不是不受限制的个人信息。

## 保存首选项 {#storing-preferences-in-memory}

指明您希望同事保留的偏好设置，而不是假定同事会从传递的评论中学习。

1. 让同事记住支持的首选项，例如您的默认沙盒或首选输出格式。
1. 当同事保存、更新或删除内存时，在聊天中查看确认卡或通知。

同事在保存请求的首选项之前会评估该首选项是否有效。

## 对话中已保存的首选项 {#saved-preferences-in-conversations}

同事在相关时应用保存的首选项。 并非每个首选项都会影响每个响应。

例如，保存默认数据视图和表的首选项。 在稍后的分析对话中，同事可以在选择工作上下文和展示结果时使用这些首选项。

此示例涵盖数据视图的默认格式和呈现格式，而不是保存的业务计算或量度定义。

您还可以请求数据集、报表包、维度和过滤器的报表首选项。 Co-worker会评估每个请求的首选项是否有效。 这些首选项不会将内存的范围扩展到业务规则或术语映射。

## 管理您的记忆 {#managing-memory}

在用户级别管理记忆。 转到&#x200B;**[!UICONTROL 自定义设置]** > **[!UICONTROL 内存]**&#x200B;查看已保存的内存、删除这些内存或禁用内存。

要编辑已保存的首选项，请让同事在聊天中更新它。 例如，请记住您现在更喜欢使用表格而不是图表。

当同事更新或删除内存时，在聊天中查看确认卡或通知。

<!-- Draft review: Source conversation inspection, category filters, and saved history controls remain unconfirmed. -->

## 内存和对话历史记录 {#memory-vs-conversation-history}

使用对话历史记录返回之前的聊天并查看所发生的情况。 使用内存将选定的首选项传送到以后的对话中。

记忆不是每次对话的记录。 保存首选项不会保留整个报表、分析或活动工作流以供将来执行。

## 内存和业务上下文 {#memory-vs-business-context}

将内存用于支持的首选项和正在运行的默认值。 Business Context涉及共享的组织含义，而不是单个响应偏好设置。

内存不会替换组织数据源、权限或治理控制。 请勿将其用作组织知识库。

## 内存边界 {#important-considerations}

将内存视为个性化，而不是记录系统。 请勿将其视为客户数据、营销活动效果、法律要求或安全决策的权威来源。

默认情况下，保存的记忆不会过期。

保存的默认设置不授予对Adobe产品或数据的访问权限，不提供其他权限，也不覆盖治理控制。 遵循贵组织的策略和管理员指南。
