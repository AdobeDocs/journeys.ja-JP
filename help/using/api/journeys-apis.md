---
product: adobe campaign
title: ジャーニー API の基本を学ぶ
description: ジャーニー API の詳細について説明します
products: journeys
badge: label="レガシー" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: a5dd3d23-c820-4ab7-bc6c-b1dcfe15022c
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
source-wordcount: '926'
ht-degree: 87%
---
# ジャーニー API の基本を学ぶ


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_


## Capping API とThrottling API について

データソースやアクションを設定する際は、システムへの接続を確立して、ジャーニーで使用する追加情報を取得するか、メッセージや API 呼び出しを送信します。

ジャーニー API では 1 秒あたり最大 5000 イベントをサポートしていますが、一部の外部システムや API は同等のスループットを持たない場合があります。 これらのシステムに対する過負荷を防止するために、**Capping** API と&#x200B;**Throttling** API を使用して、1 秒あたりに送信されるイベントの数をキャップできます。

API 呼び出しがジャーニーによって実行されるたびに、API エンジンを通過します。 API で設定されたキャップに達すると、Capping API を使用している場合は呼び出しが拒否され、Throttling API を使用している場合は最大 6 時間キューに入れられて、受信した順序でできるだけ早く処理されます。

例えば、外部システムに対して 1 秒あたり 100 呼び出しまで、というキャップルールまたはスロットルルールを定義したとします。 システムは、10 件の異なるジャーニーでカスタムアクションによって呼び出されます。 1 つのジャーニーで 1 秒間に 200 件の呼び出しを受け取った場合、使用可能な 100 個のスロットを使用し、残りの 100 個のスロットを破棄するかキューに入れます。 最大レートを超えたので、他の 9 つのジャーニーにはスロットは残りません。 この精度は、外部システムを過負荷やクラッシュから保護するのに役立ちます。

>[!IMPORTANT]
>
>**キャップルール**&#x200B;は、特定のエンドポイント（呼び出された URL）に対してサンドボックスレベルで設定されますが、そのサンドボックスのすべてのジャーニーに対してグローバルに適用されます。
>
>**スロットルルール**&#x200B;は、特定のエンドポイントに対して実稼動サンドボックスでのみ設定されますが、すべてのサンドボックスのすべてのジャーニーにグローバルに適用されます。 組織ごとに 1 つのスロットル設定のみを指定できます。

これらの API の操作方法について詳しくは、次の節を参照してください。

* [Capping API](capping.md)
* [Throttling API](throttling.md)

どちらの API についても、[こちら](https://adobedocs.github.io/JourneyAPI/docs/)から入手可能な Swagger ファイルにも記述されています。

## データソースとカスタムアクションの処理能力 {#capacity}

**外部データソース**&#x200B;の場合、1 秒あたりの最大呼び出し回数は 15 に制限されています。 この上限を超えると、使用中の API に応じて、追加の呼び出しは破棄されるかキューに入れられます。 アドビに連絡してエンドポイントを許可リストに追加してもらうことにより、プライベート外部データソースについてこの上限を増やすことができますが、これはパブリック外部データソースの場合に選択できるオプションではありません。 * [データソースの設定方法についてはこちらを参照してください](../datasource/about-data-sources.md)。

>[!NOTE]
>
>データソースで、データソースで使用されているものとは異なるエンドポイントを持つカスタム認証を使用する場合は、アドビに連絡して、そのエンドポイントも許可リストに含める必要があります。

**カスタムアクション**&#x200B;の場合は、外部 API の処理能力を評価しておく必要があります。 例えば、Journey Optimizer が 1 秒あたり 1000 件の呼び出しを送信しているのに対して、システムが 1 秒あたり 100 件の呼び出ししかサポートできない場合、システムが飽和状態にならないようにキャップ設定またはスロットル設定を定義する必要があります。 [詳しくは、アクションの設定方法を参照してください](../action/action.md)

## API アクセスのセットアップ {#api}

これらのAPIを[!DNL Journey Orchestration] インスタンスで使用するには、AdobeI/O コンソールを使用する必要があります。[!DNL Journey Orchestration] API アクセスは、次の手順で設定します。 これらの各手順について詳しくは、[Adobe I/O のドキュメント](https://www.adobe.io/authentication/auth-methods.html#!AdobeDocs/adobeio-auth/master/AuthenticationOverview/ServiceAccountIntegration.md)を参照してください。

>[!CAUTION]
>
>Adobe I/O で証明書を管理するには、組織の<b>システム管理者</b>権限または Admin Console の[開発者アカウント](https://helpx.adobe.com/jp/enterprise/using/manage-developers.html)があることを確認してください。

1. **電子証明書があることを確認するか**、必要に応じて作成します。 証明書に記載されている公開鍵と秘密鍵は、以降の手順で必要になります。
1. Adobe I/O で **[!DNL Journey Orchestration] サービスへの新しい統合を作成**&#x200B;し、設定します。 [!DNL Journey Orchestration] および Adobe Experience Platform には、製品プロファイルへのアクセスが必要です。 次に、資格情報を生成します（API キー、クライアントシークレットなど）。

>[!CAUTION]
>
>アクセストークンを生成するJWT メソッドは非推奨（廃止予定）になりました。 すべての新しい統合は、[OAuth サーバー間の認証方法](https://experienceleague.adobe.com/docs/experience-platform/landing/platform-apis/api-authentication.html?lang=ja#select-oauth-server-to-server)を使用して作成する必要があります。 また、アドビでは、既存の統合を OAuth 方法に移行することをお勧めします。
>
>次の重要なドキュメントを参照してください。
>[JWTからOAuth](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/migration/)へのアプリケーションの移行ガイド
>[OAuth](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/implementation/)を使用する新規および古いアプリケーションの実装ガイド
>[OAuth サーバー間の資格情報メソッドを使用する利点](https://developer.adobe.com/developer-console/docs/guides/authentication/ServerToServerAuthentication/migration/#why-oauth-server-to-server-credentials)

サービス間のセキュアな Adobe I/O API セッションを確立するには、アドビサービスへのすべてのリクエストで、以下の情報を Authorization ヘッダーに含める必要があります。

```
curl -X GET https://journey.adobe.io/authoring/XXX \
 -H 'Authorization: Bearer <ACCESS_TOKEN>' \
 -H 'x-api-key: <API_KEY>' \
 -H 'x-gw-ims-org-id: <ORGANIZATION>'
```

* **&lt;ORGANIZATION>**：これは個人の組織 ID で、インスタンスごとに 1 つの組織 ID がアドビから提供されます。 組織 ID の値を取得するには、管理者またはアドビの技術担当者にお問い合わせください。 また、新しい統合を作成する際に、ライセンスリストで Adobe I/O に取得することもできます（[Adobe I/O のドキュメント](https://www.adobe.io/authentication/auth-methods.html#!AdobeDocs/adobeio-auth/master/AuthenticationOverview/ServiceAccountIntegration.md)を参照してください）。

* **&lt;ACCESS_TOKEN>**：個人用アクセストークン

* **&lt;API_KEY>**：個人用 API キーです。 [!DNL Journey Orchestration] サービスへの新しい統合を作成した後、Adobe I/O で提供されます。
