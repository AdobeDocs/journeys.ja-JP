---
product: adobe campaign
title: アクションパラメーターの定義
description: アクションパラメーターの定義方法を説明します
badge: label="レガシー" type="Informative"
exl-id: ea9cdb1d-dde6-4080-8f35-7f8cd3cf3644
product_v2:
  - id: cf67d108-ecf9-4fde-af49-3a3c39083bc8
    internal-label: Journey Orchestration
source-git-commit: fb1fab0403c7e717d85ead842f3e4df7e34782c4
workflow-type: tm+mt
source-wordcount: '282'
ht-degree: 97%
---
# アクションパラメーターの定義 {#concept_wy4_bf1_2gb}


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_


![](../assets/messageparameterssection.png)

「**[!UICONTROL アクションパラメーター]**」セクションに、外部サービスに送信する JSON ペイロードの例を貼り付けます。

![](../assets/customactionpayloadmessage.png)

>[!NOTE]
>
>ペイロード内のフィールド名に「.」を含めることはできません。 文字。 文字「$」で始めることはできません。

パラメーターのタイプ（例：文字列、整数など）を定義できます。

また、パラメーターが定数か変数かを指定することもできます。

* 「定数」は、パラメーターの値が、技術担当者によって「アクション設定」ペインで定義されることを意味します。 この値は、ジャーニーをまたいで常に同じになります。 ジャーニーでカスタムアクションを使用する場合、この値は変わらず、マーケターには表示されません。 例えば、サードパーティのシステムが予期する ID を指定できます。 この場合、「定数／変数」切替スイッチの右側にあるフィールドの値が渡されます。
* 変数は、パラメーターの値が変化することを意味します。 ジャーニーでこのカスタムアクションを使用するマーケターは、必要な値を渡したり、このパラメーターの値を取得する場所（例：イベント、Adobe Experience Platform など）を指定したりできます。 この場合、「定数／変数」切替スイッチの右側にあるフィールドは、ジャーニーでマーケターがこのパラメーターに名前を付ける際に表示されるラベルです。

![](../assets/customactionpayloadmessage2.png)
