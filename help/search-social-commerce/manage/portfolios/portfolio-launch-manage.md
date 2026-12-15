---
title: ポートフォリオの立ち上げと管理の概要
description: ポートフォリオの起動と最適化のための初期設定と継続的な管理タスクについて説明します。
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
source-git-commit: 18a22fe3c29c3c318a18956dab68dd26514cf0e8
workflow-type: tm+mt
source-wordcount: '786'
ht-degree: 0%
---
# ポートフォリオの立ち上げと管理の概要

Adobe Advertisingは、それぞれの広告主と協力して、新しいポートフォリオを立ち上げるために必要なデータを設定します。 ローンチ後、Adobeアカウントチーム、エージェンシーチーム、または広告主は、ポートフォリオをモニタリングし、広告主の目標を達成するために必要に応じてそのコンポーネントと設定を調整します。 これらの作業に対する責任は、service level agreementによって異なります。

ポートフォリオを立ち上げることは、Search, Social, &amp; Commerceが最適化を開始するように、ステータスを最適化に変えることを意味します。 実行されるアクションは、ポートフォリオの種類とキャンペーン入札戦略によって異なります。「[&#x200B; ポートフォリオについて](portfolio-about.md#optimization-by-bid-strategy)」を参照してください。

初期セットアップと継続的な管理には、[&#x200B; ポートフォリオライフサイクルワークフロー](#portfolio-workflow)を使用します。 キャンペーンレベルおよび広告グループレベルの最適化を伴うポートフォリオに固有のガイダンスについては、[最適化に関する考慮事項](#campaign-ad-group-optimization)を参照してください。

## Portfolioのライフサイクルワークフロー {#portfolio-workflow}

### 初期設定と起動 {#initial-setup}

Adobe Advertisingでキャンペーンデータを使用できるようになったら、次のワークフローを使用します。 リンクされたトピックには、詳細な手順と要件が記載されています。

1. 既存の目的を使用しない限り、ビジネス目標を作成する。 「[目標を作成](/help/search-social-commerce/goals/objectives/objective-create.md)」を参照してください。

1. ポートフォリオを作成し、目的とキャンペーンを割り当て、設定を構成します。 「[Create a portfolio](portfolio-create.md)」および「[Portfolio settings](portfolio-settings.md)」を参照してください。

   キャンペーンレベルおよび広告グループレベルの最適化を伴うポートフォリオについては、コンバージョンデータ要件に関する「[&#x200B; ポートフォリオについて](portfolio-about.md#conversion-data)」と、以下の[起動に関する考慮事項](#launch-considerations)」も確認してください。

1. （オプション、従来のキーワードレベルのポートフォリオで実施可能な入札単位）入札制約を設定します。 「[制約の管理](/help/search-social-commerce/goals/constraints-manage.md)」を参照してください。

1. 最適化を実施する前に、クリック数と売上に関するデータを収集し、パフォーマンスのベースラインを確立しましょう。 「[&#x200B; ポートフォリオパフォーマンスのベースラインの設定](portfolio-establish-baseline.md)」を参照してください。

1. ベースライン分析で変更が必要であることが示された場合は、ポートフォリオ設定を調整します。 「[&#x200B; ポートフォリオの編集](portfolio-edit.md)」を参照してください。

1. ローンチ要件を確認し、アクティブなポートフォリオのステータスを&#x200B;**[!UICONTROL Optimized]**&#x200B;に変更します。 「[&#x200B; ポートフォリオのステータスの変更](portfolio-change-status.md)」を参照してください。

### 継続的な管理 {#ongoing-management}

ローンチ後は、引き続き結果を評価し、必要に応じてポートフォリオを調整します。

* カスタムアラートを使用して、日々パフォーマンスの問題を監視する。 ポートフォリオのパフォーマンス、キャンペーンエンティティ、レポートを確認し、トレンドを評価します。

* 予測パフォーマンスとシミュレーションを少なくとも週単位で確認し、実際のパフォーマンスと予測パフォーマンスの間の有意差を調査します。

* ビジネス目標や市場状況が変化した際に、ポートフォリオ予算、目的、モデリングパラメーター、および含まれる入札単位を調整します。

* 適格な従来のキーワードレベルのポートフォリオの場合は、必要に応じて入札制限を確認し、調整します。

* （オプション）ポートフォリオグループを使用して、結合されたパフォーマンスデータを表示します。 グループはレポートにのみ影響し、最適化には影響しません。 「[&#x200B; ポートフォリオグループの管理](portfolio-group-manage.md)」を参照してください。

これらの変更の頻度、レポート、ガイダンスについては、「[&#x200B; ポートフォリオパフォーマンスの監視と管理](portfolio-monitor-manage-performance.md)」を参照してください。

#### 必要に応じてポートフォリオステータスを変更します {#manage-status}

ポートフォリオステータスを変更して、モデリングと最適化を一時停止または再開するか、非アクティブなポートフォリオが不要になった場合に削除します。

手順については、「[&#x200B; ポートフォリオのステータスを変更](portfolio-change-status.md)」を参照してください。 完全なステータス定義については、「[&#x200B; ポートフォリオについて](portfolio-about.md#portfolio-status)」を参照してください。

#### 変更がいつ有効になるかを理解する {#execution-timing}

入札、入札調整、およびキャンペーン予算の実行時間については、「[&#x200B; ポートフォリオの入札サイクルの自動化](portfolio-automated-bid-cycles.md)」を参照してください。

## キャンペーンレベルおよび広告グループレベルの最適化におけるポートフォリオに関する考慮事項 {#campaign-ad-group-optimization}

次のローンチとテストに関する考慮事項は、キャンペーンレベルおよび広告グループレベルの最適化を伴うポートフォリオの[初期設定とローンチ &#x200B;](#initial-setup)および[継続的な管理](#ongoing-management) ワークフローを補完します。 これらの最適化レベルを使用するタイミングに関するガイダンスについては、「[&#x200B; ポートフォリオについて](portfolio-about.md#when-to-use)」を参照してください。

### ローンチの考慮事項 {#launch-considerations}

当初は、最近の実際の費用に基づく支出目標と1.5～2.0のキャンペーン予算乗数を設定し、日々の支出戦略を策定します。 乗数は厳しい支出制限ではありません。市場が不安定な場合や予算が柔軟でない場合は、低い値を使用してください。 キャンペーンの予算制限の計算方法については、「[&#x200B; ポートフォリオについて](portfolio-about.md#campaign-budgets)」を参照してください。

広告ネットワーク内で、ポートフォリオに割り当てられたキャンペーンの共有予算と共有入札戦略を無効にします。

最適化を有効にする前に、「[&#x200B; ポートフォリオパフォーマンスのベースラインを確立](portfolio-establish-baseline.md)」に従ってください。

### テストの最適化 {#testing}

プリテストとポストテストの比較を使用して、入札戦略の変更の影響とポートフォリオ最適化の影響を区別します。

#### [!DNL Google Ads] {#testing-google}

1. キャンペーン入札戦略をCPCからポートフォリオ外のスマート入札に変更するテスト。

1. ポートフォリオ外のスマート入札キャンペーンと、キャンペーンレベルまたは広告グループレベルの最適化を伴うポートフォリオ内のキャンペーンを比較します。

>[!IMPORTANT]
>
>コントロールキャンペーンとテストキャンペーンが予算を共有したり、キャンペーンの予算を変更したりして、両方の予算を変更するテスト設定を使用しないでください。 Search, Social, &amp; Commerceは、ポートフォリオの最適化をテストするために、キャンペーン予算を独自に管理する必要があります。

#### [!DNL Microsoft Advertising] {#testing-microsoft}

目標のアップロードをテストする場合は、キャンペーンがアップロードされた目標の指標に最適化を開始する前と後のパフォーマンスを比較します。 広告ネットワーク内のこれらの指標のROIとコンバージョン率の変化を測定。

季節的な期間、大規模な予算の変更、テストとは関係のない変更を避けて、アップロードされた指標を使用した効果を比較します。

目標アップロードの設定については、「[目標の広告ネットワークへのアップロードを有効にする](/help/search-social-commerce/goals/objectives/objective-upload-to-networks.md)」を参照してください。

>[!MORELIKETHIS]
>
>* [&#x200B; ポートフォリオについて](portfolio-about.md)
>* [&#x200B; ポートフォリオを作成](portfolio-create.md)
>* [&#x200B; ポートフォリオパフォーマンスのベースラインを設定](portfolio-establish-baseline.md)
>* [&#x200B; ポートフォリオの編集](portfolio-edit.md)
>* [&#x200B; ポートフォリオのステータスを変更](portfolio-change-status.md)
>* [&#x200B; ポートフォリオパフォーマンスの監視と管理](portfolio-monitor-manage-performance.md)
>* [&#x200B; ポートフォリオの自動入札サイクル &#x200B;](portfolio-automated-bid-cycles.md)
