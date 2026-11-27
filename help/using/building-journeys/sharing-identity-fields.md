---
product: adobe campaign
title: journeyStep イベントの ID フィールド
description: journeyStep イベントの ID フィールド
badge: label="レガシー" type="Informative"
exl-id: 9c0ff38f-51dd-40bd-8c19-d142b9c23308
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '113'
ht-degree: 100%
---
# journeyStep イベントの ID フィールド {#sharing-identity-fields}


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_


この Mixin は、journeyStepEventに固有です。このイベントはジャーニーと関係があり、identityMap を持たず、（存在する場合）プロファイル ID を示しています。

journeyStepEvent の場合、ID に関連するフィールドも追加する必要があります。

## profileID

プロファイル識別子情報

型：文字列

## profileNamespace

プロファイル識別子の名前空間

型：文字列
