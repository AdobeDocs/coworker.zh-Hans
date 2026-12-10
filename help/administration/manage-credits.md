---
title: 管理同事中的积分
description: 了解如何在Adobe CX Enterprise Coworker中查看信用使用情况、设置用户的每月信用限制以及了解警报。 监控组织的消费和控制支出。
last-substantial-update: '2026-12-02T00:00:00.000Z'
level: Beginner
role: Admin
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
feature_v2:
  - id: 581cd6ce-99bf-5c0a-91a6-4c785bc9bf93
    internal-label: Admin settings
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: cd35d1453d12adc8412fe50d20576fe71f6fe014
workflow-type: tm+mt
source-wordcount: '1462'
ht-degree: 0%
---
<!--
DRAFT. Sources: product demo transcript and the Monetization PRD (December release).
Remove this comment and all FLAG and TODO comments before commit.

OUT OF SCOPE FOR THIS PAGE (internal, later phases, or hidden at the December release):
rate card and tiers, credits by action, flat 25 credits per prompt, limits for user groups,
agent limits and human-vs-agent split, request-more-credits flow, audit of limit changes,
org-level alerts, runaway-prompt cap, per-user own-usage view. Do not add them until they ship.
-->
# 管理同事中的积分 {#manage-credits}

使用Adobe CX Enterprise Coworker中的信用管理可以查看贵组织和每个用户花费的信用数，并设置用户的每月信用限额。 信用额度帮助您在许可证中保留同事的使用量。

>[!NOTE]
>
>信贷管理正在逐步推广。 如果您在&#x200B;**[!UICONTROL 管理员设置]**&#x200B;中未看到&#x200B;**[!UICONTROL 积分]**，则表明贵组织尚未拥有该积分。

<!-- FLAG: PRD says the Credits page is shown only to allowlisted orgs (feature flag). Confirm the customer-facing wording of this note. -->

## 开始之前 {#before-you-begin}

您必须是同事管理员才能查看信用使用情况或设置信用限额。 您不需要Adobe Experience Platform许可证即可使用信用管理。

* 您的组织必须具有包含积分的同事许可证。
* 您必须是组织的&#x200B;**[!UICONTROL 系统管理员]**&#x200B;或[!DNL Adobe Admin Console]中[!DNL Adobe Experience Platform]的&#x200B;**[!UICONTROL 产品管理员]**。 有关详细信息，请参阅[同事的访问控制](./access-control.md#add-coworker-admins)。

不是管理员的用户看不到&#x200B;**[!UICONTROL 管理员设置]**。

## 信用管理的工作方式 {#how-credits-work}

每个组织在其合同期内都有许可证积分总数。 同事在人们使用积分时使用该积分。 信用管理为管理员提供了以下控制：

* **可见性：**&#x200B;查看您组织的已许可、已用和可用积分、一段时间内的使用情况以及每个用户的使用情况。
* **限制：**&#x200B;为每个用户设置每月信用额度。
* **警报：**&#x200B;当使用量接近限制时，用户和管理员会收到通知。
* **强制：**&#x200B;当用户达到限制时，同事将阻止该用户的新提示，直到限制重置或您提高该限制为止。

默认情况下，将禁用限制。 在设置限制之前，不会更改用户的任何内容。 信用额度适用于个人用户。 用户组的限制尚不可用。

## 打开信用管理 {#open-credit-management}

