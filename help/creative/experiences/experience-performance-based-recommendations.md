---
title: 標準的な広告のパフォーマンスベースのレコメンデーション
description: Adobe Advertising Creativeでパフォーマンスベースのレコメンデーションを確認、ダウンロードし、柔軟なHTML5広告バリエーションを生成したり、新しい広告をエクスペリエンスに割り当てたりできます。
feature: Creative Experiences
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d0d9f2ed-c163-44e1-97a1-4ace121416b8
    internal-label: Creative
subfeature_v2:
  - id: f1a0ef49-c5d6-4fdf-b0dc-ae6685afe30b
    internal-label: Creative experiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: f89723691b6140a47782006518a8d49f1598ca09
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 0%
---
# 標準的な広告のパフォーマンスベースのレコメンデーション

*Beta機能*

**[!UICONTROL Recommendations]**&#x200B;機能は、エクスペリエンスで使用される標準広告で、見出し、CTA、背景画像などの個々の広告要素を変更するための推奨事項を提供します。 推奨事項と、そのKPI （重要業績評価指標）に対する影響を確認し、[!UICONTROL Ad Variations Generator]を使用して、対象となる柔軟なHTML5 ディスプレイクリエイティブの新しいバリエーションを作成します。

レコメンデーションは、変更する広告コンテンツを決定するのに役立ちます。 既存の広告を自動的に変更したり、配信する広告を決定する[&#x200B; クリエイティブのローテーションと最適化の設定](experience-about.md#ad-serving-and-optimization)を置き換えたりすることはありません。

>[!NOTE]
>
>予測される影響は推定値であり、キャンペーンパフォーマンスの向上を保証するものではありません。

## 対象 {#availability}

アカウントで&#x200B;**[!UICONTROL Recommendations]**&#x200B;機能を有効にする必要があります。 **[!UICONTROL Recommendations]**&#x200B;列は、**[!UICONTROL Metrics]**&#x200B;が有効であるかどうかを問わず、この機能にアクセスできるユーザーに対して、**[!UICONTROL Experiences]**&#x200B;のカード ビューとテーブル ビューの両方で利用できます。

レコメンデーションベースの広告ジェネレーションは、柔軟性に優れたHTML 5のディスプレイクリエイターが利用できます。 決定木ターゲティングを使用するエクスペリエンスの場合、選択したバンドルには、少なくとも1つの柔軟なクリエイティブが含まれている必要があります。 決定木ターゲティングのないエクスペリエンスの場合、選択したクリエイティブは柔軟である必要があります。

レコメンデーションが利用可能な場合、他の標準クリエイティブのレコメンデーションを確認できますが、柔軟性のないクリエイティブを含む選択範囲のレコメンデーションベースのジェネレーターを開くことはできません。 動的広告レコメンデーションは現在サポートされていません。

## レコメンデーションを表示 {#view-recommendations}

1. メインメニューで、**[!UICONTROL Creative]** > **[!UICONTROL Experiences]**&#x200B;をクリックします。

1. エクスペリエンスの&#x200B;**[!UICONTROL Recommendations]**&#x200B;列で、情報アイコンをクリックします。

   概要には、レコメンデーションの合計数、**[!UICONTROL Addressed]**&#x200B;と&#x200B;**[!UICONTROL Open]**&#x200B;件、および最もオープンなレコメンデーションを含む最大3つのバンドルまたはクリエイティブが表示されます。

1. **[!UICONTROL View all recommendations]**&#x200B;をクリックします。

   レコメンデーションビューが開き、**[!UICONTROL Overall]** タブが選択されています。 概要数と予測されるKPIの影響を示し、その後、エクスペリエンス構造に従って整理されたレコメンデーションが表示されます。

   * **決定木のターゲティングを持つエクスペリエンス：**&#x200B;各&#x200B;**[!UICONTROL Target]** グループは、ターゲティングブランチを表し、そのクリエイティブバンドルの行を含みます。

   * **決定木ターゲティングのないエクスペリエンス：**&#x200B;各&#x200B;**[!UICONTROL Tag]** グループは、広告タグを表し、そのクリエイティブの行を含みます。

1. バンドルまたはクリエイティブ行を展開して、レコメンデーションをレビューします。

   各行には、インプレッション数、クリック数、CTR、クリックスルーおよびビュースルーコンバージョンなど、レコメンデーション数およびパフォーマンス指標が含まれます。 レコメンデーションには、変更の提案と上昇率の予測が含まれます。影響を受けるクリエイターの影響値が異なる場合は、範囲として表示される場合があります。

1. （オプション）切り捨てられた推奨事項の横にある&#x200B;**[!UICONTROL Show more]**&#x200B;をクリックして、全文を読みます。 **[!UICONTROL Show less]**&#x200B;をクリックして折りたたみます。

>[!NOTE]
>
>エクスペリエンスにオープンなレコメンデーションがない場合、**[!UICONTROL View all recommendations]**&#x200B;は無効になります。 概要には、レコメンデーションがまだ利用できないか、すべてのレコメンデーションが解決されているかが示されます。

## 推奨事項をダウンロード {#download-recommendations}

1. [&#x200B; レコメンデーションビューを開きます](#view-recommendations)。

1. 次のいずれかの操作を行います。

   * エクスペリエンス全体のレコメンデーションをダウンロードするには、ヘッダーの&#x200B;**[!UICONTROL Download]**&#x200B;をクリックします。

   * 1つのターゲティングブランチまたは広告タグのレコメンデーションをダウンロードするには、そのグループのダウンロードアイコンをクリックします。

   レコメンデーションはCSV ファイルとしてダウンロードされます。

## レコメンデーションから広告バリエーションを生成 {#generate-variations}

### ジェネレーターを開く {#open-generator}

1. [&#x200B; レコメンデーションビューを開きます](#view-recommendations)。

1. 該当するバンドルまたはクリエイティブの横にある「**[!UICONTROL Apply Recommendations]**」をクリックします。

   ソースのクリエイティブコンテキストで[!UICONTROL Ad Variations Generator]が開きます。 決定木ターゲティングを使用するエクスペリエンスの場合、セッションは選択したターゲティングブランチとバンドルにスコープされます。 決定木のターゲティングがないエクスペリエンスの場合は、選択した広告タグとクリエイティブが対象となります。

   >[!NOTE]
   >
   >**[!UICONTROL Apply Recommendations]**&#x200B;が無効になっている場合は、ボタンの上にカーソルを置いて理由を確認します。 選択範囲に柔軟なクリエイターが含まれていない可能性があります。また、ジェネレーターを開くために必要なターゲティングの詳細が利用できない可能性があります。 一時停止したバンドルだけでは、バリエーションを生成することはできません。

### Selectとレコメンデーションの適用 {#apply-recommendations}

1. **[!UICONTROL AI Assistant]** パネルで、**[!UICONTROL Show me all the recommendations]**&#x200B;をクリックするか、チャットフィールドにリクエストを入力します。

   **[!UICONTROL Show me recommendations for specific creative]**&#x200B;をクリックして、個々のクリエイティブのリクエストを開始することもできます。

1. レコメンデーションチェックリストを確認する。 それぞれのレコメンデーションには、広告要素、提案された変更、KPIの影響、影響を受けるサイズが表示されます。 英語以外のバリエーションには、言語が含まれます。

   **[!UICONTROL Out of scope]**&#x200B;のラベルが付いた推奨事項は表示されますが、選択できません。

1. 選択したチェックボックスを確認し、適用しない推奨事項の選択を解除します。 新しいチェックリスト内の範囲に関する推奨事項は、デフォルトで選択されています。

1. **[!UICONTROL Apply selected]**&#x200B;をクリックします。

   選択したレコメンデーションはAI アシスタントに送信され、広告のバリエーションが生成されます。 結果の概念とキャンバス上のバリエーションを確認します。

1. （オプション）チャットでフォローアップリクエストを送信して、結果を絞り込みます。 特定の概念またはバリエーションを参照するには、その&#x200B;**[!UICONTROL Add to chat]** アクションを使用します。

   一般的なキャンバスと編集コントロールについては、[Creative Studioでの標準広告の管理](/help/creative/creative-studio/creative-studio-manage-standard-ads.md#generate-standard-ads)を参照してください。 レコメンデーションベースのセッションでは、コンセプトを削除できますが、**[!UICONTROL Delete]** アクションは個々のバリエーションには使用できません。 以下に示すように、保存も異なります。

### フィードバックを提供する/推奨事項を復元する {#recommendation-feedback}

* レコメンデーションを役に立つものとしてマークするには、レコメンデーションの上にカーソルを置いて、「サムズアップ」ボタンをクリックします。 これにより、フィードバックが記録されます。広告の生成やアクティベートは行われません。

* レコメンデーションを非表示にするには、レコメンデーションの上にカーソルを置き、サムズダウンボタンをクリックします。 リクエストはAI アシスタントに送信されます。

* チェックリストに&#x200B;**[!UICONTROL Restore selected]**&#x200B;個のアクションを含む非表示のレコメンデーションが表示されている場合は、オプションで復元するレコメンデーションを選択し、**[!UICONTROL Restore selected]**&#x200B;をクリックします。

レコメンデーションを適用したり、別のチャットメッセージを送信したりすると、以前のチェックリストは読み取り専用になります。 現在のチェックリストを使用して、推奨事項を選択します。

## 生成された広告を保存して割り当てます {#save-and-assign}

>[!IMPORTANT]
>
>生成された広告を保存すると、クリエイティブライブラリに新しいクリエイティブが作成されます。 新しいクリエイティブやバンドルがエクスペリエンスに自動的に割り当てられるわけではありません。 エクスペリエンスで新しい広告を使用する前に、以下の該当する割り当ておよび最適化の手順を完了してください。

### 決定木ターゲティングでのエクスペリエンス {#save-targeted}

1. 生成された概念に問題がなければ、ヘッダーの「**[!UICONTROL Save Standard Ads]**」をクリックします。

1. **[!UICONTROL Save Standard Ads]** ダイアログで、次の操作を行います。

   * **[!UICONTROL Advertiser]**&#x200B;と&#x200B;**[!UICONTROL Creative Library]**&#x200B;を確認してください。 ソースコンテキストから事前入力され、編集することはできません。

   * 保存するコンセプトをSelectし、保存しないコンセプトの選択を解除します。

   * 選択した各コンセプトについて、新しいクリエイティブが添付されている&#x200B;**[!UICONTROL Bundle name]**&#x200B;を確認または変更します。 名前は、ソースバンドル名の後に`-recommendations-`とカウンターを使用して事前入力されます。 選択した各コンセプトは、名前付きバンドルに保存されます。

   * 各バリエーションの&#x200B;**[!UICONTROL Name]**、**[!UICONTROL Language]**、クリックスルーURLを確認または変更します。

1. **[!UICONTROL Save Standard Ads]**&#x200B;をクリックします。

   クリエイティブとバンドルはソースクリエイティブライブラリに保存され、元のエクスペリエンスに戻ります。 公開されたライブ決定ツリーの場合、ブランチのバンドル割り当てと最適化ダイアログが開きます。

1. ブランチのバンドル割り当てと最適化ダイアログが開いた場合：

   1. 「**[!UICONTROL Assign Bundles]**」タブで、割り当てる新しいバンドルの横にあるチェックボックスをオンにします。

   1. （オプション）「**[!UICONTROL Creative optimisation]**」タブで、[回転とスケジュール設定](experience-optimization-scheduling-targeting.md#rotation-settings)を確認または変更します。

   1. **[!UICONTROL Save]**&#x200B;をクリックして、ブランチの変更を保存します。

   ダイアログが開かない場合は、[&#x200B; エクスペリエンスを編集](experience-edit-targeting.md)～[&#x200B; バンドルを割り当て](experience-assign-creative-bundles.md)および[最適化とスケジュール設定](experience-optimization-scheduling-targeting.md)します。 使用しているエディターに適用される保存と公開の手順に従います。

### 決定木ターゲティングのないエクスペリエンス {#save-nontargeted}

1. 生成された概念に問題がなければ、ヘッダーの「**[!UICONTROL Save Standard Ads]**」をクリックします。

1. **[!UICONTROL Save Standard Ads]** ダイアログで、次の操作を行います。

   * **[!UICONTROL Advertiser]**&#x200B;と&#x200B;**[!UICONTROL Creative Library]**&#x200B;を確認してください。 ソースコンテキストから事前入力され、編集することはできません。

   * 保存するコンセプトをSelectし、保存しないコンセプトの選択を解除します。

   * 各バリエーションの&#x200B;**[!UICONTROL Name]**、**[!UICONTROL Language]**、クリックスルーURLを確認または変更します。

1. **[!UICONTROL Save Standard Ads]**&#x200B;をクリックします。

   新しいクリエイティブは、ソースクリエイティブライブラリへのバンドル添付ファイルなしで保存され、元の広告タグに戻ります。

1. [新しいクリエイターを広告タグ &#x200B;](experience-tag-assign-creatives.md)に割り当ててから、[&#x200B; クリエイティブの最適化とスケジュール設定](experience-optimization-scheduling-no-targeting.md)を確認してください。

>[!MORELIKETHIS]
>
>* [Advertising Creativeでの体験について](experience-about.md)
>* [Creative Studioで標準広告を管理](/help/creative/creative-studio/creative-studio-manage-standard-ads.md)
>* [柔軟性に優れたHTML 5 クリエイティブのバリエーションを生成](/help/creative/creative-libraries/creative-generate-variations.md)
>* [&#x200B; クリエイティブバンドルの最終ノードへの割り当てと割り当て解除](experience-assign-creative-bundles.md)
>* [&#x200B; ターゲティングせずにエクスペリエンス用の広告タグにクリエイターを割り当てる](experience-tag-assign-creatives.md)
