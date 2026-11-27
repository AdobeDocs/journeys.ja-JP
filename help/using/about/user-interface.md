---
product: adobe campaign
title: ユーザーインターフェイス
description: ユーザーインターフェイスの詳細を説明します
badge: label="レガシー" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 0d0e74c7-6cb0-4068-a69a-3c01f8b3552d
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
source-wordcount: '1043'
ht-degree: 92%
---
# ユーザーインターフェイス{#concept_rcq_lqt_52b}


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_


## [!DNL Journey Orchestration] へのアクセス{#accessing_journey_orchestration}

[!DNL Journey Orchestration]のインターフェイスにアクセスするには、右上の&#x200B;**[!UICONTROL アプリセレクター]** アイコンをクリックし、**[!UICONTROL Journey Orchestration]**&#x200B;をクリックします。

![](../assets/journey1.png)

[!DNL Journey Orchestration] は、Experience Cloud ホームページの「**[!UICONTROL クイックアクセス]**」セクションからアクセスすることもできます。

![](../assets/journey1bis.png)

## インターフェイスの概要{#section_jsq_zr1_ffb}

>[!CONTEXTUALHELP]
>id="jo_home"
>title="ジャーニーリストについて"
>abstract="ジャーニーリストを使用すると、すべてのジャーニーを同時に表示してステータスを確認し、基本的なアクションを実行できます。"
>additional-url="https://images-tv.adobe.com/mpcv3/38af62cb-9390-4bc0-a576-d336849adb97_1574809570.1920x1080at3000_h264.mp4" text="デモビデオを見る"

トップメニューを使用すると、[!DNL Journey Orchestration] の様々な機能（**[!UICONTROL ホーム]**（ジャーニー）、**[!UICONTROL データソース]**、**[!UICONTROL イベント]**、**[!UICONTROL アクション]**）を使用できます。

![](../assets/journey2.png)

画面の右上隅にある ![](../assets/icon-context.png) アイコンをクリックすると、コンテキストヘルプが表示されます。 この機能は、様々な [!DNL Journey Orchestration] リスト画面（ジャーニー、イベント、アクション、データソース）で使用できます。 現在の機能の簡単な説明を表示し、関連記事やビデオにアクセスできます。

![](../assets/journey2bis.png)

## 検索とフィルタリング{#section_lgm_hpz_pgb}

**[!UICONTROL ホーム]**、**[!UICONTROL データソース]**、**[!UICONTROL イベント]**、**[!UICONTROL アクション]**&#x200B;のリストでは、検索バーを使用して項目を検索できます。

「**[!UICONTROL フィルター]**」にアクセスするには、リストの左上にあるフィルターアイコンをクリックします。 フィルターメニューを使用すると、様々な条件に従って表示される要素をフィルター処理できます。 特定のタイプまたはステータスの要素、自分で作成した要素、過去 30 日間に変更された要素のみを表示するよう選択できます。

**[!UICONTROL データソース]**、**[!UICONTROL イベント]**、**[!UICONTROL アクション]**&#x200B;の各リストで、作成日およびユーザーに対して&#x200B;**[!UICONTROL 作成フィルター]**&#x200B;を使用し、作成日およびユーザーに対してフィルターを適用します。 例えば、過去 30 日間に自分が作成したイベントのみを表示するように選択できます。

ジャーニーリスト（**[!UICONTROL ホーム]**&#x200B;の下）では、**[!UICONTROL 作成フィルター]**&#x200B;に加えて、表示されるジャーニーをステータス、タイプ、バージョン（**[!UICONTROL ステータスおよびバージョンのフィルター]**）に従ってフィルタリングすることもできます。 タイプは、**[!UICONTROL 単一イベント]**&#x200B;または&#x200B;**[!UICONTROL セグメントの選定]**&#x200B;です。 また、特定のイベント、フィールドグループ、アクション（**[!UICONTROL アクティビティフィルター]**&#x200B;と&#x200B;**[!UICONTROL データフィルター]**）を使用するジャーニーのみを表示するように選択することもできます。**[!UICONTROL パブリッシュフィルター]**&#x200B;では、公開日またはパブリッシュユーザーを選択できます。 例えば、昨日公開されたライブジャーニーの最新バージョンのみを表示するように選択できます。 [このページ](../building-journeys/using-the-journey-designer.md)を参照してください。

>[!NOTE]
>
>表示される列は、リストの右上にある設定ボタンを使用してパーソナライズできます。 パーソナライズ設定は、各ユーザーに対して個別に保存されます。

「**[!UICONTROL 最終更新日]**」列と「**[!UICONTROL 最終更新者]**」列を使用すると、ジャーニーの最終更新がいつ、どのユーザーによっておこなわれたかを表示できます。

![](../assets/journey74.png)

イベント、データソース、アクションの設定ペインの「**[!UICONTROL 使用されている場所]**」フィールドには、特定のイベント、フィールドグループ、アクションを使用するジャーニーの数が表示されます。 「**[!UICONTROL ジャーニーを表示]**」ボタンをクリックすると、対応するジャーニーのリストを表示できます。

![](../assets/journey3bis.png)

様々なリストで、各要素に対して基本的なアクションを実行できます。 例えば、項目の複製や削除が可能です。

![](../assets/journey4.png)

## Adobe Experience Platform フィールドの参照 {#friendly-names-display}

[イベントペイロード](../event/defining-the-payload-fields.md)と[フィールドグループペイロード](../datasource/field-groups.md)を定義して[式エディター](../expression/expressionadvanced.md)でフィールドを選択する際には、フィールド名に加えて表示名が表示されます。 この情報は、エクスペリエンスデータモデルのスキーマ定義から取得されます。

