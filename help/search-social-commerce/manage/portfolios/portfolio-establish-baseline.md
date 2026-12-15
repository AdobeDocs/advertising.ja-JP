---
title: ポートフォリオパフォーマンスのベースラインの確立
description: ポートフォリオを立ち上げる前に、過去のデータ、モデルのカバレッジ、シミュレーションを評価する方法を説明します。
feature: Search Portfolios, Search Optimization
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 893a7eac-45bd-56c2-a120-18db6d297dcc
    internal-label: Search Portfolios
  - id: ae57d55f-b168-5358-b114-c3974b1b3d77
    internal-label: Search Optimization
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: c2296997-5d79-4905-b32e-99b5aa892429
    internal-label: Search optimization
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: 523beea4f9ddf150119d06c7f116fac4b4bac08b
workflow-type: tm+mt
source-wordcount: '656'
ht-degree: 0%
---
# ポートフォリオパフォーマンスのベースラインの確立

ポートフォリオを立ち上げる前に、お客様またはAdobeのアカウントチームは、パフォーマンスのベースラインを設定する必要があります。 Search, Social, &amp; Commerceでは、過去のコストとコンバージョンのデータを利用してパフォーマンスを予測するため、モデルを構築し、現在の予算やパフォーマンス目標に対するポートフォリオの可能性を評価するには、十分な信頼性の高いデータが必要です。

1. データ収集とモデリングの開始：

   * クリックとコンバージョンの追跡が実装され、目的の指標が使用可能であることを確認します。 「[Search, Social, &amp; Commerce](/help/search-social-commerce/tracking/tracking-about.md)のトラッキングについて」を参照してください。

   * 最適化なしでデータをモデル化するには、ポートフォリオを&#x200B;**[!UICONTROL Active]**&#x200B;に設定します。 「[&#x200B; ポートフォリオのステータスの変更](portfolio-change-status.md)」を参照してください。

   * ポートフォリオ設定で、[!UICONTROL Start Modeling From]を使用して完全なデータを含む最初の日付を選択するか、ポートフォリオがアクティブになったときにモデリングを開始するには空白のままにします。 不正確または不完全なデータを含む日付は必要に応じて除外します。

   * データを収集するのに十分な時間を確保しましょう。 Adobe Advertising ピクセルベースのコンバージョントラッキングを使用している広告主の場合、少なくとも14日間データを収集します。 ローンチ前にシミュレーションを評価する際には、少なくとも2週間のデータを使用する。

   既存の広告ネットワークアカウントに過去の収益フィードデータを提供する場合、Search, Social, &amp; Commerceは、それらのアカウントと同期すると過去のクリックデータを取得します。

