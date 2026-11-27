---
product: adobe campaign
title: イベントの作成
description: イベントの作成方法
badge: label="レガシー" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 2ae8854a-c3e7-469d-9f89-25b54bc3e894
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
source-wordcount: '625'
ht-degree: 80%
---
# 新しいイベントの作成 {#section_tbk_5qt_pgb}


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_


新しいイベントを設定する主な手順は次のとおりです。

1. トップメニューで、「**[!UICONTROL イベント]**」タブをクリックします。 イベントのリストが表示されます。 インターフェイスについて詳しくは、[このページ &#x200B;](../about/user-interface.md)を参照してください。

   ![](../assets/journey5.png)

1. 新しいイベントを作成するには、「**[!UICONTROL 追加]**」をクリックします。 画面の右側にイベント設定パネルが開きます。 イベントの名前を入力します。 説明を追加することもできます。

   ![](../assets/journey6.png)

   >[!NOTE]
   >
   >スペースや特殊文字は使用しないでください。 30 文字以内にしてください。

1. 「**[!UICONTROL イベント ID タイプ]**」フィールドで、使用するイベントタイプを選択します。

   ![](../assets/journey6bis.png)

   * **ルールベース**&#x200B;イベント：このタイプのイベントでは、eventID は生成されません。 「**イベント ID条件**」フィールドでは、ジャーニーをトリガーする関連イベントを識別するためにシステムが使用するルールを定義するだけです。 このルールは、イベントペイロードで使用可能な任意のフィールドに基づくことができます。例えば、プロファイルの場所や、プロファイルの買い物かごに追加された項目数などです。

   * **システム生成** イベント：このタイプにはeventIDが必要です。 このeventID フィールドは、イベントの作成時に自動的に生成され、ペイロードプレビューに追加されます。 イベントをプッシュするシステムでは、ID を生成せずに、ペイロードプレビューにある ID を渡す必要があります。 [この節](../event/previewing-the-payload.md)を参照してください。

   >[!NOTE]
   >
   >イベントタイプについて詳しくは、[このセクション &#x200B;](../event/about-events.md)を参照してください。
1. このイベントを使用しているジャーニーの数は、**[!UICONTROL 使用されている場所]**&#x200B;フィールドに表示されます。 「**[!UICONTROL ジャーニーを表示]**」アイコンをクリックすると、このイベントを使用しているジャーニーのリストを表示できます。
1. スキーマフィールドとペイロードフィールドを定義します。ここで、[!DNL Journey Orchestration] が受信するイベント情報（通常はペイロードと呼ばれる）を選択します。 その後、この情報をジャーニーに使うことができます。 [このページ](../event/defining-the-payload-fields.md)を参照してください。
   >[!NOTE]
   >
   >**[!UICONTROL システム生成]**&#x200B;タイプを選択した場合は、eventID タイプが Mixin のスキーマのみを使用できます。 **[!UICONTROL ルールベース]**&#x200B;タイプを選択した場合は、すべてのエクスペリエンスイベントのスキーマを使用できます。

1. ルールベースのイベントの場合は、「**[!UICONTROL イベント ID 条件]**」フィールド内でクリックします。 簡単な式エディターを使用して、ジャーニーをトリガーするイベントを識別するためにシステムが使用する条件を定義します。
   ![](../assets/alpha-event6.png)

   この例では、プロファイルの市に基づいて条件を作成しました。 つまり、この条件（**[!UICONTROL City]** フィールドと&#x200B;**[!UICONTROL Paris]** フィールド）に一致するイベントを受け取ると、システムは常にJourney Orchestrationに渡します。

   >[!NOTE]
   >
   >**[!UICONTROL イベント ID 条件]**&#x200B;を定義する際に、高度な式エディターは使用できません。 シンプルな式エディターでは、すべての演算子が使用できるわけではなく、データタイプに応じて異なります。 例えば、文字列タイプのフィールドには、「次を含む」または「次と等しい」を使用できます。

1. 名前空間を追加します。 この手順はオプションですが、名前空間を追加すると、リアルタイム顧客プロファイルサービスに保存されている情報を活用できるため、推奨されています。 イベントのキーのタイプを定義します。 [このページ](../event/selecting-the-namespace.md)を参照してください。
1. キーを定義します。ペイロードフィールドからフィールドを選択するか、イベントに関連付けられた人物を識別する数式を定義します。 このキーは、名前空間を選択すると自動的に設定されます（編集は可能）。 [!DNL Journey Orchestration]では、名前空間に対応するキーが選択されます（例：電子メール名前空間を選択した場合、電子メールキーが選択されます）。 [このページ](../event/defining-the-event-key.md)を参照してください。
1. 「**[!UICONTROL 保存]**」をクリックします。

   ![](../assets/journey7.png)

   イベントが設定され、ジャーニーで使用できる状態になりました。 イベントを受信するには追加の設定手順が必要です。 [このページ](../event/additional-steps-to-send-events-to-journey-orchestration.md)を参照してください。
