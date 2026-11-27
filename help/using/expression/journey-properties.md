---
product: adobe campaign
title: ジャーニーのプロパティ
description: ジャーニーのプロパティについて説明します
badge: label="レガシー" type="Informative"
feature: Journeys
role: Developer
level: Experienced
exl-id: 798e4207-5bef-4002-9c1f-608bb6243e43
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
source-wordcount: '643'
ht-degree: 100%
---
# ジャーニーのプロパティ属性 {#journey-properties}


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_


高度な式エディターでは、イベントカテゴリやデータソースカテゴリの下に&#x200B;**ジャーニーのプロパティ**&#x200B;カテゴリがあります。 このカテゴリには、特定のプロファイルのジャーニーに関連するテクニカルフィールドが含まれています。 これは、ジャーニー ID や発生した特定のエラーなど、システムによってライブジャーニーから取得される情報です。

>[!NOTE]
>
>ジャーニーのプロパティ属性は、シンプルな式エディターでも使用できます。 この[節](../building-journeys/condition-activity.md#about_condition)を参照してください

![](../assets/journey-properties.png)

例えば、次の情報が表示されます。

* ジャーニーのバージョン：ジャーニー UID、ジャーニーバージョン UID、インスタンス UID など。
* エラー：データ取得、アクション実行など。
* 現在のステップ、前回のステップなど。
* 破棄されたプロファイル

これらのフィールドを使用して式を作成できます。 ジャーニーの実行中、これらの値はジャーニーから直接取得されます。

ユースケースの例を次に示します。

* **破棄されたプロファイルをログに記録**：キャップルールによってメッセージから除外されたすべてのプロファイルを、ログに記録するためにサードパーティシステムに送信できます。 それには、タイムアウトおよびエラーの場合にパスを設定し、特定のエラータイプに基づいてフィルタリングするための条件を追加します。例えば、「キャップルールでユーザーを廃棄する」などです。 その後、カスタムアクションを使用して、破棄されたプロファイルをサードパーティシステムにプッシュできます。

* **エラーが発生した場合にアラートを送信**：メッセージでエラーが発生するたびに、サードパーティシステムに通知を送信できます。 それには、エラーが発生した場合のパスを設定し、条件とカスタムアクションを追加します。 例えば、発生したエラーの説明を記載した通知を Slack チャネルで送信できます。

* **レポートでエラーを絞り込み**：エラーメッセージのパスを 1 つだけ用意するのではなく、エラータイプごとに条件を定義できます。 これにより、レポートを詳細化し、すべてのエラータイプのデータを表示できます。

## フィールドの一覧 {#journey-properties-fields}

| カテゴリ | フィールド名 | ラベル | 説明 |
|---|---|---|------------|
| ジャーニーバージョン | journeyUID | ジャーニー識別子 | |
| | journeyVersionUID | ジャーニーバージョン識別子 | |
| | journeyVersionName | ジャーニーバージョン名 | |
| | journeyVersionDescription | ジャーニーバージョンの説明 | |
| | journeyVersion | ジャーニーバージョン | |
| ジャーニーインスタンス | instanceUID | ジャーニーインスタンス識別子 | インスタンスの ID |
| | externalKey | 外部キー | ジャーニーをトリガーする個人識別子 |
| | organizationId | 組織識別子 | ブランドの組織 |
| | sandboxName | サンドボックス名 | サンドボックスの名前 |
| ID | profileId | プロファイル ID 識別子 | ジャーニー内のプロファイルの識別子 |
| | 名前空間 | プロファイル ID 名前空間 | ジャーニー内のプロファイルの名前空間（例：ECID） |
| 現在のノード | currentNodeId | 現在のノード識別子 | 現在のアクティビティ（ノード）の識別子 |
| | currentNodeName | 現在のノード名 | 現在のアクティビティ（ノード）の名前 |
| 前のノード | previousNodeId | 前のノード識別子 | 前のアクティビティ（ノード）の識別子 |
| | previousNodeName | 前のノード名 | 前のアクティビティ（ノード）の名前 |
| エラー | lastNodeUIDInError | エラーの最後のノード識別子 | エラーが発生した最新のアクティビティ（ノード）の識別子 |
| | lastNodeNameInError | エラーの最後のノード名 | エラーが発生した最新のアクティビティ（ノード）の名前 |
| | lastNodeTypeInError | エラーの最後のノードタイプ | エラーが発生した最新のアクティビティ（ノード）のエラータイプ。 考えられるタイプは次のとおりです。<ul><li>イベント：イベント、反応、SQ（例：セグメントの選定）</li><li>フロー制御：終了、条件、待機</li><li>アクション：ACS アクション、ジャンプ、カスタムアクション</li></ul> |
| | lastErrorCode | 前回のエラーコード | エラーが発生した最新のアクティビティ（ノード）のエラーコード。 考えられるエラーは次のとおりです。 <ul><li>HTTP エラーコード</li><li>キャップ</li><li>タイムアウト</li><li>エラー（例：予期しないエラーが発生した場合のデフォルト。 発生すべきでないか、きわめて稀にしか発生しない）</li></ul> |
| | lastExecutedActionErrorCode | 前回実行されたアクションのエラーコード | エラーの最新アクションのエラーコード |
| | lastDataFetchErrorCode | 前回のデータ取得エラーコード | データソースからの最新のデータ取得のエラーコード |
| 時間 | lastActionExecutionElapsedTime | 前回のアクション実行の経過時間 | 最新のアクションの実行に費やした時間 |
| | lastDataFetchElapsedTime | 前回のデータ取得の経過時間 | データソースからの最新のデータ取得の実行に費やした時間 |
