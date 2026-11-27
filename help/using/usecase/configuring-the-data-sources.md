---
product: adobe campaign
title: データソースの設定
description: ジャーニーの高度なユースケースでデータソースを設定する方法を説明します
badge: label="レガシー" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 2cfa4397-fe8f-44b3-b219-2fd5d3bdd156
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
source-wordcount: '534'
ht-degree: 100%
---
# データソースの設定 {#concept_vml_hdy_w2b}


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_


このユースケースでは、メッセージにパーソナライゼーションデータを使用します。 また、そのユーザーがロイヤルティメンバーで、過去 24 時間に連絡されていないかどうかも確認する必要があります。 この情報は、リアルタイム顧客プロファイルデータベースに保存されています。 **技術ユーザー**&#x200B;は、Adobe Experience Platform のデータソースを設定してこれらのフィールドを取得する必要があります。

データソースの設定について詳しくは、[このページ](../datasource/about-data-sources.md)を参照してください。

1. メニューウィンドウで、「**[!UICONTROL 管理者]**」を選択します。 「**[!UICONTROL データソース]**」セクションで、「**[!UICONTROL 管理]**」をクリックします。
1. 組み込みの Adobe Experience Platform データソースを選択します。

   ![](../assets/journey23.png)

1. 事前設定済みのグループフィールドで、次のフィールドが選択されていることを確認します。

   * _person > name > firstName_
   * _person > name > lastName_
   * _personalEmail > address_

1. 「**[!UICONTROL 新しいフィールドグループを追加]**」をクリックし、「**[!UICONTROL プロファイル]**」スキーマを選択して、条件に「**ロイヤルティメンバー**」フィールドを追加します。 「**ロイヤルティメンバー**」フィールド（_customer／marlton／loyaltyMember）はカスタムフィールドで、XDM に追加されました。

   ![](../assets/journeyuc2_6.png)

1. 「**[!UICONTROL 新しいフィールドグループを追加]**」をクリックして **[!UICONTROL ExperienceEvent]** スキーマを選択し、指定した期間に送信されるメッセージの数に関する条件に応じて必要なフィールドを選択します（日付は「_タイムスタンプ_」、送信されたメッセージ数は _directMarketing／送信／値_）。

   ![](../assets/journeyuc2_7.png)

1. 「**[!UICONTROL 保存]**」をクリックします。

ホテルの予約システムに予約があるかどうかも確認する必要があります。 **技術ユーザー**&#x200B;は、このフィールドを取得するために 2 つ目のデータソースを設定する必要があります。

1. データソースのリストで、「**[!UICONTROL 追加]**」をクリックして新しい外部データソースを追加し、ホテル予約システムへの接続を定義します。

   ![](../assets/journeyuc2_9.png)

1. データソースの名前と外部サービスの URL を入力します（例：_https://marlton.com/reservation_）。

   >[!CAUTION]
   >
   >セキュリティ上の理由から、HTTPS の使用を強くお勧めします。

1. 外部サービスの設定に応じて認証を&#x200B;**[!UICONTROL 認証なし]**、**[!UICONTROL 基本]**、**[!UICONTROL カスタム]**、**[!UICONTROL API キー]**&#x200B;のいずれかに設定します。 この例では、タイプに「Basic」を選択し、API 呼び出しのユーザー名とパスワードを指定します。

   ![](../assets/journeyuc2_10.png)

1. 「**[!UICONTROL 新しいフィールドグループを追加]**」をクリックして、取得する情報と API パラメーターを定義します。 この例では、パラメーター（ID）は 1 つだけなので、次の情報を含む 1 つのフィールドグループを作成する必要があります。

   * **[!UICONTROL メソッド]**：POST または GET メソッドを選択します。 この場合は、GET メソッドを選択します。
   * **[!UICONTROL 応答ペイロード]**：「**[!UICONTROL ペイロード]**」フィールド内をクリックし、ペイロードの例を貼り付けます。 フィールドタイプが正しいことを確認します。 API が呼び出されるたびに、ペイロードの例に含まれるすべてのフィールドが取得されます。 この例では、ペイロードには予約ステータスのみが含まれます。

   ```
   {
       "reservation" : true
   }
   ```

   * **[!UICONTROL 動的な値]**：例では、各顧客の識別に使用するキーに対応するパラメーター（「id」）を入力します。 このパラメーターの値は、ジャーニーで定義されます。

   ![](../assets/journeyuc2_11.png)

1. 「**[!UICONTROL 保存]**」をクリックします。

   データソースが設定され、ジャーニーで使用できる状態になりました。
