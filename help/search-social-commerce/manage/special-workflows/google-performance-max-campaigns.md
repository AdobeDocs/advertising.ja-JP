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
source-git-commit: e8b0ea68e69738457b4cd7b7384209ff92216736
workflow-type: tm+mt
source-wordcount: '762'
ht-degree: 0%
---
# パフォーマンスの最大数[!DNL Google Ads]件のキャンペーンを実装

[!DNL Google Ads] パフォーマンスの最大キャンペーンでは、広告グループ、広告、キーワードを設定していません。 代わりに、キャンペーン設定内で、見出し、説明、アップロードされた画像、ロゴ、および[!DNL YouTube videos]を含む1つ以上のアセットグループを指定します。 [!DNL Google Ads]は、チャネル （[!DNL YouTube]、[!DNL Gmail]、または[!DNL Search]など）に基づいて、アセットを自動的に組み合わせて広告を配信します。

パフォーマンス データを表およびトレンドチャート形式で表示する既存のパフォーマンスの最大キャンペーンは、[!UICONTROL Manage] > [!UICONTROL Campaigns] ビューで表示できます。 キャンペーンレベルのパフォーマンスデータは、レポートおよびAdobe Analyticsでも利用できます（[Analyticsとの統合](/help/integrations/analytics/overview.md)を持つ広告主向け）。 アセットグループのパフォーマンスデータは、「[[!UICONTROL Google Asset Group Performance Report]](/help/search-social-commerce/reports/management/specialty/google-asset-group-performance-report.md)」で利用できます。 パフォーマンスの最大キャンペーンのパフォーマンスデータを[!DNL Analytics]で表示するには、キャンペーンで[&#x200B; アップグレードされたAMO ID トラッキングコード &#x200B;](https://experienceleague.adobe.com/ja/docs/analytics/components/dimensions/amo-id#dimension-items) （キャンペーン IDと広告グループ IDをトラッキング）を使用する必要があります。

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

## ベストプラクティス

* 製品カテゴリやサービスの種類など、共通のテーマを中心に各アセットグループを整理します。 同じグループのアセットを組み合わせて広告を作成することもできるので、それらが一緒に動作することを確認します。 より多くの広告フォーマットやインベントリに対応するために、高品質なテキスト、画像、動画のアセットを幅広く提供します。 [!DNL Google Ads]のヘルプ「[&#x200B; アセットグループの仕組み](https://support.google.com/google-ads/answer/10724748?hl=en)」を参照してください。

* 新しいキャンペーンを少なくとも6週間実行して、[!DNL Google Ads]人にマシンラーニングでデータを収集し、結果を評価する前にパフォーマンスを最適化する時間を提供します。 この最初の学習期間中は、予算、入札戦略、キャンペーン状況の頻繁な変更を避けます。 [!DNL Google Ads]のヘルプ「[すべてのビジネスタイプのPerformance Max キャンペーンの最適化のヒント &#x200B;](https://support.google.com/google-ads/answer/11385582?hl=en)」を参照してください。

## 検索キャンペーンとのインタラクション

Performance maxのキャンペーンは、キーワードベースの検索キャンペーンを補完します。 [!DNL Google Ads]は、同じアカウント内の複数のキャンペーンが検索に一致する場合に、対象となる広告が提供する広告を決定します。

* 検索語句と同じ完全一致キーワードが、パフォーマンス最大数キャンペーンよりも優先されます。 これは、あらゆる種類の一致する検索キーワードに対して、包括的に好まれるものではありません。

* 同じフレーズと幅広い一致キーワードとパフォーマンスの最大検索テーマは、次のレベルの優先度を持っています。 検索語と同一でない候補の場合、[!DNL Google Ads]は関連性を考慮します。 候補者の優先順位が同じ場合、広告ランクが最も高い広告が優先されます。

* [!DNL AI Max]件の検索語句の一致とパフォーマンスの最大数の両方の対象となる検索の場合、[!DNL Google Ads]は広告ランクを使用して、提供する広告を選択します。

これらの設定は、実施要件に依存します。 予算の制限、ターゲティング、検索数の減少、未承認の広告やランディングページなどは、検索キャンペーンの提供を妨げる可能性があります。 この設定は、ショッピング広告の形式にも適用されません。

詳細および例外については、[!DNL Google Ads]のヘルプ「[Google Ads アカウント内での広告グループおよびアセットグループの優先順位付けについて](https://support.google.com/google-ads/answer/2756257?hl=en)」および「[検索キャンペーンのAI Maxに関するよくある質問](https://support.google.com/google-ads/answer/15913066?hl=en)」を参照してください。

## [!DNL Google Ads]の旅行目標のパフォーマンスの最大値

[!DNL Google Ads]では、ホテルが広告チャネル全体で予約を促進できるよう、旅行目標のパフォーマンスの最大値も提供しています。 プロパティに特化したアセットグループを使用して、ホテルデータから画像、見出し、説明、URLを提案できます。 [!DNL Google Ads]でプロパティ リストを作成するか、既存の[!DNL Hotel Center] アカウントをリンクし、プロパティ固有のレポートを使用して各ホテルのパフォーマンスを評価できます。 [!DNL Google Ads]内で直接旅行目標キャンペーンを設定します。 プロパティ固有の設定とレポートについては、[!DNL Google Ads]のヘルプ「[旅行の目標に関するパフォーマンスの最大値](https://support.google.com/google-ads/answer/12200336?hl=en)」および「[旅行の目標に関するオンボーディング &#x200B;](https://support.google.com/google-ads/answer/12415140?hl=en)」を参照してください。
