---
product: adobe campaign
title: distinctCount
description: distinctCount 関数について説明します
badge: label="レガシー" type="Informative"
exl-id: b7844bce-1286-4d9e-b9e6-619c2d467c91
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '51'
ht-degree: 100%
---
# distinctCount{#distinctCount}

null 値を無視して異なる値の数をカウントします。

## カテゴリ

集計

## 関数の構文

`distinctCount(<listAny>)`

## パラメーター

| パラメーター | タイプ |
|-----------|------------------|
| リスト | listString |
| リスト | listBoolean |
| リスト | listInteger |
| リスト | listDecimal |
| リスト | listDuration |
| リスト | listDateTime |
| リスト | listDateTimeOnly |
| リスト | listDateOnly |

## シグネチャと戻り値のタイプ

`distinctCount(<listAny>)`

整数を返します。

## 例

`distinctCount([10,2,10,null])`

2 を返します。
