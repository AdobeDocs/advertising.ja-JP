---
title: DSPの約[!DNL ChatGPT Ads]
description: 適格性、オンボーディング、Adobe Analyticsトラッキング、請求、キャンペーン管理など、DSPのChatGPT広告について説明します。
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 381a983bb0dd81bdf7eb169c5630cee59a127f42
workflow-type: tm+mt
source-wordcount: '431'
ht-degree: 0%
---
# DSPの約[!DNL ChatGPT Ads]

*Beta機能*

[!DNL Adobe] DSPと[!DNL OpenAI Ads]との統合により、[!DNL ChatGPT]の会話内に表示される[!DNL ChatGPT Ads]件のチャットカード広告を実行できます。 DSPは、この機能のために会話型の広告アカウントを作成し、組織の代わりにメディアを購入します。 ads.openai.comから広告アカウントにアクセスすることはできません。 この機能を使用すると、[!DNL ChatGPT Ads]との直接的な関係を確立せずにAI メディアをテストできます。

キャンペーン、広告グループ、広告を含む[!DNL ChatGPT Ads]個の会話型広告アカウントを、構造化が異なる通常のDSP キャンペーンとは別に管理します。 また、DSP キャンペーンとは別に、 [!DNL ChatGPT Ads]  キャンペーン、広告グループ、広告[&#128279;](campaign-manage.md#campaign-views-about)のパフォーマンスデータを表示できます。

[!UICONTROL Conversational Ads]内で、[&#x200B; トラッキングピクセル &#x200B;](conversion-pixel-create.md)および[&#x200B; コンバージョンイベント &#x200B;](conversion-event-create.md)を作成し、[&#x200B; カスタムオーディエンスを管理](audience-manage.md)し、[&#x200B; アカウントの変更履歴](change-history-view.md)を表示することもできます。

## 実施要件 {#eligibility}

次の手順で、この機能の実施要件を決定します。

* **既存の[!DNL Search, Social, & Commerce]のお客様：**&#x200B;広告主が既に[!DNL Search, Social, & Commerce]を使用している場合、[DSPではなく、検索、ソーシャル、Commerce](/help/search-social-commerce/manage/campaigns/campaign-manage.md)で [!DNL ChatGPT Ads]  キャンペーンを作成および管理します。

* **制限付き業界：**&#x200B;すべてのカテゴリの広告主は、会話型の広告アカウントを作成できます。 金融サービスや医療などの制限付きカテゴリーは、追加の[!DNL OpenAI]件のレビューが必要で、ケースバイケースで承認されます。 アカウント作成が広告配信を保証するわけではありません。

選択した広告主が対象外の場合、[!UICONTROL Accounts]と[!UICONTROL Campaigns]のタブはその理由を示します。 広告主セレクターを使用して、別の広告主に切り替えることができます。

この機能を使用するには、[!DNL Adobe] アカウントチームに連絡して、オンボーディングプロセスを開始してください。

## [!DNL ChatGPT Ads]の[!DNL Adobe Analytics]件のトラッキング {#analytics-tracking}

[!DNL Adobe Analytics for Advertising]統合を使用すると、[!DNL Analytics]で[!DNL ChatGPT Ads] キャンペーンに関連付けられているweb サイトのアクティビティを測定できます。 DSPは、キャンペーン指標（インプレッション数、クリック数、メディア費用）およびクリックレベルのトラッカー（一意のID [ef_id]と広告レベルのID [広告ID、広告グループ ID、キャンペーン ID、広告アカウント ID]を含む）を[!DNL Analytics]に送信します。

[!DNL Adobe] アカウントチームに、広告主の統合が[!DNL ChatGPT Ads] データを受信するように設定されていることを確認するように依頼します。 キャンペーンデータを追跡およびレポートするには、広告主の[!DNL Analytics]統合に対して既に指定されているレポートスイートを使用する代わりに、各[!DNL ChatGPT Ads] アカウントの[!DNL Analytics] レポートスイートを指定します。

アカウントを作成または編集する場合は、トラッキングを有効にし、[&#x200B; アカウント設定](account-manage.md#account-settings)でレポートスイートを指定します。 [&#x200B; キャンペーン設定](campaign-manage.md#campaign-settings)で、個々のキャンペーンのトラッキングを有効または無効にすることもできます。

この設定は、[!DNL OpenAI] [&#x200B; トラッキングピクセル &#x200B;](conversion-pixel-create.md)および[&#x200B; コンバージョンイベント &#x200B;](conversion-event-create.md)の作成とは別です。

## 課金 {#billing}

DSP アカウントの請求通貨と請求タイムゾーンを使用して、他の請求書と共に月末に[!DNL ChatGPT Ads]の使用量に対して請求されます（ [!DNL ChatGPT Ads]  アカウント [&#128279;](account-manage.md#account-settings)に使用される通貨とタイムゾーンに関係なく）。 請求に関するご質問は、[!DNL Adobe] アカウント チームにお問い合わせください。

>[!MORELIKETHIS]
>
>* [対話型広告アカウントの管理 [!DNL ChatGPT Ads] 件](account-manage.md)
>* [管理 [!DNL ChatGPT Ads] 会話型広告キャンペーン、広告グループ、広告](campaign-manage.md)