1. 打开同事体验。 有关说明，请参阅[登录到同事](/help/chat/ui-guide.md#sign-in)。
1. 打开配置文件菜单，然后单击&#x200B;**[!UICONTROL 管理员设置]**。
1. 单击&#x200B;**[!UICONTROL 积分]**。

   **[!UICONTROL 积分]**&#x200B;页面打开，其中包含两个选项卡：**[!UICONTROL 概述]**&#x200B;和&#x200B;**[!UICONTROL 积分使用情况]**。

   <!-- TODO: Add screenshot of Admin settings with the Credits card highlighted. -->

## 查看信用使用情况 {#view-credit-usage}

使用视图可监控您的组织和每个用户的消耗量。 使用情况数据会在四小时内刷新，因此最近的活动可能尚未显示。

1. [打开信用管理](#open-credit-management)。

   ![显示合同使用情况、选定期间使用情况和使用情况图表的“积分”页。](./assets/credits-overview.png)

1. 单击&#x200B;**[!UICONTROL 概述]**。
1. 从第一个下拉菜单中Select句点类型，例如&#x200B;**[!UICONTROL 月]**。
1. 使用箭头或第二个下拉菜单Select句点。

   所有日期均采用UTC格式。 页面显示数据运行的日期。

1. 查看&#x200B;**[!UICONTROL 合同使用情况]**，其中显示您在整个合同期间的使用情况。

   * 进度条显示合同积分总数中使用的积分，例如，已使用40,000个积分中的3,297个(8%)以及剩余的积分。
   * 状态指示器显示您是否处于限制内，例如&#x200B;**[!UICONTROL 在限制内]**。
   * 数据源（**[!UICONTROL 许可证使用情况]**）以及上次更新的日期和时间显示在进度条下方。

1. 查看选定期间的摘要卡片。

   * **[!UICONTROL 合同积分]**&#x200B;显示合同中包含的积分以及合同期间的开始和结束日期。
   * **[!UICONTROL 已使用]**&#x200B;显示选定期间使用的积分，并与上一个期间进行比较。
   * **[!UICONTROL 剩余]**&#x200B;显示合同中剩余的积分，以及选定期间的每日平均使用情况。

   在许可证开始日期的周年日重置已使用的积分。 未使用的积分不会结转。

1. 查看使用情况图表。

   * **[!UICONTROL 累计使用量]**&#x200B;显示选定期间使用的积分运行总数。
   * **[!UICONTROL 每日使用情况]**&#x200B;显示选定期间每天使用的积分。 虚线显示每日平均值。
   * **[!UICONTROL 每月总计]**&#x200B;显示合同期每个月使用的积分。 Select每月查看一次。 如果合同期刚过第一个月，则第一个月只能涵盖该月的一部分。

   <!-- FLAG: Confirm the other period types in the first dropdown menu, whether "Used" compares to the same days of the previous month, and whether the "Within limit" status refers to the contract limit or user limits. -->

1. 单击&#x200B;**[!UICONTROL 信用使用情况]**。
1. 查看用户表。

   此页面显示使用情况重置的日期以及上次更新限制的日期和时间。 该表具有以下列。

   * **[!UICONTROL 用户]**&#x200B;显示每个用户的名称和电子邮件地址。 单击列标题可对表进行排序。
   * **[!UICONTROL 本月积分]**&#x200B;显示用户本月使用的积分。
   * **[!UICONTROL 每月限制]**&#x200B;显示用户的限制，如果用户免除，则为&#x200B;**[!UICONTROL 无限制]**。
   * 限制&#x200B;]**的**[!UICONTROL %显示用户已使用的限制的百分比，并带有进度条。
   * **[!UICONTROL 状态]**&#x200B;显示用户是&#x200B;**[!UICONTROL 活动]**、**[!UICONTROL 非活动]**，还是已达到限制（**[!UICONTROL 已达到限制]**）。

   该表上方的计数器显示列出的用户数，例如126个中的50个。 若要查找用户，请在&#x200B;**[!UICONTROL 搜索]**&#x200B;中输入名称或电子邮件地址。

   <!-- FLAG: Confirm whether the table can be filtered or exported as a CSV file (PRD V1), and whether the 50 of 126 counter means paging or a loaded subset. Groups aren't in the December release. -->

   <!-- TODO: Add screenshot of the usage view with data. A production-like environment is needed. -->

要转到限制设置，请在&#x200B;**[!UICONTROL 概述]**&#x200B;选项卡上单击&#x200B;**[!UICONTROL 管理限制]**。

<!-- FLAG: Confirm where Manage limits leads. -->

>[!NOTE]
>
>显示在“同事”中的积分仅计入同事积分。 [!DNL Adobe Experience Platform]许可证使用情况中的AI积分总数还包括来自其他代理的积分，例如[!DNL Adobe Experience Manager]中的积分。 由于这个原因，这两个数字不尽相同。

## 设置每月信用额度 {#set-credit-limits}

设置每月信用额度以控制每个用户可以花费的信用额度。 您可以为一个用户、选定的用户或所有用户设置限制。 限制在每个日历月(UTC)月初重置，独立于您的合同期。 **[!UICONTROL 信用使用情况]**&#x200B;选项卡显示下次重置的日期。

1. [打开信用管理](#open-credit-management)。
1. 单击&#x200B;**[!UICONTROL 信用使用情况]**。

   ![信用使用情况选项卡，显示用户表及其每月限制和“为所有用户设置限制”按钮。](./assets/credit-usage.png)

   该表列出了有权访问Co-worker的用户和技术（服务）帐户。 从同事中阻止的用户不符合条件，因此不会获得积分。

   <!-- FLAG: PRD says technical accounts are IMS users, are eligible, and get no special experience in Phase 1. -->

1. Select用户可为其设置限制。

   * 要选择一个用户，请单击该用户的行中的编辑图标。
   * 要选择多个用户，请选中每个用户旁边的复选框，然后单击&#x200B;**[!UICONTROL 设置限制]**。 若要查找用户，请在&#x200B;**[!UICONTROL 搜索]**&#x200B;中输入名称或电子邮件地址。
   * 要选择所有用户，请单击&#x200B;**[!UICONTROL 设置所有用户的限制]**。

   <!-- FLAG: The screenshot shows the row edit icon, the row checkboxes, and Set limit for all users, but not the dialog that opens or a Set limit button after you select rows. Confirm the labels and flow for each entry point. -->

1. 选择下列选项之一。

   * **[!UICONTROL 建议的限制]：**&#x200B;同事计算每个用户的每月限制。 有关详细信息，请参阅[建议限制的计算方式](#suggested-limit)。
   * **[!UICONTROL 自定义限制]：**&#x200B;输入选定用户每月可以花费的积分数。 例如，输入100可将每个月选定的50个用户限制为100个积分。 输入0以允许用户打开同事，但阻止他们提交提示。
   * **[!UICONTROL 无限制]：**&#x200B;将所选用户免除该限制。 仍会跟踪其使用情况。 此选项适用于需要探索同事能力的用户，例如管理人员或管理员。

   <!-- FLAG: The demo noted this interface is still being revised. Confirm the button and option labels. PRD describes a default rule for all users with an option "Overwrite existing custom limits" (custom limits are kept unless selected), and a 1x to 10x multiplier. Confirm whether these appear in the December UI. -->

1. 查看所选内容的摘要。
1. 单击&#x200B;**[!UICONTROL 应用]**。

   现在，用户列表会显示每个选定用户的每月限制。 新用户从首次使用获得默认限制（如果设置）。

   <!-- TODO: Add screenshot of the limit options and review summary. -->

### 如何计算建议的限制 {#suggested-limit}

建议的限制将您每月可用的积分除以符合条件的用户的数量，并将结果舍入到最近的100个积分。 每个月的可用信用额度是您当前合同期间的剩余信用额度除以合同剩余的月份。 符合条件的用户是有权访问同事的用户，且不免除该权限。 当您的合同续签时，同事会重新计算建议。

<!-- FLAG: PRD: (Licensed - Consumed) / months left / eligible users, rounded to ~100. Confirm the UI shows the inputs and the result, and confirm the 1x to 10x multiplier if it ships in December. -->

## 了解警报和限制 {#alerts-and-enforcement}

当用户使用量接近每月限制时，同事会通知用户和管理员，并在用户达到该限制时强制实施该限制。 只有在设置了限制之后，才会启动警报。

| 使用情况 | 用户看到的内容 | 管理员将收到什么 |
| --- | --- | --- |
| 限制的80%或90% | 提示栏上方的警告和通知，每个阈值每月出现一次。 | 当组织中的第一个用户达到80%时，管理员会收到一条即时通知。 以后的用户将显示在每周摘要中。 |
| 限制的100% | 新提示被阻止。 提示栏已禁用，并且有一条消息显示联系对象。 | 每周概要包括已达到其限制的用户。 |

请牢记以下内容：

* 已启动的提示将始终完成，即使提示超出限制也是如此。 Co-worker在每次提示开始之前检查限制。
* 当用户超过限制后，数据块最多可在20分钟内生效。
* 每周摘要于星期一09:00 UTC发送。 它显示用户数量达到其限制的80%或更多，数字为100%，且没有个人姓名。 您不能更改日期或时间。
* 通知将转到每个人在其通知偏好设置中选择的渠道。 用户和管理员不会收到专用电子邮件。
* 组织级别的警报（例如，当整个组织达到其许可积分的80%时）尚不可用。

<!-- FLAG: PRD A4 and E1. Confirm the blocked-user message text (PRD: under review), and that the Monday 09:00 UTC default is customer-facing. -->

当用户被阻止时，他们可以打开一个对话框，其中列出您组织的管理员及其姓名和电子邮件地址。 若要让用户继续，[提高或移除其每月限制](#set-credit-limits)。

<!-- FLAG: Confirm that raising or removing the limit takes effect immediately (PRD notes up to 20 minutes of lead time for enforcement). -->

## 有关此主题的更多帮助 {#more-help}

* [同事的访问控制](./access-control.md)
* [审核同事事件](./audit.md)
