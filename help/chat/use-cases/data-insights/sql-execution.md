---
title: 在Co-worker中执行Distiller SQL查询
description: 了解如何在Co-worker中运行只读Distiller SQL查询、了解执行限制以及查询结果和失败疑难解答。
keywords: Co-worker、执行查询、SQL、查询服务、只读查询
solution: Experience Platform,Real-Time Customer Data Platform,CX Enterprise
source-git-commit: 3980114b9b65cd13f514f82d732baac233753b3f
workflow-type: tm+mt
source-wordcount: '697'
ht-degree: 2%
---
# 在Co-worker中执行Distiller SQL查询

>[!AVAILABILITY]
>
>执行Distiller SQL查询在2027年2月1日之前以有限容量提供。 如果在这之前您需要访问权限，请联系您的帐户团队。

要回答有关Adobe Experience Platform数据的问题，请在Adobe CX Enterprise Coworker中询问。 您可以查看SQL并使用执行Distiller SQL查询来获取同一对话中的答案。 执行Distiller SQL查询在查询服务中运行只读查询。

例如，询问“我的`web_events`数据集中有多少记录？” 检查Co-worker生成的SQL，然后要求Co-worker运行它。 查询返回一行，其中包含数据集中的记录总数。

## 支持的语句 {#read-only}

执行Distiller SQL查询接受每个请求的单个`SELECT`或`WITH ... SELECT`语句。 它拒绝写入或更改数据的语句以及包含多个语句的请求。

| 语句 | 受支持 |
| --- | --- |
| `SELECT` | 是 |
| `WITH` （公用表表达式）后跟`SELECT` | 是 |
| `INSERT` | 否 |
| `CREATE TABLE AS SELECT` (CTA) | 否 |
| `DROP` | 否 |
| 写入或更改数据的其他语句 | 否 |
| 一个请求中的多个语句 | 否 |

执行Distiller SQL查询不支持写入或大型导出。 要将查询结果保存为Experience Platform数据集，请参阅[从查询结果生成输出数据集](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/query/ui/create-datasets)。

## 限制 {#limits}

以下限制适用于执行Distiller SQL查询。

### 运行时间 {#runtime}

同事最多需要等待10分钟才能获得查询结果。 如果查询达到该超时，Co-worker将关闭连接而不返回结果。 仅超时不会确认查询服务是否取消了查询。

要减少运行时间，请添加过滤器、缩小日期范围或仅选择所需的列。

执行Distiller SQL查询在热的interactive Query Service群集上运行，成本极低。 创建受众并运行每次计划受众刷新都将使用Data Distiller计算小时数。

### 结果大小 {#result-size}

在优化查询时，[SQL数据准备](../data-management/sql-data-prep.md)技能最多可以预览五行。 使用“执行Distiller SQL查询”运行查询时，对结果应用以下限制。

| 设置 | 值 |
| --- | --- |
| 默认行限制 | 1,000行 |
| 最大行限制 | 10,000行 |

如果查询产生的结果行数超过该限制所允许的数目，则Co-worker仅返回达到该限制值的行。 即使得出的结果中的行数恰好等于限制数，该结果也仍能完整。

如果需要匹配记录的总数，请让同事使用相同的筛选器运行`COUNT(*)`查询。 若要按类别查看总计，请使用`GROUP BY`聚合数据。 要检查单个记录，请使用过滤器缩小查询范围。 要将查询结果保存为数据集，请参阅[从查询结果生成输出数据集](https://experienceleague.adobe.com/zh-hans/docs/experience-platform/query/ui/create-datasets)。

### 并发 {#concurrency}

执行Distiller SQL查询，查询服务UI共享沙盒的交互式会话池。 来自任一接口的查询可以使用所有可用会话。

如果池已满，Co-worker将等待并自动重试一次。

## 数据访问和权限 {#data-access}

您只能查询已在Adobe Experience Platform中拥有访问权限的数据。

## SQL执行疑难解答 {#troubleshoot}

如果查询失败或返回的行数少于预期值，请使用此表。

| 问题 | 原因 | 要做什么 |
| --- | --- | --- |
| Co-worker拒绝SQL语句 | 该请求包含多个语句或不支持的语句。 | 将查询重写为单个`SELECT`或`WITH ... SELECT`语句。 请参阅[支持的语句](#read-only)。 |
| 同事在10分钟后超时未返回结果 | 同事已达到其等待限制并关闭了连接。 | 添加筛选器、缩小日期范围或在运行修订查询之前选择较少的列。 |
| 您收到的行数少于预期 | 查询生成的行数可能超过[结果限制](#result-size)所允许的数目。 | 要求同事计算包含`COUNT(*)`和相同筛选器的匹配记录，以获得总数。 要检查单个记录，请缩小查询范围。 |
| 查询失败，因为会话池已满 | 所有交互式会话都在使用中。 | 稍后再次运行查询。 |

## 相关信息 {#related-information}

有关相关的同事工作流，请参阅以下指南：

- [使用SQL准备和管理数据](../data-management/sql-data-prep.md)
- [在Co-worker中使用SQL创建受众](../audiences/create-audience.md)
