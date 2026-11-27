---
product: adobe campaign
title: 条件でのセグメントの使用
description: セグメントの活用方法を学ぶ
badge: label="レガシー" type="Informative"
feature: Journeys
role: User
level: Intermediate
exl-id: 9a0490c8-c940-44d2-af1a-d1863c51465d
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
source-wordcount: '230'
ht-degree: 82%
---
# 条件でのセグメントの使用 {#using-a-segment}


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_


この節では、ジャーニー条件でセグメントを使用する方法について説明します。 ジャーニーで&#x200B;**[!UICONTROL セグメント選定]** イベントを使用する方法については、この[&#x200B; セクション &#x200B;](../building-journeys/segment-qualification-events.md)を参照してください。

ジャーニー条件でセグメントを使用するには、次の手順に従います。

1. ジャーニーを開いて&#x200B;**[!UICONTROL 条件]**&#x200B;アクティビティをドロップし、「**データソース条件**」を選択します。
   ![](../assets/journey47.png)

1. 必要な追加パスごとに「**[!UICONTROL パスを追加]**」をクリックします。 各パスに対して「**[!UICONTROL 式]**」フィールドをクリックします。

   ![](../assets/segment3.png)

1. 左側で、**[!UICONTROL セグメント]**&#x200B;ノードを展開します。 条件に使用するセグメントをドラッグ＆ドロップします。 デフォルトでは、セグメントの条件は true です。

   ![](../assets/segment4.png)

   >[!NOTE]
   >
   >セグメント参加ステータスが&#x200B;**実現**&#x200B;と&#x200B;**既存**&#x200B;の個人のみが、セグメントのメンバーと見なされます。 セグメントの評価方法について詳しくは、[セグメント化サービスのドキュメント](https://experienceleague.adobe.com/docs/experience-platform/segmentation/tutorials/evaluate-a-segment.html?lang=ja#interpret-segment-results)を参照してください。

ジャーニーの条件とシンプルな式エディターの使用方法について詳しくは、[条件アクティビティ &#x200B;](../building-journeys/condition-activity.md#about_condition)を参照してください。
