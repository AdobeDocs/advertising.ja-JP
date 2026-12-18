---
title: （新しいUI）カスタムアラートの管理
description: カスタムアラートとアラートテンプレートを作成、設定、一時停止、アクティベート、削除、表示、エクスポートする方法について説明します。
feature: Search Alerts
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d26a7c77-52b3-5c68-80ee-315aaaaee689
    internal-label: Search Alerts
source-git-commit: 6254e9c53aecc39b28ce288927d3647655f84f1a
workflow-type: tm+mt
source-wordcount: '1867'
ht-degree: 0%
---
# （新しいUI）カスタムアラートの管理

ポートフォリオ、アカウント、キャンペーン、広告グループ、広告、キーワード、製品グループが、指定された期間内にパフォーマンス指標などの特定の条件を満たしたかどうかを特定するためのアラートテンプレートを作成し、アラートを生成します。 アラートは、1人の広告主に対して使用できます。 アラートには、関連するデフォルトビューのすべての列が含まれます。 例えば、キャンペーンレベルのアラートでは、デフォルトの[!UICONTROL Campaigns] ビューにすべての列が含まれます。

アラートテンプレートは、[!UICONTROL Custom Alerts] パネルの[!UICONTROL Alert Templates] タブまたは任意のページの上部から作成できます。

アラートテンプレートに対してアラートインスタンスがトリガーされる場合：

