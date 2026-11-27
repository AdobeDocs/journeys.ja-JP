---
product: adobe campaign
title: イベントの設定
description: ジャーニーの高度なユースケースでイベントを設定する方法を説明します
badge: label="レガシー" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 90139c72-8fae-4e6e-a79b-7c510f41fe38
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
source-wordcount: '458'
ht-degree: 100%
---
# イベントの設定 {#concept_sbp_5cy_w2b}


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_


このシナリオでは、ユーザーが Marlton のホテルやレストランに入るたびにイベントを受け取るようにします。 **技術ユーザー**&#x200B;は、ジャーニーでシステムがリッスンする 2 つのイベントを設定する必要があります。

イベントの設定について詳しくは、[このページ](../event/about-events.md)を参照してください。

1. トップメニューで、「**[!UICONTROL イベント]**」タブをクリックし、「**[!UICONTROL 追加]**」をクリックして新しいイベントを作成します。

   ![](../assets/journeyuc1_1.png)

1. スペースや特殊文字を使用しない名前を入力します（例：LobbyBeacon）。

   ![](../assets/journeyuc2_1.png)

1. 次に、スキーマを選択し、このイベントに対して想定されるペイロードを定義します。 必要なフィールドは、XDM 正規化モデルから選択します。 リアルタイム顧客プロファイルデータベース内の個人を識別するには、Experience Cloud ID が必要です：&quot;endUserIDs > _experience > mcid > id&quot;。

   プッシュメッセージを送信するには、登録トークンも必要です（_experience／キャンペーン／メッセージ／プロファイル／pushNotificationTokens／トークン）。

   このイベントに対して ID が自動的に生成されます。 この ID は、「**[!UICONTROL eventID]**」フィールド（_experience／キャンペーン／オーケストレーション／eventID）に格納されています。 イベントをプッシュするシステムでは ID を生成せず、ペイロードプレビューにある ID を使用する必要があります。 このユースケースでは、この ID を使用してビーコンの場所を識別します。 人がロビービーコンの近くを歩くたびに、この特定のイベント ID を含むイベントが送信されます。 同じ原則がレストランビーコンのイベントにも当てはまります。 これによってシステムが、イベント送信をトリガーしたビーコンを特定できるようになります。

   ![](../assets/journeyuc2_2.png)

   >[!NOTE]
   >
   >フィールドのリストは、スキーマによって異なります。 スキーマ定義によっては、一部のフィールドが必須となっており、事前に選択されている場合があります。

1. 名前空間を選択する必要があります。 名前空間は、スキーマのプロパティに基づいて事前に選択されます。 あらかじめ選択されているものを、選択したままにすることができます。 名前空間の詳細については、[このページ](../event/selecting-the-namespace.md)を参照してください。

   ![](../assets/journeyuc2_4.png)

1. キーは、スキーマのプロパティと選択された名前空間に基づいて事前に選択されます。 そのままにしても構いません。

   ![](../assets/journeyuc2_4bis.png)

1. 「**[!UICONTROL 保存]**」をクリックします。

1. **[!UICONTROL ペイロードを表示]**&#x200B;アイコンをクリックして、システムが想定するペイロードをプレビューし、イベント送信の担当者と共有します。  このペイロードは、Mobile Services 管理コンソールのポストバックで設定する必要があります。

   ![](../assets/journeyuc2_5.png)

同様に、「RestaurantBeacon」イベントを作成します。 2 つのビーコンイベントが作成され、ジャーニーで使用できるようになりました。 次に、想定されたペイロードをストリーミング取り込み API のエンドポイントに送信できるように、モバイルアプリケーションを設定する必要があります。 [このページ](../event/additional-steps-to-send-events-to-journey-orchestration.md)を参照してください。
