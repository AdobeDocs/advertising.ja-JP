---
title: '[!DNL ChatGPT Ads] コンバージョンイベントの作成'
description: '[!DNL ChatGPT Ads] アカウントのコンバージョンイベントを作成し、キャンペーンに関連付ける方法を説明します。'
feature: Conversions
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: e6916c1b-e939-4e0b-99f5-768e83e1e99f
    internal-label: Conversion tracking
subfeature_v2:
  - id: d068b149-b9d1-421c-9033-a51495366ddc
    internal-label: Conversions
source-git-commit: fe08aecf6e525edee125f7022160b14451492b25
workflow-type: tm+mt
source-wordcount: '314'
ht-degree: 0%
---
# [!DNL ChatGPT Ads] コンバージョンイベントの作成

[!DNL ChatGPT]の&#x200B;*広告は、[!DNL OpenAI]*&#x200B;による試験的な機能です

コンバージョンイベントは、購入や登録など、測定するアクションを定義します。 [!DNL ChatGPT Ads] アカウントのイベントを作成し、キャンペーンに関連付けます。

開始する前に、[&#x200B; アカウントのピクセル &#x200B;](conversion-pixel-chatgpt-create.md)を作成して実装します。 コンバージョンイベントを作成するには、コンバージョンを編集するための権限が必要です。

## コンバージョンイベントの作成

1. メインメニューで、**[!UICONTROL Goals]>[!UICONTROL Conversions]**&#x200B;をクリックします。

1. 「**[!UICONTROL ChatGPT Ads]**」タブをクリックします。

1. **[!UICONTROL ChatGPT ad account]** リストから、アカウントを選択します。

1. **[!UICONTROL Conversion Events]**&#x200B;をクリックし、右上の&#x200B;**[!UICONTROL Create conversion event]**&#x200B;をクリックします。

1. [&#x200B; コンバージョンイベント設定](#conversion-event-settings)を指定します。

1. **[!UICONTROL Create event]**&#x200B;をクリックします。

Search, Social, &amp; Commerceでイベントを作成しても、web サイト上でイベントが実装されることはありません。 [!DNL OpenAI] [&#x200B; コンバージョン測定の指示](https://help.openai.com/en/articles/20001409-conversion-measurement)に従って、対応するイベントをweb サイトから送信します。

## コンバージョンイベント設定 {#conversion-event-settings}

**[!UICONTROL Conversion name]:** 1 ～ 30文字の名前。 名前は、レポートとキャンペーン設定に表示されます。

**[!UICONTROL Data source]:** イベントを送信するピクセル。 Select アカウントの既存のピクセル。 使用できるピクセルがない場合は、まず[&#x200B; ピクセルを作成します](conversion-pixel-chatgpt-create.md)。

**[!UICONTROL Base event]:**&#x200B;追跡するアクション（*[!UICONTROL Order created]*&#x200B;や&#x200B;*[!UICONTROL Registration completed]*&#x200B;など）。

カスタムイベントを指定するには、*[!UICONTROL Enter custom event]*&#x200B;を選択し、イベント名を入力します。 小文字、数字、アンダースコア、ハイフンを1～64個使用します。 この名前は組み込みのイベント名にすることはできず、web サイトから送信されるカスタムイベントと一致する必要があります。

**[!UICONTROL Attribution window]:**&#x200B;広告インタラクションへのコンバージョンの帰属に使用される期間：*[!UICONTROL 7 days]*、*[!UICONTROL 14 days]*、または&#x200B;*[!UICONTROL 30 days]*。 デフォルトは&#x200B;*[!UICONTROL 30 days]*&#x200B;です。

## イベントとキャンペーンの関連付け

キャンペーンを[作成または編集する場合](/help/search-social-commerce/manage/campaigns/campaign-manage.md)、**[!UICONTROL Campaign Details]** タブの&#x200B;**[!UICONTROL Conversion events]**&#x200B;でイベントを選択します。

* 目的&#x200B;*[!UICONTROL Conversions]*&#x200B;を持つ新しいキャンペーンの場合は、イベントを1つだけ選択します。 キャンペーンを保存した後でイベントを変更することはできません。

* 目的が&#x200B;*[!UICONTROL Clicks]*&#x200B;または&#x200B;*[!UICONTROL Reach]*&#x200B;のキャンペーンの場合は、オプションで複数のイベントを選択できます。

コンバージョンパフォーマンスを表示するには、[&#x200B; コンバージョン指標をキャンペーンビューに追加します](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md)。

>[!MORELIKETHIS]
>
>* [&#x200B; ピクセル  [!DNL ChatGPT Ads] を作成](conversion-pixel-chatgpt-create.md)
>* [[!DNL ChatGPT Ads]  キャンペーン設定](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
