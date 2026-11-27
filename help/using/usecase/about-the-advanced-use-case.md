---
product: adobe campaign
title: 高度なユースケースについて
description: ジャーニーの高度なユースケースについて詳しく説明します
badge: label="レガシー" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 43435aee-572d-4db2-88d5-6124ce074285
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
feature_v2:
  - id: 7de3230f-9523-5ba5-8d5c-2313288b27ef
    internal-label: Journeys
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '483'
ht-degree: 100%
---
# 高度なユースケースについて{#concept_vzy_ncy_w2b}


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_


## 目的 {#purpose}

Marlton というホテルブランドの例を見てみましょう。 彼らのホテルでは、ロビー、客室階、レストラン、ジム、プールなどの全戦略エリアの近くにビーコン装置を配置しています。

>[!NOTE]
>
>このユースケースでは、Adobe Campaign Standard を使用してメッセージを送信します。

このユースケースでは、顧客が特定のビーコンの近くを歩いたときに、リアルタイムでパーソナライズされたメッセージを送信する方法を見ていきます。

まず、ユーザーが Marlton ホテルに入ったらすぐにメッセージを送信します。 メッセージは、この 24 時間以内にメッセージが送信されていない場合に限って送信します。

次に、2 つの条件を確認します。

* このユーザーがロイヤルティメンバーでない場合は、ロイヤルティメンバーシップに参加するためのオファーメールを送信します。
* このユーザーが既にロイヤルティメンバーである場合は、部屋の予約があるかどうかを確認します。
  * そうでない場合は、宿泊料金を記載したプッシュ通知を送信します。
  * その場合は、歓迎のプッシュ通知を送信します。 そして、このユーザーが 6 時間以内にレストランに入った場合、食事が割引になるプッシュ通知を送信します。

![](../assets/journeyuc2_29.png)

この使用例では、2 つのイベントを作成する必要があります（ [このページ](../usecase/configuring-the-events.md)を参照）。

* 客がホテルに入るとシステムにプッシュされるロビービーコンイベント。
* 顧客がレストランに入るとプッシュされるレストランビーコンイベント。

2 つのデータソースへの接続を設定する必要があります（ [このページ](../usecase/configuring-the-data-sources.md)を参照）。

* ビルトインの Adobe Experience Platform データソース。2 つの条件（ロイヤルティメンバーシップと最終連絡の日付）の情報と、メッセージのパーソナライゼーション情報を取得します。
* ホテル予約システム。予約状況情報はここから取得されます。

## 前提条件 {#prerequisites}

このユースケースでは、Adobe Campaign Standard のトランザクションメッセージテンプレートを 3 つ設計しました。 イベントのトランザクションメッセージテンプレートを使用しています。 この[ページ](https://experienceleague.adobe.com/docs/campaign-standard/using/communication-channels/transactional-messaging/getting-started-with-transactional-msg.html?lang=ja)を参照してください。

Adobe Campaign Standard は、メールおよびプッシュ通知を送信するように設定されています。

Experience Cloud ID は、ホテル予約システムで顧客を識別するためのキーとして使用されます。

ビーコンの近くで検出された顧客の携帯電話から、イベントが送信されます。 このため、顧客の携帯電話から Mobile SDK にイベントを送信するモバイルアプリをデザインする必要があります。

この組織 ID に対して、カスタムの「ロイヤルティメンバー」フィールドが XDM に追加されています。
