---
title: Databricks Genie One外部连接器
description: 了解如何使用每个人的OAuth登录和数据访问所需的范围在CX Enterprise Coworker中配置Databricks Genie One外部连接器。
role: Admin, User
level: Beginner
badgeBeta: label="Beta" type="Informative" tooltip="此连接器处于测试阶段。"
product_v2:
  - id: fdae8433-07cd-42e7-acce-738afe63f6bb
    internal-label: CX Enterprise Coworker
hide: true
source-git-commit: 9c24cd8766626644c0f4bdd55935bef29f838878
workflow-type: tm+mt
source-wordcount: '1105'
ht-degree: 1%
---

# Databricks Genie One外部连接器 {#databricks-genie}

使用[!DNL Databricks Genie One]外部连接器在Adobe CX Enterprise Coworker中以纯语言询问有关[!DNL Databricks]数据的问题。 [!DNL Genie One]写入SQL并在聊天中返回答案。 连接器将辅助进程链接到[!DNL Databricks]工作区中的[!DNL Genie One]模型上下文协议(MCP)服务器。

>[!AVAILABILITY]
>
>[!DNL Databricks Genie One]外部连接器为Beta版。 文档和功能可能会发生变化。

## 连接器配置 {#connector-configuration}

连接器配置过程分为两个部分：

* **组织设置：**&#x200B;管理员将同事连接到[!DNL Databricks]工作区并配置OAuth应用程序连接。
* **成员访问：**&#x200B;每个成员均使用自己的[!DNL Databricks]身份登录。 访问遵循该人员的权限。

每个人使用自己的帐户登录。 连接器使用OAuth用户到计算机(U2M)授权。 不支持组织服务主体登录。

同事未授予其他[!DNL Databricks]权限。 [!DNL Databricks]使用登录人员的身份对每个请求强制执行[!DNL Unity Catalog]权限。

## 先决条件 {#prerequisites}

此连接器可与[!DNL Databricks Genie One]一起使用。 它不支持旧版[!DNL Genie]空间MCP URL。 若要连接其他[!DNL Databricks] MCP服务器（如[!DNL Databricks SQL]服务器），请将其单独添加为集成。

在开始之前，请确保您具备以下条件：

* **对于组织设置：**&#x200B;具有在同事中管理组织连接器的权限的帐户。
* **对于[!DNL Databricks]工作区：**&#x200B;可用[!DNL Genie One]的工作区的主机名。 通过自定义或旧版区域URL连接时，您还需要工作区ID。
* **对于个人登录：** [!DNL Databricks] OAuth应用程序连接及其客户端ID。 您还需要一位可以注册同事重定向URL的[!DNL Databricks]管理员。
* **对于OAuth作用域：**&#x200B;访问[!DNL Genie One]的`ai-gateway`作用域和刷新令牌的`offline_access`。
* **对于[!DNL Databricks]访问权限：** Workspace、[!DNL Genie]以及每个成员的数据权限。 同事不授予这些权限。

>[!IMPORTANT]
>
>切勿在屏幕截图、聊天或支持票证中共享客户端密钥、访问令牌或其他凭据。

有关说明，请参阅以下[!DNL Databricks]文档：