1. （CPCおよびeCPC入札ユニット）十分な入札ユニットにコストと収益モデルがあるかどうかを評価します。

   * [&#x200B; コストモデルカバレッジ &#x200B;](/help/search-social-commerce/glossary.md#c-d)は、コストモデルを構築するのに十分な露出を持つ入札単位を示します。

   * [収益モデルのカバレッジ &#x200B;](/help/search-social-commerce/glossary.md#q-r)は、収益モデルを持つ入札単位を示します。

   適切なカバレッジは、ポートフォリオの予算、サイズ、キャンペーンミックスによって異なります。各ポートフォリオに対して最小の割合があるわけではありません。 例えば、1日の予算が10,000 USDで、モデル化された入札単位が10個しかないポートフォリオは、ブランド条件のみが含まれていない限り、ローンチの候補として適していない可能性があります。 数百万個の入札単位を持つが、コストモデルのカバー率がわずか1%、収益モデルのカバー率が0.05%のポートフォリオでは、ローンチ前により多くの露出が必要になる場合もあります。

   「[&#x200B; ポートフォリオパフォーマンスの詳細を表示](portfolio-details.md)」を使用して、個々の入札単価の予測と過去のパフォーマンスを確認します。

1. （CPCおよびeCPC入札ユニット）不適切なモデルのカバレッジを調査します。

   * *露出が低い：* キャンペーンの予算上限を繰り返し設定することなく、適切なキーワードに対して代表的な入札レベルで十分なインプレッション数とクリック数を提供します。 徐々に入札を増やし、結果を監視します。

   * *低コストモデルのカバー範囲：*&#x200B;入札額が少ないか、市場規模が限られているかによって、露出が妨げられていないか確認します。 ポートフォリオの学習とゼロインプレッション露出の設定を確認します。 現在のコントロールは[!UICONTROL Set Learning Budget]と[!UICONTROL Manually manage zero impression bid units]です。それらの適用性は異なります。 「[&#x200B; ポートフォリオについて](portfolio-about.md#learning-and-exposure)」を参照してください。

   * *収益モデルのカバレッジが低い：* ポートフォリオに数千の入札単位がまだ評価中の場合は、カバレッジを再確認する前に少なくとも1週間は許可してください。 キャンペーン予算でトラフィックが制限されている場合は、[!UICONTROL Automatically adjust campaign budget limits]を確認してください。 入札額が低すぎる場合は、学習と露出の設定を確認しましょう。

   * *収益性が低い：*&#x200B;効果的でない入札単位の削除、関連する入札単位の追加、または負のキーワードの追加を検討してください。 「[&#x200B; ポートフォリオパフォーマンスの監視と管理](portfolio-monitor-manage-performance.md#bid-unit-set)」を参照してください。

   学習と自動的な予算調整は、最適化中に有効になります。 積極的なポートフォリオでは、入札や予算を最適化することなくデータのモデリングを続けます。

1. 「[[!UICONTROL Portfolio Report]](/help/search-social-commerce/reports/management/basic-advanced/portfolio-report.md)」を使用して実際のパフォーマンスを監視します。 ポートフォリオの目的に、すべてのコンバージョン指標を含めます。

1. ポートフォリオの現在の設定を使用してカスタムシミュレーションを実行し、現在の予算またはターゲットでのベースラインパフォーマンスを推定します。

   カスタムシミュレーションを実行するには、[!UICONTROL Create Simulation]権限が必要です。 「[&#x200B; シミュレーションを[!UICONTROL Portfolios] ビュー](portfolio-create-simulation.md#run-simulation)から実行してダウンロードする」を参照してください。

   広告主の過去の結果と予想を比較します。 予測されるパフォーマンスが予想よりも低い場合は、起動前に問題を調査して解決します。 別のシミュレーションで異なるパラメーターをテストしてから、ポートフォリオ設定を調整する必要がある場合があります。

1. （目的と通貨が同じ複数のアクティブまたは最適化されたポートフォリオ） [!UICONTROL Spend Planner]を使用して、ポートフォリオセット全体の予算配分を評価します。 「[[!UICONTROL Spend Planner]](/help/search-social-commerce/plan/spend-planner.md)の使用」を参照してください。

ベースラインが計画された戦略をサポートし、ポートフォリオがローンチ要件を満たしている場合は、ステータスを&#x200B;**[!UICONTROL Optimized]**&#x200B;に変更します。 「[&#x200B; ポートフォリオの起動と管理の概要](portfolio-launch-manage.md#initial-setup)」を参照してください。

>[!MORELIKETHIS]
>
>* [&#x200B; ポートフォリオについて](portfolio-about.md)
>* [&#x200B; ポートフォリオの起動と管理の概要](portfolio-launch-manage.md)
>* [Portfolio設定](portfolio-settings.md)
>* [&#x200B; ポートフォリオパフォーマンスの詳細を表示](portfolio-details.md)
>* [&#x200B; シミュレーションを[!UICONTROL Portfolios] ビューから実行してダウンロード &#x200B;](portfolio-create-simulation.md)
>* [&#x200B; ポートフォリオパフォーマンスの監視と管理](portfolio-monitor-manage-performance.md)
