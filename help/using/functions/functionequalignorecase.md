---
product: adobe campaign
title: equalIgnoreCase
description: equalIgnoreCase 関数について説明します
badge: label="レガシー" type="Informative"
feature: Journeys
role: Developer
level: Experienced
exl-id: 9311c799-a4e6-47b3-9867-b09093d3a981
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
feature_v2:
  - id: 7de3230f-9523-5ba5-8d5c-2313288b27ef
    internal-label: Journeys
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '37'
ht-degree: 100%
---
# equalIgnoreCase {#equalIgnoreCase}

大文字と小文字を区別せずに、最初の引数文字列と 2 番目の引数文字列を比較します。

## カテゴリ

文字列

## 関数の構文

`equalIgnoreCase(<parameters>)`

## パラメーター

* 文字列

## シグネチャと戻り値のタイプ

`equalIgnoreCase(<string>,<string>)`

ブール値を返します。

## 例

`equalIgnoreCase("rowing is great", "rowing is GREAT")`

true を返します。
