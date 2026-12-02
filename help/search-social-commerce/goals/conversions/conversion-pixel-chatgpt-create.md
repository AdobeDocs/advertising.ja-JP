---
title: '[!DNL ChatGPT Ads] ピクセルを作成'
description: '[!DNL ChatGPT Ads] アカウントのピクセルを作成し、そのインストールコードをコピーする方法を説明します。'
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
source-wordcount: '230'
ht-degree: 0%
---
# [!DNL ChatGPT Ads] ピクセルを作成

[!DNL ChatGPT]の&#x200B;*広告は、[!DNL OpenAI]*&#x200B;による試験的な機能です

[!DNL ChatGPT Ads] ピクセルは、[!DNL ChatGPT Ads] アカウントのweb サイトのアクティビティを測定します。 ピクセルを作成して実装した後、[&#x200B; コンバージョンイベント &#x200B;](conversion-event-chatgpt-create.md)のデータソースとして使用できます。 各ピクセルは、選択した広告主用に保存され、広告主間で共有することはできません。

開始する前に、[広告アカウントをSearch, Social, &amp; Commerceに接続します](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#create-account)。 ピクセルを作成するには、コンバージョンを編集する権限が必要です。

[!DNL ChatGPT Ads]でのコンバージョン測定の仕組みと測定品質の改善方法について詳しくは、[[!DNL ChatGPT Ads]  コンバージョン測定に関するドキュメント &#x200B;](https://help.openai.com/en/articles/20001409-conversion-measurement)を参照してください。

1. メインメニューで、**[!UICONTROL Goals]>[!UICONTROL Conversions]**&#x200B;をクリックします。

1. 「**[!UICONTROL ChatGPT Ads]**」タブをクリックします。

1. **[!UICONTROL ChatGPT ad account]** リストから、アカウントを選択します。

1. **[!UICONTROL Pixel]**&#x200B;をクリックし、右上の&#x200B;**[!UICONTROL Create pixel]**&#x200B;をクリックします。

1. 3 ～ 30文字の&#x200B;**[!UICONTROL Pixel name]**&#x200B;を入力します。

1. **[!UICONTROL Create pixel]**&#x200B;をクリックします。

1. **[!UICONTROL Copy Pixel Code]** ダイアログで、コードの横にある![&#x200B; ピクセルコードをコピー](/help/search-social-commerce/assets/clone-new.png " ピクセルコードをコピー&#x200B;")**[!UICONTROL Copy pixel code]**&#x200B;をクリックします。

   **[!UICONTROL Pixel ID]**&#x200B;を個別にコピーするには、IDの横にある![&#x200B; ピクセル IDをコピー](/help/search-social-commerce/assets/clone-new.png " ピクセル IDをコピー&#x200B;")**[!UICONTROL Copy pixel ID]**&#x200B;をクリックします。

1. コピーしたコードを、アクティビティやコンバージョンを測定するweb サイトの各ページに追加します。 [!DNL OpenAI] [&#x200B; コンバージョン測定手順](https://help.openai.com/en/articles/20001409-conversion-measurement)に従って、追跡するピクセルとイベントを実装します。

次に、[&#x200B; ピクセルをデータソースとして使用するコンバージョンイベント &#x200B;](conversion-event-chatgpt-create.md)を作成します。

>[!MORELIKETHIS]
>
>* [&#x200B; コンバージョンイベントを作成 [!DNL ChatGPT Ads] します](conversion-event-chatgpt-create.md)
>* [[!DNL ChatGPT Ads]  キャンペーン設定](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)