スキーマの設定中に「xdm:alternateDisplayInfo」などの記述子が指定されている場合、使いやすい名前が表示名に置き換えられます。 この変数は、「eVar」および汎用フィールドを操作する場合に特に便利です。API 呼び出しを使用して、わかりやすい名前記述子を設定できます。 詳しくは、[スキーマレジストリデベロッパーガイド](https://experienceleague.adobe.com/docs/experience-platform/xdm/api/getting-started.html?lang=ja)を参照してください。

![](../assets/xdm-from-descriptors.png)

わかりやすい名前が使用できる場合は、フィールドが `<friendly-name>(<name>)` と表示されます。 わかりやすい名前がない場合は、表示名（例：`<display-name>(<name>)`）が表示されます。 いずれも定義されていない場合は、フィールドの技術的な名前のみ（`<name>`）が表示されます。

>[!NOTE]
>
>スキーマの和集合からフィールドを選択した場合、わかりやすい名前は取得されません。

## アクセシビリティ{#accessibility}

Adobe Journey Optimizer のアクセシビリティ機能は、Adobe Experience Platform が提供します。

* キーボードアクセシビリティ
* カラーコントラスト
* 必須フィールドの検証

[Adobe Experience Platformのドキュメントで](https://experienceleague.adobe.com/docs/experience-platform/accessibility/features.html?lang=ja){target="_blank"}詳しく見る。

Adobe Journey Optimizer では、次の一般的なキーボードショートカットを使用できます。

| アクション | ショートカット |
| --- | --- |
| ユーザーインターフェイス要素、セクションおよびメニューグループ間を移動する | タブ |
| ユーザーインターフェイス要素、セクションおよびメニューグループ間を後方に移動する | Shift + Tab |
| セクション内を移動して個々の要素にフォーカスを設定する | 矢印 |
| フォーカスされている要素を選択またはクリアする | Enter またはスペースバー |
| 選択をキャンセル、パネルを折りたたむまたはダイアログボックスを閉じる | Esc |

[Adobe Experience Platformのドキュメントで](https://experienceleague.adobe.com/docs/experience-platform/accessibility/custom.html?lang=ja){target="_blank"}詳しく見る。

次のショートカットは、Journey Optimizer の特定の部分で使用できます。

<table>
  <thead>
    <tr>
      <th>インターフェイス要素</th>
      <th>アクション</th>
      <th>ショートカット</th>
    </tr>
  </thead>
  <tr>
    <td>ジャーニー、アクション、データソース、イベントのリスト</td>
    <td>ジャーニー、アクション、データソースまたはイベントを作成する</td>
    <td>C</td>
  </tr>
  <tr>
    <td rowspan="3">ドラフトステータスのジャーニーキャンバス</td>
    <td>左側のパレットから、使用可能な最初の位置に上から下に向かってアクティビティを追加する</td>
    <td>アクティビティをダブルクリック</td>
  </tr>
  <tr>
    <td>すべてのアクティビティを選択する</td>
    <td>Ctrl + A（Windows）<br/>Command + A（Mac）</td>
  </tr>
  <tr>
    <td>選択されたアクティビティを削除する</td>
    <td>Delete キーまたは Backspace キーを押したあと Enter キーを押して削除を確認</td>
  </tr>
  <tr>
  <td rowspan="3">

次の要素の設定ペイン：

<ul>
  <li>ジャーニーのアクティビティ</li>
  <li>イベント</li>
  <li>データソース</li>
  <li>アクション</li>
</ul>

</td>
    <td>設定する次のフィールドに移動する</td>
    <td>タブ</td>
  </tr>
  <tr>
    <td>変更内容を保存し設定ペインを閉じる</td>
    <td>Enter</td>
  </tr>
  <tr>
    <td>変更内容を破棄して設定ペインを閉じる</td>
    <td>Esc</td>
  </tr>
  <tr>
    <td rowspan="4">テストモードのジャーニー</td>
    <td>テストモードを有効または無効にする</td>
    <td>T</td>
  </tr>
  <tr>
    <td>イベントベースのジャーニーでイベントをトリガーする</td>
    <td>E</td>
  </tr>
  <tr>
    <td>

「**[!UICONTROL 一度に 1 つのプロファイル]**」オプションがオンになっているセグメントベースのジャーニーでイベントをトリガーする

</td>
    <td>P</td>
  </tr>
  <tr>
    <td>テストログを表示する</td>
    <td>L</td>
  </tr>
<!--
//Ajouter ce raccourci quand il marchera (actuellement, le raccourci Ctrl/Cmd+F du navigateur a priorité sur celui de AJO).//
  <tr>
    <td>Page with a search bar</td>
    <td>Select the search bar</td>
    <td>Ctrl/Command + F</td>
  </tr>
-->
  <tr>
    <td>テキストフィールド</td>
    <td>選択されたフィールド内のすべてのテキストを選択する</td>
    <td>Ctrl + A（Windows）<br/>Command + A（Mac）</td>
  </tr>
  <tr>
    <td rowspan="2">ポップアップウィンドウ</td>
    <td>変更内容を保存するかアクションを確認する</td>
    <td>Enter</td>
  </tr>
  <tr>
    <td>ウィンドウを閉じる</td>
    <td>Esc</td>
  </tr>
  <tr>
    <td>シンプルな式エディター</td>
    <td>フィールドを選択し追加する</td>
    <td>フィールドをダブルクリック</td>
  </tr>
  <tr>
    <td>XDM フィールドを通じた参照</td>
    <td>ノードのすべてのフィールドを選択する</td>
    <td>親ノードを選択</td>
  </tr>
  <tr>
    <td>ペイロードのプレビュー</td>
    <td>ペイロードを選択する</td>
    <td>Ctrl + A（Windows）<br/>Command + A（Mac）</td>
  </tr>
</table>
