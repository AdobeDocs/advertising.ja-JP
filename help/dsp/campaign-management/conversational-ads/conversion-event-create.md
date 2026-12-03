---
title: '[!DNL ChatGPT Ads]のコンバージョンイベントを作成'
description: ピクセルベースのコンバージョンイベントを作成して、ChatGPT広告キャンペーンを追跡または最適化する方法を説明します。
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
source-wordcount: '198'
ht-degree: 0%
---
# [!DNL ChatGPT Ads]のコンバージョンイベントを作成

*Beta機能*

コンバージョンイベントは、[!DNL ChatGPT Ads] キャンペーンを測定するためのweb サイトのアクションを定義します。 [&#x200B; キャンペーン &#x200B;](campaign-manage.md#campaign-settings)を設定する際に、コンバージョンイベントを選択して、キャンペーンのコンバージョンとしてカウントするweb サイトアクションを定義できます。

イベントを作成する前に、コンバージョンアクティビティのソースとして使用する会話型広告アカウントに対して、[&#x200B; トラッキングピクセル &#x200B;](conversion-pixel-create.md)を作成します。

1. メインメニューで、**[!UICONTROL Conversational Ads Beta]**&#x200B;をクリックします。

1. サブメニューで、**[!UICONTROL Conversions]**&#x200B;をクリックします。

1. 右上で、広告主と[!DNL ChatGPT Ads] アカウントを選択します。

1. 「**[!UICONTROL Conversion Events]**」タブをクリックします。

1. **[!UICONTROL Create event]**&#x200B;をクリックします。

1. イベント設定を指定します。

   * **[!UICONTROL Conversion name]:** 1 ～ 30文字の名前を入力してください。 この名前は、レポートとキャンペーン設定に表示されます。

   * **[!UICONTROL Data source]:** Selectは、イベントを送信するピクセルです。

   * **[!UICONTROL Base event]:**&#x200B;は、*注文作成済み*&#x200B;または&#x200B;*リード作成済み*&#x200B;など、トラッキングするアクションをSelectします。 カスタムアクションを指定するには、**[!UICONTROL Enter custom event]**&#x200B;を選択し、**[!UICONTROL Custom event name]**&#x200B;を入力します。 1 ～ 64個の小文字、数字、アンダースコア （`_`）、またはハイフン （`-`）を使用します。 カスタムイベント名をビルトインイベント名または`custom`にすることはできません。

   * **[!UICONTROL Attribution window]:** Select *7日*、*14日*、または&#x200B;*30日* （デフォルト）。

1. **[!UICONTROL Create event]**&#x200B;をクリックします。

>[!MORELIKETHIS]
>
>* DSP[&#128279;](about.md)の会社概要 [!DNL ChatGPT Ads] 
>* [&#x200B; トラッキングピクセルの作成](conversion-pixel-create.md)
>* [会話型広告キャンペーンの管理](campaign-manage.md)
