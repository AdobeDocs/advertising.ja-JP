---
title: '[!DNL Google Ads]件の動的検索広告を実装'
description: '[!DNL Google Ads]動的検索広告を設定するためのワークフローについて説明します。'
exl-id: 69e5069f-3f82-4ee3-841a-0c1292677223
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2HsYFUdcvlEr9-LZHMtgS07jZ5A0DOMEj-byGZlf6aE'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '599'
ht-degree: 0%
---
# [!DNL Google Ads]件の動的検索広告を実装

クリエイティブレベルまたはキーワードレベルおよびクリエイティブレベルのトラッキングのみを含む&#x200B;*[!DNL Google Ads]件の検索専用キャンペーン*

動的検索広告では、広告を表示するタイミングを決定するために、キーワードではなくweb サイトのコンテンツを使用します。 動的検索広告のターゲティングに使用するコンテンツが含まれるweb サイトのページを定義するには、広告グループに個別の動的検索目標を設定するか、web サイトのコンテンツを使用して広告をターゲティングするキャンペーンレベルの設定を選択します。

動的検索広告は、個別に設定することも、バルクシートを使用して設定することもできます。 次の手順には、個々のエンティティを作成するためのリンクが含まれています。

## [!DNL Google Ads]件の動的検索広告を設定する手順

1. [動的検索広告用のキャンペーン &#x200B;](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create)を作成します：

   1. 「[!UICONTROL Budget Options]」タブで、最初にキャンペーン予算を1日の検索キャンペーン費用の10%に設定します。

      広告の価値が証明されたら、後で予算を増やすことができます。

   1. （Web サイトのコンテンツに基づいて動的検索広告を[!DNL Google Ads]に表示する場合） **[!UICONTROL Website Domain]**&#x200B;のルートドメインと&#x200B;**[!UICONTROL DSA Language]**&#x200B;のドメインの言語を[!UICONTROL DSA Options] タブに指定します。

      >[!NOTE]
      >
      >ターゲットにするドメインは、[!DNL Google Ads] オーガニック検索インデックスでインデックス付けする必要があります。 また、ドメインに複数の言語のページが含まれており、そのすべてをターゲットにする場合は、言語別にキャンペーンを作成します。

      web サイトドメインを使用して広告をターゲティングしない場合は、広告グループごとに動的検索ターゲットを作成します（ステップ 4を参照）。 ターゲット [個別](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create)を作成するか、[&#x200B; バルクシート &#x200B;](/help/search-social-commerce/set-up/bulksheets/about.md)を使用できます。

   1. [!UICONTROL Basic Settings] タブで、**[!UICONTROL Campaign Type]**&#x200B;を&#x200B;**[!UICONTROL Search Network Only]**&#x200B;に設定します（表示ネットワークではありません）。

   1. （オプション）「[!UICONTROL Additional Campaign Information]」タブの「**[!UICONTROL Negative Keywords]**」のキーワードを除外します。

   1. （オプション）アカウントレベルのトラッキングテンプレートを上書きしますが、下位レベルで上書きできる「[!UICONTROL URL Options]」タブにキャンペーンレベル **[!UICONTROL Tracking Template]**&#x200B;を設定します。

      （サーバーサイドのトラッキングを行わないAdobe Analyticsを使用している広告主）検索、ソーシャル、およびCommerceから[!DNL Analytics]へのデータフィードのトラッキングを含めるには、アカウントレベル [!UICONTROL Landing Page Suffix]にAMO ID トラッキングコードを追加し、最終URLにコードを追加します。 下位レベルのサフィックスはアカウントレベルのサフィックスを上書きするので、そのサフィックスの上書きにAMO IDを含めます。 「 [!DNL Analytics]&#x200B;[&#128279;](/help/integrations/analytics/ids.md)様が使用するAdobe Advertising ID を参照してください。」

1. 次の手順を含め、キャンペーン内で[広告グループ &#x200B;](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create)を作成します。

   1. 「[!UICONTROL Ad Group Details]」タブで、**[!UICONTROL Ad Group Type]**&#x200B;を&#x200B;**[!UICONTROL Search Dynamic]**&#x200B;に設定します。

   1. 「[!UICONTROL Budget Options]」タブで、すべての広告のデフォルトの&#x200B;**[!UICONTROL Bid]**&#x200B;を設定します。

      個々の動的検索対象のデフォルト入札額を設定した場合は、その値を上書きできます。

   1. （オプション）「[!UICONTROL URL Options]」タブで広告グループレベル **[!UICONTROL Tracking Template]**&#x200B;を設定します。これは、より高いレベルのトラッキングテンプレートを上書きしますが、広告レベルで上書きできます。

1. [広告グループ内の各動的検索広告](/help/search-social-commerce/manage/ads/ad-manage.md#ad-create)を作成します。

   [!UICONTROL Basic Settings]のネットワーク、アカウント、キャンペーン、広告グループおよび広告タイプをSelectし、次に[展開された動的検索広告設定](/help/search-social-commerce/manage/ads/ad-settings-google-dsa.md)を指定します。

   [!DNL Google Ads]は、各広告の見出し、表示URL、およびランディングページ URLを動的に生成します。 オプションで、[!UICONTROL Tracking URL]の広告レベル **[!UICONTROL Tracking Template]**&#x200B;にリダイレクトとトラッキングを追加できます。これにより、より高いレベルのトラッキングテンプレートが上書きされます。

1. （キャンペーン設定の「[!UICONTROL DSA Options]」タブにドメインのルートドメインと言語を含めない場合は必須です。それ以外の場合はオプション） [広告グループの動的検索ターゲット &#x200B;](/help/search-social-commerce/targeting/dynamic-search-target-manage.md#auto-target-create)を作成します。 オプションで、広告グループレベルの入札をターゲットレベルの入札で上書きできます。

   ターゲットは、広告ネットワークが動的検索広告のターゲットとしてweb サイト内のページのすべてまたはサブセットを使用するかどうかを定義します。 パフォーマンスを最適に追跡するには、動的検索ターゲットごとに1つの広告グループでキャンペーンを設定し、すべての条件をターゲットとする広告グループを含めます。

1. 必要に応じて、[&#x200B; キャンペーン設定を編集](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit)して、キャンペーンの予算を調整し、キャンペーンから追加のキーワードを除外してトラフィックを絞り込みます。