* 指定した受信者にメール通知が送信されます。 アラートに最大1000件のレコードが含まれる場合、メール通知には、アラートをトリガーしたすべてのエンティティのデータを含む、アラートデータを含む[CSV](/help/search-social-commerce/glossary.md#c-d) ファイルが含まれます。

* アラートは、[!UICONTROL Custom Alert Templates] パネルの[!UICONTROL Triggered Alerts] タブに表示されます。<!-- Not available as of 5/22 for alerts triggered the day before:  A downloadable report is available for ten days after the alert is triggered. -->

<!-- This doesn't seem to be true as of 5/22 -- check on this behavior:    * The alert is listed in the [!UICONTROL Notifications] center in the applicable entity view, which is available from the right toolbar. Notifications remain in the [!UICONTROL Notifications] center unless you delete them or mark them as read. -->

## 使用例

パフォーマンスの問題とアカウント設定のギャップを特定するには、次の例を使用します。 サンプルのしきい値をビジネスに適した値に置き換え、目標を表すコンバージョン指標を選択します。

[!UICONTROL Alert me when]で使用可能な列は、広告主と[!UICONTROL What entity to monitor?]で選択されたエンティティによって異なります。 そのエンティティで使用可能な列と演算子のみを使用します。 CPA、ROI、トラッキング比率などの計算された指標の場合は、既存の指標を選択するか、最初に[&#x200B; カスタム指標を作成し](/help/search-social-commerce/common-tasks/custom-metrics/custom-metric-create.md)条件リストに表示されることを確認します。 アラート条件に数式を直接入力することはできません。

アラート内のすべての条件は、ANDを使用して結合されます。 複数の条件のいずれかが満たされたときにアラートをトリガーするには、各条件に対して個別のアラートテンプレートを作成します。

以下の式では、*X*&#x200B;が閾値を表し、*コンバージョン*&#x200B;が選択したコンバージョン指標を表します。 エクスプレッションは、UIで選択する条件を要約します。これらは入力する式ではありません。

| ユースケース | 監視するエンティティ | 条件とデータウィンドウの例 | 目的 |
|---|---|---|---|
| 高CPAまたは低ROI | [!UICONTROL Campaign]または[!UICONTROL Ad Group] | CPA `>` *X*<br>&#x200B;個別アラート：ROI `<` *X*<br> ウィンドウ：[!UICONTROL Last 7 Days]、またはコンバージョン数が十分な別の範囲。 選択した指標の定義と単位に各閾値を一致させます。 | 効率性の目標を達成していないキャンペーンや広告グループを特定。 コンバージョンなしの支出については、ゼロの分母を持つCPA比ではなく、「コンバージョンなしの高コスト」の例を使用してください。 |
| コンバージョンなしの高コスト | [!UICONTROL Campaign]または[!UICONTROL Ad Group] | [!UICONTROL Cost] `>` *X*&#x200B;および&#x200B;*コンバージョン* `= 0`<br> ウィンドウ：[!UICONTROL Last 7 Days]。 | 望ましいコンバージョンに至らない支出を特定。 |
| ブランドトラフィックに対するCPCの向上 | [!UICONTROL Campaign]、[!UICONTROL Ad Group]または[!UICONTROL Keyword] | [!UICONTROL CPC] `>` *X*&#x200B;と名前`contains "brand"`<br> ウィンドウ：[!UICONTROL Last 7 Days]。 名前条件を、ブランドの命名規則または使用可能なラベル分類条件に置き換えます。 | ブランドトラフィックのクリックコストの上昇を特定する。 ブランドトラフィックを確実に区別する命名規則またはラベルを使用します。 |
| コンバージョンなしのキーワードクリック数 | [!UICONTROL Keyword] | [!UICONTROL Clicks] `>` *X*&#x200B;および&#x200B;*コンバージョン* `= 0`<br> ウィンドウ：[!UICONTROL Last 7 Days]。 | 望ましいコンバージョンを生み出さずに、クリックを惹きつけるキーワードを特定します。 |
| クリックのないキーワードインプレッション数 | [!UICONTROL Keyword] | [!UICONTROL Impressions] `>` *X*&#x200B;および[!UICONTROL Clicks] `= 0`<br> ウィンドウ：[!UICONTROL Last 7 Days]。 | クリックスルーは発生していないが、露出があるキーワードを特定する。 |
| コストをかけずに広告インプレッションを表示 | [!UICONTROL Ad] | [!UICONTROL Impressions] `>` *X*&#x200B;および[!UICONTROL Cost] `= 0`<br> ウィンドウ：[!UICONTROL Last 7 Days]。 | インプレッションはあるが、コストの記録がない広告を特定。 クリック数とクリックスルー率を確認して、エンゲージメントを評価します。 |
| 費用をかけないアクティブなキャンペーン | [!UICONTROL Campaign] | [!UICONTROL Status] `= active`および[!UICONTROL Cost] `= 0`<br> ウィンドウ：[!UICONTROL Yesterday]。 | 予期しない非アクティビティの特定： 必要に応じて、配信、承認、予算、請求、データの同期を調査します。 |
| コンバージョンのないアクティブなキャンペーン | [!UICONTROL Campaign] | コンバージョン数が少ないキャンペーンの場合、[!UICONTROL Status] `= active`および&#x200B;*コンバージョン* `= 0`<br> ウィンドウ：[!UICONTROL Yesterday]または[!UICONTROL Last 7 Days]。 | 配信、サイト、トラッキングの問題として考えられるものを特定する。 結論を出す前に、トラフィックと通常のコンバージョン数を確認します。 |
| Adobe Analyticsのインスタンスとクリックの比率が低い | [!UICONTROL Campaign] | クリックに対するインスタンスの比率`< 0.5`および[!UICONTROL Clicks] `> 0`<br> ウィンドウ：[!UICONTROL Yesterday]。 最初に、使用可能な[!DNL Analytics] インスタンス指標を使用して、`instances / clicks`のカスタム数値指標を作成します。 | 調査のために50%未満の割合をフラグ付けします。 実際に読み込まれた指標名を使用し、カスタム指標がアラート条件として使用可能であることを確認します。 |
| Adobe Analytics ページビューがありません | [!UICONTROL Campaign] | ページビュー`= 0`<br> ウィンドウ：[!UICONTROL Yesterday]。 読み込まれた[!DNL Analytics]個のページビュー指標がアラート条件として使用可能である必要があります。 | 記録されたページビューがないキャンペーンを特定。 トラフィックとデータの可用性を確認し、非アクティブなサイトやトラッキングの問題を区別します。 |
| ポートフォリオのないアクティブなキャンペーン | [!UICONTROL Campaign] | [!UICONTROL Status] `= active`および[!UICONTROL Portfolio] `=` [!UICONTROL unassigned]。 | ポートフォリオに割り当てる必要がある施策を特定。 割り当てがないことが意図的かどうかを確認します。 |
| ラベルのないアクティブなキャンペーン | [!UICONTROL Campaign] | [!UICONTROL Status] `= active`とラベル分類`=` [!UICONTROL unassigned]。 分類列と演算子を使用できる必要があります。 | レポートの不完全なセグメンテーションの原因となるラベルが見つからない場合を特定します。 独立して確認する必要がある分類ごとに個別のテンプレートを作成します。 |

コンバージョンまたは[!DNL Analytics]指標を使用する例では、データウィンドウと通知時間を選択する際に、通常のレポートとアトリビューションの遅延を許可します。 アラートは、一致する条件を特定します。問題の原因は特定されません。

## [!UICONTROL Custom Alerts] ビュー

[!UICONTROL Custom Alerts] パネルを開くには、右上の![&#x200B; カスタムアラート &#x200B;](/help/search-social-commerce/assets/custom-alert.png " カスタムアラート ")をクリックします。

[!UICONTROL Custom Alerts] パネルには、[!UICONTROL Alert Templates] ビューが含まれています。このビューには、アカウント用に作成されたすべてのアラートテンプレートが一覧表示され、そこからアラートテンプレートを作成、編集、一時停止、再アクティブ化および削除できます。 [!UICONTROL Triggered Alerts] ビューには、生成されたアラート インスタンスが一覧表示されます。

## 使用可能なアクション

* [トリガーされたアラートの表示](#alert-view)

* [カスタムアラートテンプレートの表示](#alert-template-view)

* [カスタムアラートテンプレートの作成](#alert-template-create)

* [カスタムアラートテンプレートの編集](#alert-template-edit)

* [カスタムアラートテンプレートの一時停止](#alert-template-pause)

* [カスタムアラートテンプレートのアクティベーション](#alert-template-activate)

* [カスタムアラートテンプレートの削除](#alert-template-delete)

<!-- Not available as of 5/22:  * [Export data for triggered alerts](#alert-export-data) -->

## トリガーされたアラートの表示 {#alert-view}

1. 任意のページの右上にある「![&#x200B; カスタムアラート &#x200B;](/help/search-social-commerce/assets/custom-alert.png " カスタムアラート ")」をクリックします。

1. 「**[!UICONTROL Triggered Alerts]**」タブをクリックします。

1. （オプション）リストをフィルタリングして、特定のエンティティタイプのアラートを含めるか、テンプレート名内のテキスト文字列を検索します。 検索クエリでは、大文字と小文字は区別されません。

## カスタムアラートテンプレートの表示 {#alert-template-view}

1. 任意のページの右上にある「![&#x200B; カスタムアラート &#x200B;](/help/search-social-commerce/assets/custom-alert.png " カスタムアラート ")」をクリックすると、[!UICONTROL Alert Templates] タブが開きます。

1. （オプション）リストをフィルタリングして、特定のエンティティタイプのアラートを含めるか、テンプレート名内のテキスト文字列を検索します。 検索クエリでは、大文字と小文字は区別されません。

1. （オプション）アラートテンプレートのすべての条件を表示するには、条件の数をクリックします（![&#x200B; カスタムアラート条件の例ボタン &#x200B;](/help/search-social-commerce/assets/custom-alert-criteria.png " カスタムアラート条件の例ボタン ")など）。

## カスタムアラートテンプレートの作成 {#alert-template-create}

新しいアラートテンプレートのステータスは「[!UICONTROL Active]」です。

1. 次のいずれかの操作を行います。

   * 任意のページの右上で、![&#x200B; カスタムアラート &#x200B;](/help/search-social-commerce/assets/custom-alert.png " カスタムアラート ") > **[!UICONTROL Create Custom Alert]**&#x200B;をクリックします。

   * 任意のページの右上にある「![&#x200B; カスタムアラート &#x200B;](/help/search-social-commerce/assets/custom-alert.png " カスタムアラート ") > **[!UICONTROL View Custom Alerts]**」をクリックすると、「[!UICONTROL Alert Templates]」タブが開きます。 **[!UICONTROL Create Alert]**&#x200B;をクリックします。

1. [!UICONTROL Create Custom Alert] フォームで、[&#x200B; アラート設定](#alert-template-settings)を指定します：**[!UICONTROL Alert name]**、**[!UICONTROL What entity to monitor?]**、**[!UICONTROL Alert me when]**、**[!UICONTROL Data Window]**、および&#x200B;**[!UICONTROL Notify me]**。

1. **[!UICONTROL Create Alert]**&#x200B;をクリックします。

## カスタムアラートテンプレートの編集 {#alert-template-edit}

1. 右上の「![&#x200B; カスタムアラート &#x200B;](/help/search-social-commerce/assets/custom-alert.png " カスタムアラート ") > **[!UICONTROL View Custom Alerts]**」をクリックすると、「[!UICONTROL Alert Templates]」タブが開きます。

1. （オプション）リストをフィルタリングして、特定のエンティティタイプのアラートを含めるか、テンプレート名内のテキスト文字列を検索します。 検索クエリでは、大文字と小文字は区別されません。

1. テンプレート名の横にある「![編集](/help/search-social-commerce/assets/edit-new.png "編集")」をクリックします。

1. [!UICONTROL Edit Custom Alert] フォームで、**[!UICONTROL Alert name]**&#x200B;と&#x200B;**[!UICONTROL Alert me when]**、**[!UICONTROL Data Window]**、**[!UICONTROL Notify me]**&#x200B;の設定を含む[&#x200B; アラート設定](#alert-template-settings)を編集します。

   アラートテンプレートの編集時に、監視対象エンティティのタイプを変更することはできません。

1. **[!UICONTROL Update Alert]**&#x200B;をクリックします。

## カスタムアラートテンプレートの一時停止 {#alert-template-pause}

1. 右上の「![&#x200B; カスタムアラート &#x200B;](/help/search-social-commerce/assets/custom-alert.png " カスタムアラート ") > **[!UICONTROL View Custom Alerts]**」をクリックすると、「[!UICONTROL Alert Templates]」タブが開きます。

1. （オプション）リストをフィルタリングして、特定のエンティティタイプのアラートを含めるか、テンプレート名内のテキスト文字列を検索します。 検索クエリでは、大文字と小文字は区別されません。

1. テンプレート行で、*[!UICONTROL Paused]*&#x200B;を選択します。

## カスタムアラートテンプレートのアクティベーション {#alert-template-activate}

1. 右上の「![&#x200B; カスタムアラート &#x200B;](/help/search-social-commerce/assets/custom-alert.png " カスタムアラート ") > **[!UICONTROL View Custom Alerts]**」をクリックすると、「[!UICONTROL Alert Templates]」タブが開きます。

1. （オプション）リストをフィルタリングして、特定のエンティティタイプのアラートを含めるか、テンプレート名内のテキスト文字列を検索します。 検索クエリでは、大文字と小文字は区別されません。

1. テンプレート行で、*[!UICONTROL Active]*&#x200B;を選択します。

## カスタムアラートテンプレートの削除 {#alert-template-delete}

削除できるのは、作成したアラートテンプレートのみです。

1. 右上の「![&#x200B; カスタムアラート &#x200B;](/help/search-social-commerce/assets/custom-alert.png " カスタムアラート ") > **[!UICONTROL View Custom Alerts]**」をクリックすると、「[!UICONTROL Alert Templates]」タブが開きます。

1. （オプション）リストをフィルタリングして、特定のエンティティタイプのアラートを含めるか、テンプレート名内のテキスト文字列を検索します。 検索クエリでは、大文字と小文字は区別されません。

1. テンプレート行で、![削除](/help/search-social-commerce/assets/delete-new.png "削除")をクリックします。

1. 確認メッセージ ボックスで、**[!UICONTROL Delete]**&#x200B;をクリックします。

## カスタムアラートテンプレート設定 {#alert-template-settings}

| セクション | パラメーター | 説明 |
|--- |--- |--- |
| | [!UICONTROL Alert name] | アラートの一意の名前。 5文字以上を含める必要があります。 |
| | [!UICONTROL What entity to monitor?] | （新しいアラートテンプレートのみ）評価するエンティティタイプ : <i>[!UICONTROL Portfolio]</i>、<i>[!UICONTROL Campaign]</i>、<i>[!UICONTROL Ad Group]</i>、<i>[!UICONTROL Keyword]</i>、<i>[!UICONTROL Ad]</i>、<i>[!UICONTROL Account]</i>、または<i>[!UICONTROL Product Group]</i>。 |
| [!UICONTROL Alert me when] | \[定義された条件\] | [!UICONTROL Notify me]で指定された時刻にアラートをトリガーするための条件。 使用可能な列は、エンティティタイプによって異なります。 すべての条件はブール関数ANDを使用して結合されます。つまり、指定したすべての条件を満たす必要があります。<ul><li><p>条件を定義するには、次の操作を行います。</p><ol><li><p>[!UICONTROL Select Condition] メニューで、列名を選択します。 オプションで、列名をフィルタリングするテキスト文字列を入力します。</p></li><li><p>列の条件を定義します。</p><ul><li><p>（入力フィールドのない条件） 2番目のメニューの横にある![下向き矢印](/help/search-social-commerce/assets/arrow-down-expand.png "下向き矢印")をクリックし、含める各値の横にあるチェックボックスを選択します。</p></li><li><p>（入力フィールドを持つその他のすべての条件） 2番目のメニューから演算子をSelectしてから、該当する値を入力します。</p><p>例えば、[!UICONTROL Clicks]列を選択し、100 クリックを超える行のみを返す場合は、[!UICONTROL greater than]を選択して、入力フィールドに100と入力します。</p><p>データ型に応じて、使用可能な演算子には<i>[!UICONTROL greater than]</i>、<i>[!UICONTROL less than]</i>、<i>[!UICONTROL equals]</i>、<i>[!UICONTROL contains]</i>、<i>[!UICONTROL doesn't contain]</i>、<i>[!UICONTROL starts with]</i>、<i>[!UICONTROL ends with]</i>、<i>[!UICONTROL no value]</i>、<i>[!UICONTROL has value]</i>、<i>[!UICONTROL before]</i>、<i>[!UICONTROL after]</i>または<i>[!UICONTROL no date]</i>が含まれる場合があります。</p><p>サポートされている数値指標の場合は、[!UICONTROL increases by]または[!UICONTROL decreases by]を選択して、日付範囲をまたいでパフォーマンスを比較することもできます。 これらの演算子は、[!UICONTROL Budget]などのプロパティでは使用できません。 少なくともその金額の増減を識別するには、正の金額を入力し、以下に示す[!UICONTROL Date comparison format]を選択します。</p><p>**注意：** テキスト値では、大文字と小文字は区別されません。 例えば、名前に「ローン」が付いたキャンペーンで絞り込むと、「消費者ローン」や「ローン申し込み」などの結果が得られます。</p></li></ul></li></ol></li><li><p>別の条件を追加するには、[!UICONTROL Add Condition]をクリックし、新しい行で条件を定義します。</p></li><li><p>条件を削除するには、条件の横にある![削除](/help/search-social-commerce/assets/delete.png "削除")をクリックします。</p></li></ul> |
| [!UICONTROL Alert me when] | [!UICONTROL Date comparison format] | （少なくとも1つの条件で[!UICONTROL increases by]または[!UICONTROL decreases by]が使用されている場合）選択した期間と比較期間の間の変化を表現する方法：<ul><li><i>[!UICONTROL Variance(#)]</i> （既定値）：変更を数値として表現します。 比較条件の値には、#接尾辞が表示されます。</li><li><i>[!UICONTROL Percentage(%)]</i>：変更をパーセントで表現します。 比較条件の値には、%接尾辞が表示されます。</li></ul>選択した形式は、アラートで日付比較を使用するすべての指標に適用されます。 他の条件には影響しません。 形式を変更しても、入力した値は変換されません。必要に応じて比較条件値を確認して調整してください。 |
| [!UICONTROL Data Window] | [!UICONTROL Select date range] | アラートの条件を評価するローリング日付範囲。 指標は、日付範囲をまたいで集計して評価されます。 *[!UICONTROL Yesterday]*&#x200B;から&#x200B;*[!UICONTROL Last 180 Days]*&#x200B;までのプリセットをSelectするか、*[!UICONTROL Custom]*&#x200B;を選択して[!UICONTROL Window length]と[!UICONTROL Starting from]のオフセットを指定します。 カスタムウィンドウは、固定のカレンダー日付ではなく相対的な間隔で表示され、アラートの実行に合わせて先に進みます。<br><br>[!UICONTROL increases by]または[!UICONTROL decreases by]を使用する条件の場合、Search, Social, &amp; Commerceは、同じ長さの直前の比較期間を自動的に選択します。 例えば、[!UICONTROL Last 7 Days]と[!UICONTROL Previous 7 Days]を比較します。 カスタムウィンドウの7日間は、そのウィンドウの直前の7日間と比較されます。 |
| [!UICONTROL Data Window] | [!UICONTROL Window length] | （[!UICONTROL Custom]が選択されている場合）移動間隔の日数。 少なくとも1の整数を入力してください。 初期値は7日間です。 |
| [!UICONTROL Data Window] | [!UICONTROL Starting from] | （[!UICONTROL Custom]が選択されている場合）移動間隔の位置を決めるために使用されるオフセット（日数）。 少なくとも1の整数を入力してください。 初期値は1日です。 カスタムウィンドウのフィールドの下に表示される計算間隔を確認します。 保存した値は、アラートテンプレートの編集時に復元されます。 |
| [!UICONTROL Notify me] | [!UICONTROL Trigger frequency] | アラートが指定された条件をチェックする頻度と、すべての条件が満たされると、メール通知を送信する頻度。 Select [!UICONTROL Daily]、[!UICONTROL Weekly]または[!UICONTROL Every month]を選択し、該当する日時を選択します。 **注：**&#x200B;この値は、評価期間には影響しません。 |
| [!UICONTROL Notify me] | [!UICONTROL Email Recipients] | （アラートテンプレートの作成者のみが編集できます。他のユーザーは読み取り専用）登録済み検索、ソーシャル、およびCommerce ユーザーがアラートがトリガーされたときに通知を送信する。 デフォルトでは、ユーザーアカウントの名前が選択されています。 オプションで、広告主のデータへのアクセス権を持つユーザーを追加または削除します。<br><br> アラートに最大1000件のレコードが含まれる場合、アラートのCSV バージョンがメールメッセージに添付されます。 |

<!-- Confirm the intended Starting from offset before adding a dated example. The current UI derives the window start by adding Window length and Starting from, rather than treating Starting from as the window's ending date. -->

<!--

Not available as of 5/22:

## Export data for triggered alerts {#alert-export-data}

You can export data for a triggered alert or data for the most recently triggered alert for an alert template as a [!DNL Microsoft Excel] workbook ([XLS](/help/search-social-commerce/glossary.md#w-x) file), a tab-separated values ([TSV](/help/search-social-commerce/glossary.md#s-t)) file, or a comma-separated values ([CSV](/help/search-social-commerce/glossary.md#c-d)) file. Downloadable reports are available for ten days after the alert is triggered and are then automatically deleted.

1. Do either of the following:

   * (To export data for the most recently triggered alert for an alert template) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert") > **[!UICONTROL View Custom Alerts]**, which opens to the [!UICONTROL Alert Templates] tab.

   * (To export data for a specific triggered alert) In the upper right, click ![Custom Alert](/help/search-social-commerce/assets/custom-alert.png "Custom Alert"). Click **[!UICONTROL Triggered Alerts]**.

1. In the [!UICONTROL Export] column next to the template or report name, click the name of a format, and then open or save the file according to your browser's normal procedure:

   * **[!UICONTROL XLS]:** For an [!DNL Excel] workbook with a single worksheet (XLS). The report includes one worksheet, labeled at the top with the parameters, with one row for each included component when data for the component is available. Rows with no data are omitted. Basic reports include a total for each numeric column.

   * **[!UICONTROL TSV]:** For a TSV file. The report includes the parameters and one row for each included component.

   * **[!UICONTROL CSV]:** For a CSV file. The report includes the parameters and one row for each included component.

-->
