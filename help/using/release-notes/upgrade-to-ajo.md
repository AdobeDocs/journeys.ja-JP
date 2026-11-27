---
title: Adobe Journey Optimizer へのアップグレード
description: Adobe Journey Optimizer へのアップグレード方法を説明します
hide: true
exl-id: 887fd3bb-bcd3-4a6d-9817-43049c51ecba
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
badge: label="レガシー" type="Informative"
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '773'
ht-degree: 95%
---
# Journey Orchestration 環境を Adobe Journey Optimizer にアップグレード{#ugrade-ajo}

## Adobe Journey Optimizer について

Adobe Journey Optimizerは、Adobe Experience Platform上に構築された俊敏性と拡張性の高いアプリケーションで、あらゆるアプリ、デバイス、スクリーン、チャネルにおいて、パーソナライズされた、連続性のあるタイムリーなカスタマージャーニーをオーケストレーションし、提供できます。

## Journey Orchestration とは

Journey Orchestration は、Adobe Experience Platform 上に構築されたサービスで、以前の行動と嗜好に基づいて、顧客ごとに個別のジャーニーをカスタマイズできます。 Journey Orchestration は、Journey Optimizer の前身であるアプリケーションです。

## Adobe Journey Optimizer に移行すべき理由

Experience Platform の機能を備えた&#x200B;**合理化されたインターフェイスへのアクセス**&#x200B;を使用すると、ジャーニー、データセット、プロファイル、アラートなどにすばやくアクセスできます。 Adobe Experience Platform と Journey Orchestration 間でやり取りをしてスキーマやデータセットにアクセスする必要がなくなり、すべてが Adobe Journey Optimizer から直接利用可能です。 詳しくは、[このページ](https://experienceleague.adobe.com/docs/journey-optimizer/using/get-started/user-interface.html?lang=ja)を参照してください。

<table>
<tr>
<th>変更前</th>
<th>変更後</th>
</tr>
<tr>
<td><img src="../assets/migration-ajo-1.png"><p>Journey Orchestration で、ジャーニー、セグメントおよび管理者セクション（データソース、イベント、アクション）にアクセスします。 セグメントとデータセットには、Adobe Experience Platform でアクセスできます。 </p></td>
<td><img src="../assets/migration-ajo-2.png"><p>ジャーニー、セグメント、管理者、セグメントおよびデータセットへのアクセスは、<strong>すべて Adobe Journey Optimizer 内</strong>で可能です。 <strong>その他の Adobe Experience Platform の機能</strong>にも、ここからアクセスできます。</p></td>
</tr>
</table>

**新しいレポートインターフェイス**&#x200B;および新しいレポート機能へのアクセス：

<table>
<tr>
<th>変更前</th>
<th>変更後</th>
</tr>
<tr>
<td><img src="../assets/migration-ajo-5.png"></td>
<td><img src="../assets/migration-ajo-6.png"><p><strong>グローバル表示</strong>を使用すると、選択した期間におけるジャーニーと配信の効果を測定できます。 リアルタイムの指標についてより詳しくは、<strong>ライブビュー</strong>にアクセスできます。 ジャーニーで使用されている各配信チャネル（電子メール、SMS、プッシュ）に対して、指標を表示するためのレポートで<strong>専用セクション</strong>が使用できます。 これは、標準搭載の <strong>Adobe Journey Optimizer のメッセージ機能</strong>を使用する場合にのみ適用されます。 詳しくは、アカウントチームにお問い合わせください。</p></td>
</tr>
</table>

レポートエクスペリエンスを改善したり、新しい機能リリースに従ってレポートエクスペリエンスを強化したりするなどの変更は、新しいレポートインターフェイスでのみ使用できます。 これを使用することで、より完全な Adobe Journey Optimizer エクスペリエンスを得られます。

他の最新の **Adobe Journey Optimizer の機能**&#x200B;と、フィールドレベルのアクセス制御やオブジェクトレベルのアクセス制御などの新機能を利用できます。 詳しくは、アカウントチームにお問い合わせください。

## Journey Orchestration 環境をアップグレードする方法

1. アカウントチームに連絡して、アドビとの契約を更新してください。
1. エンジニアリングチームが変更を完了するまでお待ちください。
1. Journey Optimizer の製品プロファイルを使用して権限を更新します。 この[ページ](https://experienceleague.adobe.com/docs/journey-optimizer/using/administration/ootb-product-profiles.html?lang=ja)を参照してください。
1. Adobe Journey Optimizer にアクセスできるようになりました。

## よくある質問

### Journey Orchestration から Adobe Journey Optimizer に移行するには、何か計画が必要ですか？

移行、作業、ダウンタイム、追加投資も不要です。 お客様はアドビとの契約を更新するだけで、あとの作業は当社が行います。 このプロセスの開始方法については、アカウント担当者にお問い合わせください。

### 変更後に何かを失うことがありますか？

いいえ、既存の Journey Orchestration と Adobe Experience Platform オブジェクト（スキーマ、データセット、ジャーニー、イベント、データソース、アクション）は、すべて保持されます。 何も失うことなく、ライブジャーニーはすべて中断なしで引き続き機能します。

<table>
<tr>
<th>変更前</th>
<th>変更後</th>
</tr>
<tr>
<td><img src="../assets/migration-ajo-7.png"></td>
<td><img src="../assets/migration-ajo-8.png"></td>
</tr>
</table>

### アプリケーションスイッチャーに Journey Orchestration が表示されますが、正常ですか？

![](../assets/migration-ajo-9.png)

はい、正常です。 アップグレード後の数日間、Journey Orchestration の項目が表示される場合があります。 Journey Optimizer を使用してください。

### 今日私が、Adobe Campaign Standard で Journey Orchestration を使用するとどうなりますか？

Adobe Journey Optimizer に移行すると、Adobe Journey Optimizer でカスタマージャーニーを設計し、Adobe Campaign Standard で配信を送信することで、ジャーニーと Adobe Campaign Standard の統合を引き続き使用できます。

ただし、Adobe Journey Optimizer のレポートスタックの仕組みにより、レポートはジャーニーと Campaign Standard のデータを結合しません。 ジャーニー情報は、Adobe Campaign Standard の Adobe Journey Optimizer レポートおよび配信情報で使用できます。 Experience Platform の設定で、Adobe Campaign Standard データを Adobe Experience Platform に取り込み、Customer Journey Analytics（[詳細情報](https://business.adobe.com/jp/products/experience-platform/customer-journey-analytics.html)）や、Tableau や PowerBI などのその他のサードパーティレポートツールで利用できるようにします。

Adobe Journey Optimizer のレポートは、Adobe Journey Optimizer の標準のメッセージ機能（専用の Adobe Journey Optimizer 製品で利用可能）を使用する場合に最適です。 ジャーニーキャンバスでのメッセージの作成方法について詳しくは、この [ページ](https://experienceleague.adobe.com/docs/journey-optimizer/using/messages/messages-in-journeys.html?lang=ja)を参照してください。

詳しくは、アカウントチームにお問い合わせください。
