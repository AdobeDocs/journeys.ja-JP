---
product: adobe campaign
title: Adobe Campaignの操作
description: Adobe Campaignのアクションについて詳しく見る
badge: label="レガシー" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: c7e08542-fde8-4072-a697-42d35d6c58ba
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
source-wordcount: '378'
ht-degree: 48%
---
# Adobe Campaign Standard の使用 {#using_adobe_campaign_standard}


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_


Adobe Campaign Standard のトランザクションメッセージング機能を使用して、メール、プッシュ通知、SMS を送信できます。

[!DNL Journey Orchestration]には、Adobe Campaign Standardへの接続を許可する、すぐに使用できるアクションが付属しています。

Journey Orchestrationで使用するには、Campaign Standard トランザクションメッセージとその関連イベントを公開する必要があります。 イベントが公開されていてもメッセージが公開されていない場合、Journey Orchestration インターフェイスには表示されません。 メッセージが公開されているが、関連するイベントが公開されていない場合、Journey Orchestration インターフェイスに表示されますが、使用できません。

>[!NOTE]
>
>5分あたり4,000回の呼び出しのキャッピングルールは、Adobe Campaign Standard統合が設定されるとすぐに、Adobe Campaign Standard アクションに対して自動的に定義されます。 これは、Adobe Campaign Standard Transactional Messagingの正式な規模に相当します。
>
>トランザクションメッセージ SLA の詳細については、[Adobe Campaign Standard 製品説明](https://helpx.adobe.com/jp/legal/product-descriptions/campaign-standard.html)を参照してください。

次に、設定手順を示します。

1. **[!UICONTROL アクション]** リストから、組み込みの&#x200B;**[!UICONTROL AdobeCampaignStandard]** アクションをクリックします。 画面の右側にアクション設定パネルが開きます。

   ![](../assets/actioncampaign.png)

1. Adobe Campaign Standard インスタンスの URL をコピーし、「**[!UICONTROL URL]**」フィールドにペーストします。

1. 「**[!UICONTROL インスタンス URL をテスト]**」をクリックし、インスタンスの有効性をテストします。

   >[!NOTE]
   >
   >このテストでは、次のことを検証します。
   >
   >ホストは「.campaign.adobe.com」、「.campaign-sandbox.adobe.com」、「.campaign-demo.adobe.com」、「.ats.adobe.com」または「.adls.adobe.com」です。
   >
   >https で始まる URL
   >
   >このAdobe Campaign Standard インスタンスに関連付けられている組織は、Journey Orchestrationの組織と同じです。

ジャーニーをデザインする際に、**[!UICONTROL アクション]** カテゴリで3つのアクションを使用できます：**[!UICONTROL 電子メール]**、**[!UICONTROL プッシュ]**、**[!UICONTROL SMS]** （[Adobe Campaign アクションの使用](../building-journeys/using-adobe-campaign-actions.md)を参照）。 **反応イベント**&#x200B;では、メッセージのクリックや開封などの際に反応することもできます（[反応イベント &#x200B;](../building-journeys/reaction-events.md)を参照）。

![](../assets/journey58.png)

サードパーティのシステムを使用してメッセージを送信する場合は、カスタムアクションを追加および設定する必要があります。 [カスタムアクション設定について](../action/about-custom-action-configuration.md)を参照してください。