* [Genie One MCP](https://docs.databricks.com/aws/en/agents/mcp-tools/genie-mcp){target="_blank"}
* [启用或禁用合作伙伴OAuth应用程序](https://docs.databricks.com/aws/en/integrations/enable-disable-oauth){target="_blank"}
* [使用OAuth授权用户访问数据库](https://docs.databricks.com/aws/en/dev-tools/auth/oauth-u2m){target="_blank"}

## 为您的组织配置连接器 {#configure-organization}

管理员使[!DNL Databricks Genie One]连接器对组织中的每个人可用。 组织页面上的更改适用于组织中的所有用户。 只有组织管理员可以添加此连接。 成员无法从&#x200B;**[!UICONTROL 用户]**&#x200B;视图中配置它。

1. 打开&#x200B;**[!UICONTROL 自定义项]**，选择&#x200B;**[!UICONTROL 组织]**，然后选择&#x200B;**[!UICONTROL 外部连接器]**。 在&#x200B;**[!UICONTROL Databricks Genie One]**&#x200B;卡上，选择&#x200B;**[!UICONTROL 配置]**。

1. 在&#x200B;**[!UICONTROL 配置Databricks Genie One]**&#x200B;对话框中，完成&#x200B;**[!UICONTROL 连接设置]**：

   | 设置 | 说明 |
   | --- | --- |
   | **[!UICONTROL Workspace主机名]** | 必需。 您的工作区主机名，如`<workspace>.cloud.databricks.com`、`<workspace>.gcp.databricks.com`或`<workspace>.azuredatabricks.net`。 |
   | **[!UICONTROL Workspace ID]** | 对于每个工作区的URL，它是可选项。 通过[!DNL Databricks]自定义或旧版区域URL连接时需要。 |

   辅助进程自动从工作区设置中填充&#x200B;**[!UICONTROL 服务器URL]**。 请勿输入旧版[!DNL Genie]空间MCP URL。

1. 在&#x200B;**[!UICONTROL 身份验证]**&#x200B;下，输入工作区OAuth应用程序的凭据。 每个成员都使用自己的[!DNL Databricks]身份授权应用程序。

   | 设置 | 说明 |
   | --- | --- |
   | **[!UICONTROL 客户端ID]** | 必需。 创建应用程序连接后[!DNL Databricks]显示的客户端ID。 同事使用它向[!DNL Databricks]登录页面发送每个人。 |
   | **[!UICONTROL 客户端密码]** | 可选。 仅当您将应用程序连接创建为机密客户端时，才输入密码。 如果没有客户端密钥，应用程序将使用公共客户端配置。 |

   连接器请求`ai-gateway`作用域以进行[!DNL Genie One]访问，并请求`offline_access`刷新令牌。 作用域为`genie`的令牌从[!DNL Genie One]返回HTTP 403。 请勿使用`genie`代替`ai-gateway`。

   有关注册说明，请选择&#x200B;**[!UICONTROL Workspace OAuth应用程序设置]**。 按照您组织的审批流程操作OAuth应用程序及其请求的访问权限。

   ![使用自动生成的服务器URL、工作区主机名和工作区ID字段、个人OAuth客户端凭据、MCP协议和300秒读取超时来配置Databricks Genie One对话框。](./assets/databricks-genie/databricks-genie-one-org.png){width="594" zoomable="yes"}

1. 查看&#x200B;**[!UICONTROL 连接详细信息]**，然后选择&#x200B;**[!UICONTROL 保存连接]**。 协议为MCP，读取超时为300秒。

1. 打开保存的连接配置以登录并测试其工具。

连接器提供以下工具：

| 工具 | 描述 |
| --- | --- |
| `genie_ask` | 向[!DNL Genie]提问。 |
| `genie_poll_response` | 检查仍在进行的响应的状态。 |
| `genie_get_query_result` | 检索查询结果。 |
| `genie_cancel_response` | 取消响应。 |

成功的测试不会确认每个成员都具有所需的[!DNL Databricks]权限。

## 使用连接器作为成员 {#use-as-member}

管理员配置连接器后，从您自己的&#x200B;**[!UICONTROL 自定义项]**&#x200B;视图中将其打开。 成员可以查看和测试连接，但不能更改或删除连接。

1. 打开&#x200B;**[!UICONTROL 自定义项]**，选择&#x200B;**[!UICONTROL 用户]**，然后选择&#x200B;**[!UICONTROL 外部连接器]**。

1. 查找&#x200B;**[!UICONTROL Databricks Genie One]**&#x200B;卡。 如果您的组织尚未配置连接器，则卡会显示&#x200B;**[!UICONTROL 未配置]**&#x200B;和&#x200B;**[!UICONTROL 尚不可用。 您的管理员需要设置此项。]** 成员没有&#x200B;**[!UICONTROL 配置]**&#x200B;按钮，因此请要求您的管理员[配置连接器](#configure-organization)。

1. 当卡显示&#x200B;**[!UICONTROL 需要登录]**&#x200B;时，打开连接器，开始登录，然后使用目标帐户登录[!DNL Databricks]。 完成任何所需的单点登录(SSO)或多重身份验证(MFA)步骤。

1. 返回同事后，请确认连接器显示&#x200B;**[!UICONTROL 已连接]**。 查看管理员启用的工具，并根据需要选择&#x200B;**[!UICONTROL 测试连接]**。

   成功的测试显示&#x200B;**[!UICONTROL 连接成功]**&#x200B;以及可用的工具数量。

成员视图是只读的。 它显示连接状态和管理员启用的工具。 您不输入组织的OAuth客户端密钥，也不更改工具选择。 如果连接失败，连接器详细信息将显示错误和技术详细信息。 复制技术详细信息并与管理员共享。

连接状态不能保证访问特定数据。 [!DNL Databricks]工作区、[!DNL Genie]和数据权限仍适用。

## 访问疑难解答 {#troubleshoot-access}

如果设置、登录或访问失败，请与管理员核对以下事项：

| 问题 | 检查内容 |
| --- | --- |
| 服务器URL未解析 | 输入正确的工作区主机名。 在使用自定义或旧版区域URL时包含工作区ID。 Co-worker根据这些设置生成服务器URL。 |
| OAuth登录失败或重定向URL不匹配 | [!DNL Databricks] OAuth应用程序连接已针对预期的协同工作环境注册了重定向URL。 客户端ID和客户端密码（如果已使用）均正确。 |
| [!DNL Genie One]返回HTTP 403 | OAuth令牌具有`ai-gateway`范围，而不是`genie`范围。 连接器还请求`offline_access`刷新令牌。 |
| 登录成功，但[!DNL Genie]请求失败 | 登录成员具有所需的工作区[!DNL Genie]和数据权限。 管理员可以查看技术详细信息和启用的工具。 |
| 成员无法查看或配置连接器 | 管理员必须先在&#x200B;**[!UICONTROL 组织]**&#x200B;视图中配置[!DNL Databricks Genie One]。 成员无法创建此连接。 |
