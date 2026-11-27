---
product: adobe campaign
title: イベントについて
description: イベントについて学ぶ
badge: label="レガシー" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 2115ab1d-1084-4429-8315-0357c8525c47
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
source-wordcount: '465'
ht-degree: 100%
---
# 一般原則 {#concept_gfj_fqt_52b}


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_



>[!CONTEXTUALHELP]
>id="jo_events"
>title="イベントについて"
>abstract="イベントは人物と結び付いています。 人物の行動や、人物とのつながりで発生する事象に関連しています。 [!DNL Journey Orchestration] はジャーニーでこのイベントをリッスンして、次の最適なアクションを編成します。"

イベントは人物と結び付いています。 イベントは、人の行動（例えば、製品の購入、ショップへの訪問、web サイトからの離脱など）、 人物にリンクして発生した事象（10000 ロイヤルティポイントに到達など）と関連しています。 [!DNL Journey Orchestration] はジャーニーでこのイベントをリッスンして、次の最適なアクションを編成します。

この設定は&#x200B;**必須**&#x200B;です。[!DNL Journey Orchestration] はイベントをリッスンするように設計されており、常に&#x200B;**技術ユーザー**&#x200B;が実行します。

イベントの設定を使用すると、[!DNL Journey Orchestration] がイベントとして受け取る情報を定義できます。 1 つのジャーニーの異なる手順で複数のイベントを使用できます。また、同じイベントを複数のジャーニーで使用できます。

ドラフトジャーニーまたはライブジャーニーで使用されるイベントを編集する場合、名前と説明の変更およびペイロードフィールドの追加のみが可能です。 ジャーニーの中断を避けるために、ドラフトジャーニーやライブジャーニーの編集は厳しく制限されています。

次の 2 種類のイベントを定義できます。

* **ルールベース**&#x200B;イベント：このタイプのイベントでは、eventID は生成されません。 簡単な式エディターを使用して、システムがジャーニーをトリガーする関連イベントの特定に使用するルールを定義します。 このルールは、イベントペイロードで使用可能な任意のフィールドに基づくことができます。例えば、プロファイルの場所や、プロファイルの買い物かごに追加された項目数などです。

  >[!CAUTION]
  >
  >キャップルールは、ルールベースのイベントに対して定義されています。 ジャーニーが処理できる対象イベントの数を、特定の組織（ORG）で 1 秒あたり 5,000 個に制限します。 これは Journey Orchestration の SLA に対応しています。 この[ページ](https://helpx.adobe.com/jp/legal/product-descriptions/journey-orchestration.html)を参照してください。

* **システム生成**&#x200B;イベント：このイベントでは eventID が必要です。 eventID フィールドは、イベントの作成時に自動的に生成されます。 イベントをプッシュするシステムでは、ID を生成せずに、ペイロードプレビューにある ID を渡す必要があります。

Journey Orchestration では、イベントを Adobe Experience Platform にストリーミングまたはバッチ処理する必要があります。 このデータは、必ずしもリアルタイムのプロファイルに移動する必要はありません。 イベントを別のジャーニーでセグメント化や参照に使用する場合は、プロファイルのデータセットを有効にすることをお勧めします。

イベントの作成方法については、この[ページ](../event/about-creating.md)を参照してください。
