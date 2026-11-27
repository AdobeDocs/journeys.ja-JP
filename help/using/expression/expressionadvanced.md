---
product: adobe campaign
title: 高度な式エディターについて
description: 高度な式の作成方法を学ぶ
badge: label="レガシー" type="Informative"
feature: Journeys
role: Developer
level: Experienced
exl-id: f6f0004d-8a33-4671-9c16-e56edfe2a45e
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
source-wordcount: '619'
ht-degree: 100%
---
# 高度な式エディターについて {#concept_uyj_trt_52b}


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_


高度な式エディターを使用すると、インターフェイスの様々な画面で高度な式を作成できます。 例えば、ジャーニーを設定して使用する場合や、データソース条件を定義する場合に、式を作成できます。
また、特定のデータ操作が必要なアクションパラメーターを定義する必要がある場合にも利用できます。 イベントから取得したデータやデータソースから取得した追加情報を活用できます。 ジャーニーでは、表示されるイベントフィールドリストは状況に応じて異なり、ジャーニーに追加されるイベントに応じて変化します。

高度な式エディターには、値を操作し、特にニーズに合った式を定義できる一連のビルトインの関数と演算子が用意されています。 また、高度な式エディターを使用すると、外部データソースパラメーターの値を定義したり、エクスペリエンスイベントなどのマップフィールドやコレクションを操作したりできます。

![](../assets/journey65.png)

_高度な式エディターのインターフェイス_

高度な式エディターは、次の目的で使用できます。

* データソースとイベント情報に関する[高度な条件](../building-journeys/condition-activity.md#about_condition)の作成
* カスタム[待機アクティビティ](../building-journeys/wait-activity.md#custom)の定義
* アクションパラメーターのマッピングの定義

可能な場合は、**[!UICONTROL 詳細設定モード]**／**[!UICONTROL シンプルモード]**&#x200B;ボタンを使用して 2 つのモードを切り替えることができます。 シンプルモードについては[ここ](../building-journeys/condition-activity.md#about_condition)で説明されています。

>[!NOTE]
>
>条件は、単純な式エディターまたは高度な式エディターで定義できます。 常にブール型を返します。
>
>アクションパラメーターは、フィールドを選択するか、高度な式エディターを使用して定義できます。 式に応じて特定のデータタイプを返します。

## 高度な式エディターへのアクセス {#section_fdz_4nj_cjb}

高度な式エディターには、様々な方法でアクセスできます。

* データソース条件を作成した場合は、**[!UICONTROL 詳細設定モード]**&#x200B;をクリックして高度なエディターにアクセスできます。

  ![](../assets/journeyuc2_33.png)

* カスタムタイマーを作成すると、高度なエディターが直接表示されます。
* アクションパラメーターをマッピングする場合、**[!UICONTROL 詳細設定モード]**&#x200B;をクリックします。

## インターフェイスの概要{#section_otq_tnj_cjb}

この画面では、式を手動で記述できます。

![](../assets/journey70.png)

画面の左側には、使用可能なフィールドと関数が表示されます。

* **[!UICONTROL イベント]**：インバウンドイベントから受信したフィールドの 1 つを選択します。 表示されるイベントフィールドリストは状況に応じて異なり、ジャーニーに追加されるイベントに応じて変化します。 [詳細情報](../event/about-events.md)
* **[!UICONTROL セグメント]**：**[!UICONTROL セグメントの選定]**&#x200B;イベントをドロップした場合は、使用するセグメントを式で選択します。 [詳細情報](../segment/using-a-segment.md)
* **[!UICONTROL データソース]**：データソースのフィールドグループにあるフィールドリストから選択します。 [詳細情報](../datasource/about-data-sources.md)
* **[!UICONTROL ジャーニーのプロパティ]**：このセクションでは、特定のプロファイルのジャーニーに関連するテクニカルフィールドが再グループ化されます。 [詳細情報](../expression/journey-properties.md)
* **[!UICONTROL 関数]**：複雑なフィルタリングを実行できるビルトインの関数のリストから選択します。 関数はカテゴリ別に整理されています。 [詳細情報](../expression/functions.md)

![](../assets/journey65.png)

オートコンプリートメカニズムにより、コンテキストに応じた候補が表示されます。

![](../assets/journey68.png)

構文検証メカニズムは、コードの整合性をチェックします。 エラーはエディターの上部に表示されます。

![](../assets/journey69.png)

**高度な式エディターで条件を作成する場合のパラメーターの必要性**

パラメーターの呼び出しが必要な外部データソースからフィールドを選択する場合（[このページ](../datasource/external-data-sources.md)を参照）。 例えば、天候関連のデータソースでは、頻繁に使用されるパラメーターは「city」です。 そのため、この市区町村パラメーターを取得する場所を選択する必要があります。 関数をパラメーターに適用して、形式の変更や連結を実行することもできます。

![](../assets/journeyuc2_19.png)

より複雑なユースケースの場合、データソースのパラメーターをメイン式に含めるには、「params」キーワードを使用して、そのパラメーター値を定義できます。 [このページ](../expression/field-references.md)を参照してください。
