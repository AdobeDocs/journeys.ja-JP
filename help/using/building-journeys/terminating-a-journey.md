---
product: adobe campaign
title: ジャーニーの終了
description: ジャーニーを終了する方法を説明します
badge: label="レガシー" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 2d1b9d6b-0a53-436c-b251-ce77cb931aaa
source-git-commit: 214d784f146c88c6a0ac4985ddfbf725a416a046
workflow-type: tm+mt
source-wordcount: '438'
ht-degree: 91%
---
# ジャーニーの終了


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_


「**[!UICONTROL 停止]**」および「**[!UICONTROL 新規エントリをクローズ]**」オプションを使用すると、**実行中**&#x200B;のジャーニーを終了できます。 ジャーニーをクローズすると、**ジャーニーに新規の顧客がエントリするのをブロック**&#x200B;しますが、既にジャーニーにエントリしている顧客は最後までジャーニーを進めることができます。 顧客にとって望ましいエクスペリエンスを提供できるため、ジャーニーを終了する際は、この方法を推奨します。 ジャーニーを停止すると、既にジャーニーニエントリしているユーザーは全員、進行が停止します。 ジャーニーは基本的にオフになります。

>[!NOTE]
>
>クローズしたジャーニーや停止したジャーニーは再開できません。
>
>ジャーニー終了の概念については、この[&#x200B; セクション &#x200B;](../building-journeys/journey.md#ending_a_journey)で説明します。

## ジャーニーのクローズ

ジャーニーを手動でクローズすると、すでにジャーニーにエントリしている顧客はパスを終了できますが、新しいユーザーはジャーニーにエントリできなくなります。

ジャーニーをクローズすると、ジャーニーのステータスは&#x200B;**[!UICONTROL クローズド（エントリなし）]**&#x200B;になります。 デフォルトのグローバルタイムアウトである 30 日が経過すると、ジャーニーは&#x200B;**完了**&#x200B;ステータスに切り替わります。 詳しくは、この[節](../building-journeys/changing-properties.md#entrance)を参照してください。

クローズしたジャーニーのバージョンは、再起動または削除することはできません。 クローズしたジャーニーから新しいバージョンを作成したり、複製を作成したりできます。 削除できるのは完了したジャーニーのみです。

ジャーニーをクローズするには、ジャーニーのリストのジャーニーの上にカーソルを置いて、「**[!UICONTROL 新規エントリをクローズ]**」をクリックします。

![](../assets/do-not-localize/journey-finish-quick-action.png)

以下を行うこともできます。

1. **[!UICONTROL ホーム]**&#x200B;で、閉じるジャーニーをクリックします。
1. 右上の下向き矢印をクリックします。

   ![](../assets/finish_drop_down_list.png)

1. 「**[!UICONTROL 新規エントリをクローズ]**」をクリックします。 ダイアログボックスが表示されます。
1. 「**[!UICONTROL 新規エントリをクローズ]**」をクリックして確認します。

## ジャーニーの停止

緊急事態が発生し、ジャーニー上のすべての処理を直ちに終了する必要がある場合は、ジャーニーを停止できます。

停止したジャーニーのバージョンは再起動できません。

ジャーニーを停止すると、ジャーニーのステータスは&#x200B;**[!UICONTROL 停止]**&#x200B;になります。

誤ったオーディエンスをターゲットにしていたことや、メッセージ配信のカスタムアクションが正しく機能していないことなどにマーケターが気付いた場合、ジャーニーを停止することができます。ジャーニーを停止するには、ジャーニーのリストでジャーニーの上にカーソルを置き、「**[!UICONTROL 停止]**」をクリックします。

![](../assets/do-not-localize/journey-stop-quick-action.png)

以下を行うこともできます。

1. **[!UICONTROL ホーム]**&#x200B;で、停止するジャーニーをクリックします。
1. 右上の下向き矢印をクリックします。

![](../assets/finish_drop_down_list.png)

1. 「**[!UICONTROL 停止]**」をクリックします。 ダイアログボックスが表示されます。
1. 「**[!UICONTROL 停止]**」をクリックして確認します。
