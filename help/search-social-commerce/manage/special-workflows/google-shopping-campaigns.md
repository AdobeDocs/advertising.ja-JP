---
title: '[!DNL Google Ads]件のショッピング キャンペーンを実装'
description: '[!DNL Google Ads]個のショッピング キャンペーンを設定するためのワークフローについて説明します。'
exl-id: d80370d9-534d-4854-b7d3-1384a84320ad
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/9xk2sCRBNJdRI1az99RyUkAlL-8P9s3OD70Htmnt4r8'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '467'
ht-degree: 0%
---
# [!DNL Google Ads]件のショッピング キャンペーンを実装

ショッピング キャンペーンの広告では、既存の[!DNL Google Merchant Center]製品フィードの製品に関するデータを使用して、広告を表示する方法と場所を決定します。

[!DNL Google Ads] キャンペーンは、[!UICONTROL Campaign Type] 「[!UICONTROL Shopping Network]」を使用して[!DNL Google Shopping Network]をターゲットにできます。 [!DNL Google Shopping] キャンペーンの設定には、優先度（[!UICONTROL High]、[!UICONTROL Medium]、または[!UICONTROL Low]）が含まれます。 キャンペーンレベルの設定を使用して、ショッピング広告にローカルインベントリ情報を表示することもできます。

広告グループレベルでマルチレベル *[商品グループ](/help/search-social-commerce/manage/product-groups-manage.md)*&#x200B;を設定することで、ショッピング広告に表示する商品を制御できます。 製品グループは、あらゆる製品属性（カテゴリ、製品タイプ、ブランド、条件、製品ID、およびカスタムラベル）に基づいています。また、「[!UICONTROL All Products]」を含めずに、入札に含めたり除外したりするための製品グループを最大7 レベルまで作成できます。 最も低いレベルの製品グループに入札を設定し、一致するすべての製品に同じ入札を使用できます。 同じ製品が複数のキャンペーンに含まれている場合、[!DNL Google Ads]は、最初にキャンペーンレベルの優先順位を使用して、どのキャンペーン（および関連する入札）が広告オークションの対象となるかを判断します。 すべてのキャンペーンの優先順位が同じ場合、入札額が最も高いキャンペーンが実施要件を満たします。

## [!DNL Google Ads]件のショッピング キャンペーンを設定する手順

[!DNL Google Shopping]の[在庫フィード テンプレート &#x200B;](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/inventory-feeds-about.md) （従来のUI）を使用するか、[&#x200B; バルクシート &#x200B;](/help/search-social-commerce/set-up/bulksheets/about.md)を使用するか、個別にショッピング キャンペーンを設定できます。 次の手順には、個々のエンティティを作成するためのリンクが含まれています。

1. [!DNL Google Merchant Center] アカウントを設定し、製品データを入力します。

1. [Search、Social、およびCommerceが [!DNL Google Merchant Center]  アカウント &#x200B;](/help/search-social-commerce/library/merchant-account-manage.md#create-merchant-account)からデータをダウンロードできるようにします。

1. [&#x200B; 「[!UICONTROL Basic Settings]」タブで&#x200B;**[!UICONTROL Campaign Type]**&#x200B;を&#x200B;**[!UICONTROL Shopping Network]**&#x200B;に設定してキャンペーン &#x200B;](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create)を作成します。

1. [&#x200B; キャンペーン内に広告グループ &#x200B;](/help/search-social-commerce/manage/ad-groups/ad-group-manage.md#ad-group-create)を作成し、[!UICONTROL Budget Options] タブにデフォルトの&#x200B;**[!UICONTROL Bid]**&#x200B;を設定します。

   個々の製品グループのデフォルト入札を上書きできます。

1. 広告グループの製品グループを作成します。

   1. [製品グループ「[!UICONTROL All Products]」を作成](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products)します。

   1. （オプション） [子製品グループを作成](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child)。

   >[!NOTE]
   >ショッピング広告を作成する必要はありません。 広告グループに広告エンティティが含まれていない場合でも、[!DNL Google Ads]には製品の広告が表示されます。

1. （オプション）広告のクリックを追跡するには、ショッピング広告の[&#x200B; トラッキングテンプレート形式](/help/search-social-commerce/tracking/formats-click-tracking-google.md)を使用してトラッキング URLを作成し、アカウント、キャンペーン、製品グループの設定で&#x200B;**[!UICONTROL Tracking Template]**&#x200B;に追加します。

1. [&#x200B; レポートの生成](/help/search-social-commerce/reports/management/report-manage.md)によるパフォーマンスの監視：「[[!UICONTROL AdWords Shopping Performance Report]](/help/search-social-commerce/reports/management/specialty/adwords-shopping-performance-report.md)」と「[[!UICONTROL Product Group Report]](/help/search-social-commerce/reports/management/basic-advanced/product-group-report.md)」。

1. 必要に応じて：

   1. [&#x200B; キャンペーン設定を編集](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-edit)して、キャンペーン予算を調整します。

      キャンペーンがポートフォリオの一部である場合、ポートフォリオ設定「[!UICONTROL Auto adjust campaign budget limits]」を使用すると、Search, Social, &amp; Commerceでポートフォリオ内のすべてのキャンペーンの予算を最適化できます。

   1. [広告を作成する必要がなくなった既存の製品グループ &#x200B;](/help/search-social-commerce/manage/product-groups-manage.md#node-edit-maxcpc)、[製品グループ &#x200B;](/help/search-social-commerce/manage/product-groups-manage.md#node-delete)の最大入札額を調整するか、[新しい&quot;[!UICONTROL All Products]&quot;製品グループ &#x200B;](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-all-products)または[新しい子製品グループ &#x200B;](/help/search-social-commerce/manage/product-groups-manage.md#product-group-create-child)を追加して追加製品の広告を作成します。

>[!NOTE]
>
>* [&#x200B; バルクシート &#x200B;](/help/search-social-commerce/set-up/bulksheets/bulksheet-data-formats/bulksheet-data-google.md)および[在庫フィードテンプレート &#x200B;](/help/search-social-commerce/legacy-ui/campaign-management/inventory-feeds/ad-templates/template-google-shopping.md) （従来のUI）を使用して[!DNL Google Shopping] キャンペーンと製品グループを管理するための必須フィールドを参照してください。
>* [!DNL Google Shopping] キャンペーンについて詳しくは、[[!DNL Google Ads]  ドキュメント &#x200B;](https://support.google.com/google-ads/answer/2454022)を参照してください。
