---
product: adobe campaign
title: データタイプ
description: 高度な式で使用できるデータタイプについて説明します
badge: label="レガシー" type="Informative"
feature: Journeys
role: Developer
level: Experienced
exl-id: 343f61b8-2315-4971-8b2b-6aa815bd9ced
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
source-wordcount: '720'
ht-degree: 100%
---
# データタイプ {#concept_gp3_rj5_dgb}


>[!CAUTION]
>
>**Adobe Journey Optimizer をお探しですか**？ Journey Optimizer のドキュメントについて詳しくは、[こちら](https://experienceleague.adobe.com/ja/docs/journey-optimizer/using/ajo-home){target="_blank"}をクリックしてください。
>
>
>_このドキュメントは、Journey Optimizer に置き換えられた従来の Journey Orchestration 資料を参照しています。 Journey Orchestration または Journey Optimizer へのアクセスについてご質問がある場合は、アカウントチームにお問い合わせください。_


厳密に言えば、定数には常にデータタイプが含まれています。 リテラル式では、値のみを指定します。 データタイプは、値（文字列、整数、小数など）から推測できます。 日時などの特定のケースでは、表現に専用の関数を使用します。

以降の節では、様々なデータタイプ式とその表現方法について説明します。

## 文字列 {#string}

**説明**

一般的な文字列です。 使用可能なメモリ量など、環境に起因する暗黙のサイズを除き、特定のサイズはありません。

JSON 形式：文字列

シリアル化形式：UTF-8

**リテラル表現**

```json
"<value>"
```

```json
'<value>'
```

**例**

```json
"hello world"
```

```json
'hello world'
```

## 整数 {#integer}

**説明**

-2^63 から 2^63-1 の整数値。

JSON 形式：数値

**リテラル表現**

```json
<integer value>
```

**例**

```json
42
```

## 小数 {#decimal}

**説明**

小数値です。 浮動小数値を表します。

* 倍精度浮動小数点数型の正の最大有限値、(2-2^-52)x2^1023
* 倍精度浮動小数点数型の正の最小通常値、2-1022
* 倍精度浮動小数点数型の正の最小非ゼロ値は 2-1074

JSON 形式：数値

シリアル化形式：小数点の区切り記号として「.」を使用します。

**リテラル表現**

```json
<integer value>.<integer value>
```

**例**

```json
3.14
```

## ブール値 {#boolean}

**説明**

小文字で書かれたブール値：true または false

JSON 形式：ブール値

**リテラル表現**

```json
true
```

```json
false
```

**例**

```json
true
```

## 日付のみ {#date-only}

**説明**

タイムゾーンを含まずに日付のみを表し、年-月-日として表示されます。

生年月日に使用される日付を記述したものです。

JSON 形式：文字列

形式は YYYY-MM-DD（ISO-8601）です。例：「2021-03-11」。

toDateOnly 関数でラップできます。

値の逆シリアル化とシリアル化に DateTimeFormatter ISO_LOCAL_DATE_TIME を使用します。 [詳細情報](https://datatracker.ietf.org/doc/html/rfc3339#section-5.6)

**リテラル表現**

```json
date("<dateOnly in ISO-8601 format>")  
```

**例**

```json
date("2021-02-19")
```

## 日時のみ {#date-time-only}

**説明**

タイムゾーンのない日時を表し、年-月-日-時間-分-秒-ミリ秒として解釈されます。

JSON 形式：文字列

タイムゾーンを保存も表現もしません。 代わりに、生年月日に使用される日付と、壁掛け時計に表示される現地時間を結合した記述になります。

オフセットやタイムゾーンなどの追加情報がなければ、タイムライン上の瞬間を表現できません。

toDateTimeOnly 関数でカプセル化できます。

シリアル化形式：ISO-8601 拡張オフセット日時形式。

値の逆シリアル化とシリアル化に DateTimeFormatter ISO_LOCAL_DATE_TIME を使用します。 [詳細情報](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html#ISO_LOCAL_DATE_TIME")

**リテラル表現**

```json
date("<dateTimeOnly in ISO-8601 format>")  
```

**例**

```json
date("2021-02-19T00.00.000")
date("2021-02-19T00.00")
```

## 日時 {#date-time}

**説明**

タイムゾーンも考慮した日時定数。 UTC からのオフセットを持つ日時を表します。

オフセットの追加情報を含んだある瞬間と見なすことができます。 世界のある場所での特定の「瞬間」を表す手段になります。

JSON 形式：文字列

toDateTime 関数でラップできます。

シリアル化形式：ISO-8601 拡張オフセット日時形式。

値の逆シリアル化とシリアル化に DateTimeFormatter ISO_OFFSET_DATE_TIME を使用します。 [詳細情報](https://docs.oracle.com/javase/8/docs/api/java/time/format/DateTimeFormatter.html#ISO_OFFSET_DATE_TIME)

エポック値を表す整数を渡すこともできます。 [詳細情報](https://www.epochconverter.com)

タイムゾーンは、オフセットまたはタイムゾーンコード（例：ヨーロッパ/パリ、Z は UTC を意味）で指定できます。

**リテラル表現**

```json
toDateTime("<dateTime in ISO-8601 format>")
```

```json
date("<dateTime in ISO-8601 format>")
```

```json
toDateTime(<integer value of an epoch in milliseconds>)
```

**例**

```json
date("2021-02-19T00.00.000Z")
```

```json
toDateTime("1977-04-22T06:00:00Z")
```

```json
toDateTime("2011-12-03T15:15:30Z")
```

```json
toDateTime("2011-12-03T15:15:30.123Z")
```

```json
toDateTime("2011-12-03T15:15:30.123+02:00")
```

```json
toDateTime("2011-12-03T15:15:30.123-00:20")
```

```json
toDateTime(1560762190189)
```

## 期間 {#duration}

**説明**

「34.5 秒」といった時間的間隔を表します。 時間の長さをミリ秒単位でモデル化します。

サポートされている時間単位は、ミリ秒、秒、分、時、日です（日は 24 時間に等しい）。 年と月は一定の時間ではないので、サポートされていません。

JSON 形式：文字列

toDuration 関数でカプセル化する必要があります。

シリアル化形式：タイムゾーン ID を逆シリアル化するには、java 関数の java.time を使用します。

Duration.parse：許可される形式は、ISO-8601 期間形式 PnDTnHnMn.nS に基づいており、日は正確に 24 時間と見なされます。 [詳細情報](https://docs.oracle.com/javase/8/docs/api/java/time/Duration.html#parse-java.lang.CharSequence-)

**リテラル表現**

```json
toDuration("<duration in ISO-8601 format>")
```

```json
toDuration(<duration in milliseconds>)
```

**例**

```json
toDuration("PT5S") -- parses as 5 seconds
```

```json
toDuration(500) -- parses as 500ms
```

```json
toDuration("PT20.345S") -- parses as "20.345 seconds"
```

```json
toDuration("PT15M") -- parses as "15 minutes" (where a minute is 60 seconds)
```

```json
toDuration("PT10H")  -- parses as "10 hours" (where an hour is 3600 seconds)
```

```json
toDuration("P2D") -- parses as "2 days" (where a day is 24 hours or 86400 seconds)
```

```json
toDuration("P2DT3H4M") -- parses as "2 days, 3 hours and 4 minutes"
```

```json
toDuration("P-6H3M") -- parses as "-6 hours and +3 minutes"
```

```json
toDuration("-P6H3M") -- parses as "-6 hours and -3 minutes"
```

```json
toDuration("-P-6H+3M") -- parses as "+6 hours and -3 minutes"
```

## リスト {#list}

**説明**

角括弧を区切り文字として使用した、式のコンマ区切りリスト。

型の多相性はサポートされていないので、リストに含まれている式はすべて同じタイプにする必要があります。

**リテラル表現**

```json
[<expression>, <expression>, ... ]
```

**例**

```json
["value1","value2"]
```

```json
[3,5]
```

```json
[toDuration(500),toDuration(800)]
```
