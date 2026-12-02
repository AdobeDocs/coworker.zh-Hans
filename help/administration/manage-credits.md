---
title: 管理同事中的积分
description: 了解如何在Adobe CX Enterprise Coworker中查看信用使用情况、设置用户的每月信用限制以及了解警报。 监控组织的消费和控制支出。
last-substantial-update: '2026-12-02T00:00:00.000Z'
level: Beginner
role: Admin
hide: true
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: Coworker
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 08b78e73c4ae2442996a0c20f9b9ea628ece287f
workflow-type: tm+mt
source-wordcount: '1131'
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
1. 打开配置文件菜单，然后选择&#x200B;**[!UICONTROL 管理员设置]**。
1. Select **[!UICONTROL 积分]**。

   <!-- TODO: Add screenshot of Admin settings with the Credits card highlighted. -->

<!-- FLAG: The PRD uses "Admin Settings > Credits > Credit usage". The demo used "Credit management". Confirm the card, page, and tab names. -->

## 查看信用使用情况 {#view-credit-usage}

使用视图可监控您的组织和每个用户的消耗量。 使用情况数据会在四小时内刷新，因此最近的活动可能尚未显示。

1. 打开信用管理。 有关说明，请参阅[打开信用管理](#open-credit-management)。
1. 查看组织摘要，其中显示：

   * **[!UICONTROL 已许可]：**&#x200B;合同中包含的积分。
   * **[!UICONTROL 已使用]：**&#x200B;贵组织已使用的同事积分。
   * **[!UICONTROL 可用]：**&#x200B;剩余的积分（许可减已使用）。
   * **[!UICONTROL 使用情况%]：**&#x200B;您已使用的许可积分的份额。
   * **合同期：**&#x200B;合同的开始日期和结束日期。

   在许可证开始日期的周年日重置已使用的积分。 未使用的积分不会结转。

   <!-- FLAG: Confirm exact UI labels (PRD: Licensed, Consumed, Available, Usage %, contract start/end). Demo used "total license credits", "credits used", "remaining credits". -->

1. 查看一段时间内的信用使用情况。 在每月视图和累积视图之间切换，并选择3、6或12个月的时段或自定义范围。 累积视图会显示许可积分行，以便您能够了解自己的合同是否进展顺利。

   <!-- FLAG: PRD V4 is marked Done and describes the monthly/cumulative toggle and periods. Confirm default view. The demo also mentioned daily usage. -->

1. 查看用户表，了解每个用户本月使用了多少积分、他们的限制以及使用的限制百分比。 您可以搜索、排序和筛选表，并将其导出为CSV文件。 该表显示上次更新数据的时间。

   <!-- FLAG: PRD V1 lists columns user, credits this month, limit, % of limit. Confirm final columns and filters (PRD says filter by group, status, date, but groups aren't in the December release). -->

   <!-- TODO: Add screenshot of the usage view with data. A production-like environment is needed. -->

>[!NOTE]
>
>显示在“同事”中的积分仅计入同事积分。 [!DNL Adobe Experience Platform]许可证使用情况中的AI积分总数还包括来自其他代理的积分，例如[!DNL Adobe Experience Manager]中的积分。 由于这个原因，这两个数字不尽相同。

## 设置每月信用额度 {#set-credit-limits}

设置每月信用额度以控制每个用户可以花费的信用额度。 您可以为一个用户、选定的用户或列出的所有用户设置限制。 限制在每个日历月(UTC)月初重置，独立于您的合同期。

1. 打开信用管理。 有关说明，请参阅[打开信用管理](#open-credit-management)。
1. 打开用户列表。

   该列表包括有权访问同事的用户和技术（服务）帐户。 从同事中阻止的用户不符合条件，因此不会获得积分。

   <!-- FLAG: Confirm the name of the control or tab for limits. PRD says technical accounts are IMS users, are eligible, and get no special experience in Phase 1. -->

1. Select一个或多个用户。 如果您的组织拥有许多用户，请使用搜索或筛选器来查找这些用户。
1. Select **[!UICONTROL 设置限制]**，然后选择以下选项之一：

   * **[!UICONTROL 建议的限制]：**&#x200B;同事计算每个用户的每月限制。 有关详细信息，请参阅[建议限制的计算方式](#suggested-limit)。
   * **[!UICONTROL 自定义限制]：**&#x200B;输入选定用户每月可以花费的积分数。 例如，输入100可将每个月选定的50个用户限制为100个积分。 输入0以允许用户打开同事，但阻止他们提交提示。
   * **[!UICONTROL 无限制]：**&#x200B;将所选用户免除该限制。 仍会跟踪其使用情况。 此选项适用于需要探索同事能力的用户，例如管理人员或管理员。

   <!-- FLAG: The demo noted this interface is still being revised. Confirm the button and option labels. PRD describes a default rule for all users with an option "Overwrite existing custom limits" (custom limits are kept unless selected), and a 1x to 10x multiplier. Confirm whether these appear in the December UI. -->

1. 查看所选内容的摘要。
1. 选择&#x200B;**[!UICONTROL 应用]**。

   用户列表显示每个选定用户的每月限制。 新用户从首次使用获得默认限制（如果设置）。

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
