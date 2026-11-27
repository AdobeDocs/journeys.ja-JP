---
product: adobe campaign
title: distinctCountWithNull
description: distinctCountWithNull 関数について説明します
badge: label="レガシー" type="Informative"
exl-id: b8380d30-160e-45c2-b187-34eb42845923
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '51'
ht-degree: 100%
---
# distinctCountWithNull {#distinctCountWithNull}

null 値を含め、異なる値の数をカウントします。

## カテゴリ

集計

## 関数の構文

`distinctCountWithNull(<listAny>)`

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

`distinctCountWithNull(<listAny>)`

整数を返します。

## 例

`distinctCountWithNull([10,2,10,null])`

3 を返します。
