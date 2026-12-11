---
title: パフォーマンスの最大数[!DNL Google Ads]件のキャンペーンを実装
description: '[!DNL Google Ads] パフォーマンス最大キャンペーンを設定するためのワークフローについて説明します。'
exl-id: 4208774c-e4dd-499d-987e-933fe073c04f
feature: Search Campaign Management
TQID: 'https://experienceleague.adobe.com/2vNnyo0W66ZuIZ3cY1nlSYWTjEPOiNXkc-ppbuxNMnI'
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
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '334'
ht-degree: 0%
---
# パフォーマンスの最大数[!DNL Google Ads]件のキャンペーンを実装

[!DNL Google Ads] パフォーマンスの最大キャンペーンでは、広告グループ、広告、キーワードを設定していません。 代わりに、キャンペーン設定内で、見出し、説明、アップロードされた画像、ロゴ、および[!DNL YouTube videos]を含む1つ以上のアセットグループを指定します。 [!DNL Google Ads]は、チャネル （[!DNL YouTube]、[!DNL Gmail]、または[!DNL Search]など）に基づいて、アセットを自動的に組み合わせて広告を配信します。

パフォーマンス データを表およびトレンドチャート形式で表示する既存のパフォーマンスの最大キャンペーンは、[!UICONTROL Manage] > [!UICONTROL Campaigns] ビューで表示できます。 キャンペーンレベルのパフォーマンスデータは、レポートおよびAdobe Analyticsでも利用できます（[Analyticsとの統合](/help/integrations/analytics/overview.md)を持つ広告主向け）。 アセットグループのパフォーマンスデータは、「[[!UICONTROL Google Asset Group Performance Report]](/help/search-social-commerce/reports/management/specialty/google-asset-group-performance-report.md)」で利用できます。 パフォーマンスの最大キャンペーンのパフォーマンスデータを[!DNL Analytics]で表示するには、キャンペーンで[&#x200B; アップグレードされたAMO ID トラッキングコード &#x200B;](https://experienceleague.adobe.com/en/docs/analytics/components/dimensions/amo-id#dimension-items) （キャンペーン IDと広告グループ IDをトラッキング）を使用する必要があります。

>[!NOTE]
>
>* 画像やロゴをアップロードしたり、[!UICONTROL Asset Library]から選択したりできます。 [!DNL Google Merchant Center]個の製品フィードへのリンクはサポートされていません。
>* 必要な設定のみが使用できます。 オプションの設定については、[!DNL Google Ads] エディターにログインしてください。
>* リストグループのサポートは利用できません。 リスト グループのデータを管理および表示するには、[!DNL Google Ads] エディターにログインします。

## [!DNL Google Ads] パフォーマンス最大キャンペーンを設定する手順

パフォーマンスの最大キャンペーンは、[!UICONTROL Manage] > [!UICONTROL Campaigns] ビューから個別に設定できます。

1. [&#x200B; 「[!UICONTROL Basic Settings]」タブで&#x200B;**[!UICONTROL Campaign Type]**&#x200B;を&#x200B;**[!UICONTROL Performance Max]**&#x200B;に設定してキャンペーン &#x200B;](/help/search-social-commerce/manage/campaigns/campaign-manage.md#campaign-create)を作成します。

   [!UICONTROL Campaign Details]、[!UICONTROL Budget Options]、[!UICONTROL Campaign Targeting]、[!UICONTROL URL Options]の各タブの設定を指定してください。 「[!UICONTROL Additional Campaign Information]」タブで、オプションで「**[!UICONTROL Negative Keywords]**」と入力し、「**[!UICONTROL Negative Websites]**」と入力するか、**[!UICONTROL Campaign Tracking]** オプションを上書きします。

1. キャンペーン設定の「[!UICONTROL Asset Groups]」セクションで、アセットグループを作成し、キャンペーンのアセットを指定します。

   1. 画像、ロゴ、オプションの[!DNL YouTube]動画など、最初のアセットグループの設定を指定します。 画像やロゴをアップロードしたり、[!UICONTROL Asset Library]から選択したりできます。ビデオの場合は、URLを入力したり、[!UICONTROL Asset Library]からビデオを選択したりできます。

      要件と仕様については、[&#x200B; アセットグループ設定の説明](/help/search-social-commerce/manage/campaigns/campaign-settings-google.md)を参照してください。

   1. 必要に応じてアセットグループを追加します。

1. **[!UICONTROL Review and Save]**&#x200B;をクリックして設定を確認し、**[!UICONTROL Create]**&#x200B;をクリックします。

1. （オプション）最適化のためにキャンペーンをハイブリッドポートフォリオに追加します。
