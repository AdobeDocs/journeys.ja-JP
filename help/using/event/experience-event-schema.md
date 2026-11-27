---
product: adobe campaign
title: Journey Orchestration EventsのExperienceEvent スキーマについて
description: Journey Orchestration EventsのExperienceEvent スキーマについて説明します
badge: label="レガシー" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: ffec0d42-8632-4806-97df-da2a2372ca53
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
source-wordcount: '787'
ht-degree: 77%
---
# [!DNL Journey Orchestration] イベントの ExperienceEvent スキーマについて


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_



[!DNL Journey Orchestration] イベントは、ストリーミング取り込みを介してAdobe Experience Platformに送信されるXDM エクスペリエンスイベントです。

したがって、[!DNL Journey Orchestration]のイベントを設定するための重要な前提条件は、Adobe Experience Platform Experience Data Model （またはXDM）と、XDM Experience Event スキーマの作成方法、およびXDM形式のデータをAdobe Experience Platformにストリーミングする方法に精通していることです。

## [!DNL Journey Orchestration] イベントのスキーマ要件

[!DNL Journey Orchestration]のイベントを設定する最初の手順は、イベントを表すために定義されたXDM スキーマと、Adobe Experience Platform上のイベントのインスタンスを記録するために作成されたデータセットを持つようにすることです。 イベント用データセットは必ずしも必要ではありませんが、特定のデータセットにイベントを送信すると、ユーザーのイベント履歴を保持して後から参照および分析できるので便利です。 イベントに適したスキーマとデータセットがまだ存在しない場合は、両方のタスクをAdobe Experience Platform web インターフェイスで実行できます。

![](../assets/schema1.png)

[!DNL Journey Orchestration] イベントに使用される XDM スキーマは、以下の要件を満たす必要があります。

* スキーマは、XDM ExperienceEvent クラスである必要があります。

  ![](../assets/schema2.png)

* システム生成イベントの場合、スキーマにオーケストレーション eventID Mixin を含める必要があります。 [!DNL Journey Orchestration] はこのフィールドを使用して、ジャーニーで使用されるイベントを識別します。

  ![](../assets/schema3.png)

* イベントの件名を識別するための ID フィールドを宣言します。 ID が指定されていない場合は、ID マップを使用できます。 この方法は推奨されません。

  ![](../assets/schema4.png)

* このデータを後からジャーニーで参照できるようにする場合は、プロファイルのスキーマとデータセットをマークします。

  ![](../assets/schema5.png)

  ![](../assets/schema6.png)

* ユーザーに関する情報、イベントの生成元のデバイス、場所、イベントに関連するその他の有意義な状況など、イベントに含めたいその他のコンテキストデータを取り込むためのデータフィールドを自由に含めることができます。

  ![](../assets/schema7.png)

  ![](../assets/schema8.png)

## スキーマ間の関係の活用{#leverage_schema_relationships}

Adobe Experience Platform では、あるデータセットを別のデータセットの参照テーブルとして使用するために、スキーマ間の関係を定義できます。

ブランドデータモデルに、購入をキャプチャするスキーマがあるとします。 また、製品カタログのスキーマもあります。 購入スキーマで製品 ID をキャプチャし、関係を使用して、製品カタログからより完全な製品詳細を検索できます。 これにより、例えばノートパソコンを購入したすべての顧客を対象としたセグメントを作成することができます。その際、すべてのノートパソコン ID を明示的にリストアップしたり、トランザクションシステムで製品の詳細をすべてキャプチャしたりする必要はありません。

関係を定義するには、ソーススキーマに専用のフィールド（この場合は購入スキーマの製品 ID フィールド）が必要です。 このフィールドは、宛先スキーマの製品 ID フィールドを参照している必要があります。 プロファイルのソーステーブルと宛先テーブルを有効にし、宛先スキーマには、プライマリ ID として定義されたその共通フィールドが必要です。

ここでは、製品 ID をプライマリ ID として定義したプロファイルに有効な製品カタログスキーマを示します。

![](../assets/schema9.png)

ここでは、製品 ID フィールドで定義された関係を持つ購入スキーマを示します。

![](../assets/schema10.png)

>[!NOTE]
>
>スキーマ間の関係について詳しくは、[Experience Platform ドキュメント](https://experienceleague.adobe.com/docs/platform-learn/tutorials/schemas/configure-relationships-between-schemas.html?lang=ja)を参照してください。

Journey Orchestrationでは、リンクされたテーブルのすべてのフィールドを活用できます。

* 単一イベントを設定する場合：[詳細情報](../event/experience-event-schema.md#unitary_event_configuration)
* ジャーニーで条件を使用する場合：[詳細情報](../event/experience-event-schema.md#journey_conditions_using_event_context)
* カスタムアクションをパーソナライズする場合：[詳細情報](../event/experience-event-schema.md#custom_action_personalization_with_journey_event_context)

### 単一イベントの設定{#unitary_event_configuration}

リンクされたスキーマフィールドは、次の場合に単一イベントの設定で使用できます。

* イベント設定画面でイベントスキーマフィールドを参照する場合
* システム生成イベントの条件を定義する場合

![](../assets/schema11.png)

リンクされたフィールドは次の場所では使用できません。

* イベントキー式
* イベント ID 条件（ルールベースのイベント）

単一イベントの設定方法については、この[ページ](../event/about-creating.md)を参照してください。

### イベントコンテキストを使用したジャーニー条件{#journey_conditions_using_event_context}

条件作成のジャーニー（式エディター）で使用するイベントにリンクした参照テーブルのデータを使用できます。

式エディターでジャーニーに条件を追加し、式を編集し、イベントノードを展開します。

![](../assets/schema12.png)

ジャーニー条件の定義方法については、この[ページ](../building-journeys/condition-activity.md)を参照してください。

### ジャーニーイベントコンテキストによるアクションパーソナライゼーション{#custom_action_personalization_with_journey_event_context}

リンクされたフィールドは、ジャーニーアクションアクティビティのアクションパラメーターを設定するときに使用できます。

![](../assets/schema13.png)

カスタムアクションの使用方法については、この[ページ](../building-journeys/using-custom-actions.md)を参照してください。

