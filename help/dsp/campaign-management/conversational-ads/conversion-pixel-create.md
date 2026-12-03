---
title: '[!DNL ChatGPT Ads]のトラッキングピクセルを作成'
description: トラッキングピクセルを作成し、そのコードをコピーしてChatGPT広告のweb サイトのアクティビティを測定する方法について説明します。
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '195'
ht-degree: 0%
---
# [!DNL ChatGPT Ads]のトラッキングピクセルを作成

*Beta機能*

Web サイトのアクティビティを[!DNL ChatGPT Ads]に送信するためのトラッキングピクセルを作成します。 ピクセルは1つの[会話型広告アカウント &#x200B;](account-manage.md)に属しており、アカウント間で共有することはできません。 ピクセルを作成したら、[&#x200B; ピクセルを使用するコンバージョンイベントを作成します](conversion-event-create.md)。 各キャンペーンは、に向けて最適化するか、または追跡するためのコンバージョンイベントを指定できます。

これらのトラッキングピクセルは、DSPの[!UICONTROL Settings] > [!UICONTROL Conversions] ビューのコンバージョン指標とは別に管理されます。

1. メインメニューで、**[!UICONTROL Conversational Ads Beta]**&#x200B;をクリックします。

1. サブメニューで、**[!UICONTROL Conversions]**&#x200B;をクリックします。

1. 右上で、広告主と[!DNL ChatGPT Ads] アカウントを選択します。

1. 「**[!UICONTROL Pixels]**」タブをクリックします。

1. **[!UICONTROL Create pixel]**&#x200B;をクリックします。

1. 3 ～ 30文字の&#x200B;**[!UICONTROL Pixel name]**&#x200B;を入力してください。

1. **[!UICONTROL Create pixel]**&#x200B;をクリックします。

1. **[!UICONTROL Copy pixel code]** ダイアログで、**[!UICONTROL Copy pixel code]**&#x200B;をクリックしてコードをコピーします。

   **[!UICONTROL Copy pixel ID]**&#x200B;をクリックして、IDを個別にコピーすることもできます。

1. **[!UICONTROL Done]**&#x200B;をクリックします。

1. アクティビティを測定するweb サイトのすべてのページにピクセルコードを追加します。

ピクセルの実装とイベントの送信について詳しくは、[!DNL OpenAI] [&#x200B; コンバージョン測定ドキュメント &#x200B;](https://help.openai.com/en/articles/20001409-conversion-measurement){target="_blank"}を参照してください。

次に、[&#x200B; ピクセル &#x200B;](conversion-event-create.md)を使用するコンバージョンイベントを作成します。

>[!MORELIKETHIS]
>
>* DSP[&#128279;](about.md)の会社概要 [!DNL ChatGPT Ads] 
>* [&#x200B; コンバージョンイベントの作成](conversion-event-create.md)
>* [会話型広告キャンペーンの管理](campaign-manage.md)
