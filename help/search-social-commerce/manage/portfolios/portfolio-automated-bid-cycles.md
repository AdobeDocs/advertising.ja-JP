---
title: ポートフォリオの自動入札サイクル
description: 最適化されたポートフォリオのために、入札、入札調整、キャンペーン予算がいつ変更されるのかを確認できます。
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
source-wordcount: '360'
ht-degree: 0%
---
# ポートフォリオの自動入札サイクル

Search, Social, &amp; Commerceは、以下のタイミングで、最適化されたポートフォリオ内のCPC キャンペーンの入札額および自動入札調整を変更する場合があります。 すべての時間は広告主のタイムゾーンに属します。

## 入札および入札調整の実行 {#bid-execution}

| 実行時間 | 適用可能なポートフォリオ | 条件 |
| --- | --- | --- |
| 00:00 （真夜中） | 最適化されたすべての対象ポートフォリオ | 通常の日別入札実行サイクルが開始されます。 |
| 07:00-11:00、毎時 | 日中の最適化が有効になっているレガシーキーワードレベルの対象ポートフォリオ | [!DNL Google Ads]および[!DNL Microsoft Advertising] キャンペーンの入札単位に対して、必要に応じて変更が行われます。 |
| 12時（正午） | 対象となる最適化ポートフォリオ | [!UICONTROL Automatically adjust campaign budget limits]が有効になっている場合、11:30までに行われた費用ターゲットの変更には、通常の実行サイクル間の予算と入札の変更が必要になる場合があります。 日内最適化を使用するポートフォリオの場合、入札変更が必要ない場合、このサイクルはスキップされます。 |
| 13:00-17:00、毎時 | 日中の最適化が有効になっているレガシーキーワードレベルの対象ポートフォリオ | [!DNL Google Ads]および[!DNL Microsoft Advertising] キャンペーンの入札単位に対して、必要に応じて変更が行われます。 |

デバイス、場所、またはオーディエンスの入札調整が自動で有効になっている場合、関連する調整は同じ実行時に変更される場合があります。

>[!NOTE]
>
>入札額や入札額の調整は、トレンドが安定しており、予測と一致している場合や、変更が収益に影響を与えない場合は変更されません。 また、インプレッション入札がゼロなため、ポートフォリオが20%以上超過した場合も変更されません。

## キャンペーン予算の調整 {#budget-adjustments}

[!UICONTROL Automatically adjust campaign budget limits]が有効になっている場合、キャンペーンの予算調整は、通常の入札実行の前の21:00に開始されます。 定期的な実行サイクルの間にポートフォリオ支出目標を変更すると、正午にキャンペーン予算の調整が必要になる場合もあります。

[!UICONTROL Enable Intraday Model And Optimize]を持つ従来のキーワードレベルのポートフォリオの場合、[!DNL Google Ads]および[!DNL Microsoft Advertising]のキャンペーン予算に必要な変更は、正午まで待つのではなく、1時間後に実行されます。 例えば、10:30に変更を行うと、11:00に予算調整が行われる場合があります。

ハイブリッドポートフォリオでは、キャンペーン予算を1日に複数回調整する個別の[!UICONTROL Enable Intraday Pacing] オプションがあります。 これは、従来の日中の入札実行スケジュールではありません。 適用性と両方のオプションの概要については、「[&#x200B; ポートフォリオについて](portfolio-about.md#intraday-bidding)」を参照してください。

「[&#x200B; ポートフォリオの変更履歴と入札変更履歴を表示](portfolio-view-change-history.md)」を使用して、入札変更を確認できます。

>[!MORELIKETHIS]
>
>* [&#x200B; ポートフォリオについて](portfolio-about.md)
>* [Portfolio設定](portfolio-settings.md)
>* [&#x200B; ポートフォリオの変更履歴と入札変更履歴を表示](portfolio-view-change-history.md)
>* [&#x200B; ポートフォリオパフォーマンスの監視と管理](portfolio-monitor-manage-performance.md)
