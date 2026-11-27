---
product: adobe campaign
title: toDateTimeOnly
description: toDateTime 関数について説明します
badge: label="レガシー" type="Informative"
exl-id: b19adbd0-8449-4bd4-bc4d-f1f305f87cb0
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '61'
ht-degree: 100%
---
# toDateTimeOnly{#toDateTimeOnly}

引数値を日時のみの値に変換します。

## カテゴリ

変換

## 関数の構文

`toDateTimeOnly(<parameters>)`

## パラメーター

| パラメーター | タイプ |
|-----------|------------------|
| ISO-8601 形式または &quot;YYYY-MM-DD&quot; 形式（XDM 日付形式）の日時 | 文字列 |
| 日時 | 日時 |

## シグネチャと戻り値のタイプ

`toDateTimeOnly(<dateTime>)`

`toDateTimeOnly(<string>)`
<!--
`toDateTimeOnly(<integer>,<integer>,<integer>)`
`toDateTimeOnly(<integer>,<integer>,<integer>,<integer>,<integer>,<integer>)`
-->

タイムゾーンを無視して日時を返します。

## 例

`toDateTimeOnly ("2016-08-18")`

2016-08-18T00:00:00.000 を表す日時を返します。

`toDateTimeOnly(now())`

<!--
`toDateTimeOnly(2016,8,18,23,17,59)`

Returns 2016-08-18T23:17:59.000.

`toDateTimeOnly(2016,8,18)`

Returns 2016-08-18T00:00:00.000.
-->
