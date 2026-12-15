---
title: （新しいUI）ポートフォリオのステータスの変更
description: ポートフォリオ設定を開かずに、ポートフォリオのステータスを変更したり、1つ以上の非アクティブなポートフォリオを削除したりする方法について説明します。
feature: Search Portfolios, Search Optimization
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '457'
ht-degree: 0%
---
# （新しいUI）ポートフォリオのステータスの変更

*Beta機能*

完全なポートフォリオ設定を開かずに、[&#x200B; ポートフォリオのステータス &#x200B;](/help/search-social-commerce/manage/portfolios/portfolio-about.md#portfolio-status)をすばやく変更できます。

関連するキャンペーンのコスト/クリック/インプレッションデータと収益データの収集を停止するには、ポートフォリオを削除します。 ポートフォリオを削除すると、Search, Social, &amp; Commerce内で使用できなくなります。

ポートフォリオステータスへのすべての変更は、ポートフォリオの変更履歴に記録されます。

>[!NOTE]
>
>[&#x200B; ポートフォリオバルクシート &#x200B;](portfolio-bulksheets.md)を使用して、複数のポートフォリオのステータスを変更できます。

## [!UICONTROL Portfolios] ビューからポートフォリオを最適化、アクティブ化、または非アクティブ化する

1. メインメニューで、**[!UICONTROL Manage]>[!UICONTROL Portfolios]**&#x200B;をクリックします。

1. ポートフォリオ行の上にカーソルを置き、[!UICONTROL Portfolio Status]の横にある![編集](/help/search-social-commerce/assets/edit.png "編集")をクリックします。

1. ステータスの変更：

   * 非アクティブまたは最適化されたポートフォリオをアクティブ化するには、**[!UICONTROL Active]**&#x200B;を選択します。

   * アクティブなポートフォリオまたは最適化されたポートフォリオを非アクティブ化するには、**[!UICONTROL Inactive]**&#x200B;を選択します。

   * アクティブなポートフォリオを最適化（起動）するには：

     1. Select **[!UICONTROL Optimized]**。

     1. 確認メッセージで、**[!UICONTROL Update]**&#x200B;をクリックします。

     1. 追加の確認メッセージが表示された場合は、プロンプトに従って変更を適用します。

     >[!NOTE]
     >
     >* ステータスを「最適化」に変更できるのは、ポートフォリオが既にアクティブで、少なくとも1つのアクティブな広告とキーワード/プレースメントを含む少なくとも1つのアクティブなキャンペーンが含まれている場合のみです。
     >* ステータスを「最適化」に変更する前に、広告主のweb ページにコンバージョントラッキングタグを実装する必要があります。 さらに、ベストプラクティスは、[&#x200B; ベースライン分析](portfolio-establish-baseline.md)を実行することです。
     >* 新しいポートフォリオを起動する場合は、開始日が今日またはそれ以降であることを確認してください。
     >* パフォーマンスが不安定であっても、最適化後1週目にポートフォリオを変更するのは避けてください。
     >* Search, Social, &amp; Commerceがポートフォリオの最適化を開始したら、今後のキャンペーン予算と（該当する場合）入札変更（該当する場合）をすべて管理します。 Search, Social, &amp; Commerceは、広告ネットワーク内から加えた変更を上書きします。
     >* キャンペーンのバルクシートを作成して投稿することで、ポートフォリオで最適化されたCPC キャンペーンに一時的に手動入札を設定できます。 投稿されたデータから生じる入札変更は、1日適用されます。 その後、Search, Social, &amp; Commerceは、独自の最適化戦略に従って入札額の設定を再開します。

## [!UICONTROL Portfolios] ビューから1つ以上の非アクティブなポートフォリオを削除

削除できるのは、非アクティブなポートフォリオのみです。 ポートフォリオが最適化またはアクティブな場合は、削除するオプションが表示される前に、まずステータスを非アクティブに変更する必要があります。

1. メインメニューで、**[!UICONTROL Manage]>[!UICONTROL Portfolios]**&#x200B;をクリックします。

1. 次のいずれかの操作を行います。

   * 単一の非アクティブなポートフォリオを削除するには：

     1. ポートフォリオ行の上にカーソルを置き、**[!UICONTROL ...]>[!UICONTROL Delete]**&#x200B;をクリックします。

     1. 確認メッセージで、**[!UICONTROL Confirm]**&#x200B;をクリックします。

   * 1つ以上の非アクティブなポートフォリオを削除するには：

     1. 削除する各非アクティブなポートフォリオの横にあるチェックボックスをSelectします。

     1. 一括操作ツールバーで、![削除](/help/search-social-commerce/assets/delete-new.png "削除")をクリックします。

     1. 確認メッセージで、**[!UICONTROL Confirm]**&#x200B;をクリックします。

>[!MORELIKETHIS]
>
>* [&#x200B; ポートフォリオを作成](portfolio-create.md)
>* [&#x200B; （新しいUI） ポートフォリオの編集](portfolio-edit.md)
>* [&#x200B; ポートフォリオについて](portfolio-about.md)
