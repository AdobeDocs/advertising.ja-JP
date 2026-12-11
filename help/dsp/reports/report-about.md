---
title: カスタムレポートについて
description: カスタムレポートを手動で作成する方法と、事前設定済みのレポートテンプレートを使用する方法について説明します。
feature: DSP Custom Reports
exl-id: 321062f3-754b-4379-9587-003862c4221b
TQID: 'https://experienceleague.adobe.com/s4EiBrtWrkDbweibjuPa7KAv4s8pMtbLYEG-CEeXBdY'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
  - id: a8f4be51-fec2-5e52-b41e-a611c28e444c
    internal-label: DSP Custom Reports
subfeature_v2:
  - id: cc3b7f3c-58f0-4ba4-b808-391002930fd4
    internal-label: Custom reports
  - id: d9510790-d834-436d-8423-8d69cd50464a
    internal-label: Ads
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 8731ed75ef127c285618a232d247df931d0b7bcf
workflow-type: tm+mt
source-wordcount: '1760'
ht-degree: 0%
---
# カスタムレポートについて

カスタムレポートを使用すると、キャンペーンディメンション（広告主、プレースメント、サイト、地域など）と最も重要な指標を使用してレポートデータをカスタマイズできます。 次のいずれかを実行できます。

* キャンペーンパフォーマンスレポートを詳細に設定できます。

* 事前設定済みのレポートテンプレートから選択し、オプションでさらにカスタマイズできます。

レポートを1回作成するか、指定したタイムゾーンの03:00に、指定した条件（15日ごと、毎月1日など）に日次、週次、または月次でスケジュールできます。 レポートを生成したら、[!UICONTROL Reports] > [!UICONTROL Custom Reports]から、または次のタイプのリンクされた[&#x200B; レポート宛先](/help/dsp/reports/report-destinations/report-destination-about.md)からレポートをダウンロードできます。

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* FTP SSL <!-- (in beta) -->
* [!DNL Google Sheets]
* SFTP

>[!NOTE]
>
>関連するキャンペーン管理ビュー[&#128279;](/help/dsp/campaign-management/reports/campaign-reports-about.md)内で、キャンペーン（キャンペーン、パッケージ、プレースメント、または広告）のあらゆるレベルのオンデマンドデータを表示することもできます。

## 使用可能なレポートタイプ

* **[!UICONTROL Custom]:**&#x200B;このレポートは、ほとんどのディメンションと指標を使用して独自のカスタムレポートを作成するために使用できる、空白のテンプレートです。 [!UICONTROL Conversion]、[!UICONTROL Device]、[!UICONTROL Geo]および[!UICONTROL Site]のレポートは、それぞれのユースケース用に事前に選択された列とディメンションを含むこのテンプレートのバリエーションです。

* 事前設定済みのレポートテンプレート

  * **[!UICONTROL All-in Cost]**: （Advertising CreativeとAdvertising DSPの両方を使用している広告主のみ）このレポートを使用して、Adobe Creativeの広告配信に対するAdvertising DSPの支出の貢献度を確認します。 クリエイティブ、属性、ターゲットなどのデータを、キャンペーン、パッケージ、プレースメント、広告の各レベルで表示できます。

  * **[!UICONTROL Billing]:**&#x200B;このレポートを使用して、メディア請求の支出指標などの主要な請求指標をキャンペーン別に把握します。 日付および含まれる各パッケージ、パッケージのフライト、プレースメント、セグメント、フィード、デバイスの属性ごとに詳細を表示できます。 ユニバーサル IDをターゲットとするプレースメントでは、データは使用できません。

    >[!NOTE]
    >
    >このレポートは、インプレッションの原因となるセグメントにもとづいています。 複数のセグメントに属するインプレッションがユーザーまたはデバイスに配信された場合、そのインプレッションは1つのセグメントにのみクレジットされ、支出は実際の（請求済み）合計に加算されます。

  * **[!UICONTROL Content]:**&#x200B;このレポートを使用して、指定されたコンテンツ ディメンション（ジャンル、制作品質、コンテンツ評価など）によるインプレッション配信やその他の指標を把握し、ターゲティングを最適化してブランドの安全性を確保できます。 コンテンツディメンションに加えて、ほとんどの標準ディメンション、指標、フィルターがレポートに含まれます。 コンテンツ ディメンション別のデータは、[!DNL FreeWheel]、[!DNL Index]、[!DNL Magnite]、[!DNL Microsoft]、[!DNL Nexxen]、[!DNL Pubmatic]、[!DNL Sharethrough]、および[!DNL Triplelift]で利用できます。 パブリッシャーは、入札ストリームの間、可用性に応じてコンテンツシグナルを渡します。

  * **[!UICONTROL Conversion]:**&#x200B;このレポートを使用して、Adobe Advertising コンバージョン トラッキングを使用して取得したコンバージョン指標に基づいて、キャンペーンのパフォーマンスを把握します。 本レポートには、マルチタッチアトリビューションが含まれます。

  * **[!UICONTROL Custom Creative]:** （Advertising Creativeを使用している広告主のみ）このレポートを使用して、Advertising Creative広告エクスペリエンス全体のパフォーマンスを監視します。

  * **[!UICONTROL Device]:**&#x200B;この事前入力されたテンプレートを使用して、デバイス関連のディメンション別の主要指標を表示します。

  * **[!UICONTROL DSP Self-Attributed Conversions]:**&#x200B;このレポートを使用して、Advertising DSPがコンバージョンに貢献したことを確認します。これには、DSPが役割を果たしたが、後のタッチ（Adobe Advertising検索クリックなど）が他のレポートでラストクリッククレジットを受け取ったカスタマージャーニーが含まれます。 詳しくは、「[&#x200B; カスタムレポートに関するFAQ](/help/dsp/reports/faq-reports.md)」を参照してください。

    **重要：**&#x200B;このレポートは、Adobe Analytics レポートの既存のアトリビューション手法またはアトリビューションを変更するものではありません。 DSP独自のコンバージョン貢献度ビューを補完的に提供します。

  * **[!UICONTROL Frequency (by Impression)]:**&#x200B;このレポートを使用して、ユニーク視聴者に表示されるインプレッションの分布を把握します（例えば、1つのインプレッション、2つのインプレッション、3つのインプレッションなどを見たユニーク視聴者の数）。 データは、プレースメントまたはキャンペーンで利用できます。

    >[!NOTE]
    >
    >* データは2019年3月1日以降に公開されます。
    >* 周波数は、データのサンプリングに基づいて推定される。
    >* 在庫によっては、メディアがデバイス IDを通過しないため、頻度の追跡が妨げられることもあります。 このレポートには、デバイス識別子が使用可能だったインプレッションのみが含まれます。

  * **[!UICONTROL Frequency (by App/Site)]:**&#x200B;このレポートを使用して、アプリまたはサイトごとの広告のリーチを把握します。 また、広告が特定のアプリまたはサイトのみを介してリーチしたユニークユーザー数（「個別のユニークユーザー」）を確認することもできます。

    >[!NOTE]
    >
    >* データは2018年11月15日以降に公開されます。
    >* プライベート在庫の中には、メディアがデバイス IDを渡さないものもあり、これが頻度トラッキングの妨げになっています。

  * **[!UICONTROL Geo]**：この事前入力テンプレートを使用して、地理的ディメンション別の主要指標を確認します。

  * **[!UICONTROL Household Conversions]:**&#x200B;このレポートを使用して、デバイス/cookie レベルではなく、IP アドレスに基づく世帯レベルでのビュースルーコンバージョンを確認します。 インサイトを活用して、キャンペーンのパフォーマンスを測定および最適化できます。 詳しくは、「[&#x200B; カスタムレポートに関するFAQ](/help/dsp/reports/faq-reports.md)」を参照してください。 ユニバーサル IDをターゲットとするプレースメントでは、データは使用できません。 このレポートタイプでは、[!DNL Google Sheets]の宛先はサポートされていません。

  * **[!UICONTROL Household Reach & Frequency]:**&#x200B;このレポートを使用して、デバイス/cookie レベルではなく、IP アドレスに基づく世帯レベルで、広告フォーマット全体の単一ディメンションのインプレッション、リーチ、頻度を確認します。 インサイトを活用して、メディアミックスを最適化し、パフォーマンスを向上させ、リーチを拡大する機会を特定します。 詳しくは、「[&#x200B; カスタムレポートに関するFAQ](/help/dsp/reports/faq-reports.md)」を参照してください。 ユニバーサル IDをターゲットとするプレースメントでは、データは使用できません。

  * **[!UICONTROL Margin]:**&#x200B;このレポートを使用して、キャンペーンまたはプレースメント別の利益率、利益、その他の主要支出指標を確認します。 ユニバーサル IDをターゲットとするプレースメントでは、データは使用できません。

  * **[!UICONTROL Path to Conversion]:**&#x200B;このレポートを使用して、最もパフォーマンスの高い広告インタラクションシーケンスに基づいて予算を最適化し、広告をパーソナライズする方法を特定します。 このレポートには、同じ世帯の一連のインタラクションポイントが表示され、指定したデータ範囲の選択した各コンバージョン指標につながります。 レポートでは、最初のインタラクションとコンバージョンの間に指定されたルックバック期間が使用され、1つのディメンションを含めることができます。

    * [!UICONTROL Channel Assist Type]：次のマーケティングチャネルがコンバージョンプロセスをどのように支援したかを示します：[!UICONTROL Audio Impression]、[!UICONTROL CTV Impression]、[!UICONTROL Display Click]、[!UICONTROL Display Impression]、[!UICONTROL Native Click]、[!UICONTROL Native Impression]、[!UICONTROL Search Click]、[!UICONTROL Video Click]、または[!UICONTROL Video Impression]。

    * [!UICONTROL Campaign ID]または[!UICONTROL Campaign Name]：どのキャンペーンがコンバージョンプロセスを支援したかを表示します。

    * [!UICONTROL Ad ID]または[!UICONTROL Ad Name]は、コンバージョンに至ったDSP広告を示します。

    * [!UICONTROL Ad ID & Paid Keyword (SSC)]または[!UICONTROL Ad Name & Paid Keyword (SSC)]は、コンバージョンに至ったSearch、Social、およびCommerce キーワードを示します。

    レポートの列には、「[!UICONTROL Event #1]」から「[!UICONTROL Event #10]」、「[!UICONTROL Path Length]」、「% \&lt; コンバージョン指標名1\>」、「% \&lt; コンバージョン指標名2\>」などが含まれます。

    最新の10個のインタラクションポイントまで含まれます。 パスの行は、コンバージョン数で並べ替えられます。

    このレポートと[!DNL Advanced Measurement Services]とAdobe Analyticsによって作成されたレポートの比較については、「[&#x200B; カスタムレポートに関するよくある質問](/help/dsp/reports/faq-reports.md)」を参照してください。

  * **[!UICONTROL Path Length]:**&#x200B;このレポートを使用して、コンバージョンに必要なユーザーインタラクションポイントの数を経時的に追跡し、最適な広告頻度を選択できるようにします。 このレポートは、パスの長さ（インタラクションポイント）別のコンバージョン数を示します。例えば、ユーザーが1つの広告インタラクションと2つの広告インタラクションのみを行った後に発生したコンバージョン数などを示します。 このレポートには、複数のコンバージョン指標のデータを含めることができ、最初のインタラクションとコンバージョンの間に指定されたルックバック期間を使用します。 レポートの列には、「[!UICONTROL Path Length]」、「[!UICONTROL Number of] \&lt; コンバージョン指標名1\>」、「% \&lt; コンバージョン指標名1\>」、「\&lt; コンバージョン指標名2\>」、「% \&lt; コンバージョン指標名2\>」などが含まれます。

    10までのパス長ごとにデータが表示されます。10を超えるパス長のデータはグループ化されます。

  * **[!UICONTROL Segment]:**&#x200B;この事前入力されたテンプレートを使用して、ターゲットオーディエンスセグメント別のパフォーマンスを評価します。 レポートには、セグメント名、説明、キー、およびセグメントプロバイダー名が含まれます。 コンバージョン指標やカスタム目標データを含めることができますが、頻度や世帯レベルの指標は含めることはできません。

    >[!NOTE]
    >* インプレッションが複数のセグメントに一致する場合、インプレッションとそのすべての標準、支出、およびパフォーマンス指標は、一致する各セグメントに関連付けられます。 セグメントを組み合わせた行の指標は、キャンペーンの合計よりも高くなる可能性があります。
    >* セグメントのコンバージョン指標とカスタム目標データは、2019年8月2日以降に利用できます。 セグメントに関するその他すべてのデータは、2018年6月1日（PT）以降から利用できます。

  * **[!UICONTROL Site]:**&#x200B;既定では、標準指標、メディア純支出合計、サイト別請求可能な純支出合計が含まれます。

  * **[!UICONTROL Time to Conversion]:**&#x200B;このレポートを使用して、最適なアトリビューションのルックバックウィンドウを決定し、コンバージョンに至るまでの時間が長いキャンペーンを特定します。このキャンペーンは、リターゲティングによってメリットが得られる可能性があります。 このレポートは、最後のインタラクション（広告露出またはクリック）からコンバージョンまでの日数で、コンバージョン数を示します。 このレポートには、複数のコンバージョン指標のデータを含めることができ、最初のインタラクションとコンバージョンの間に指定されたルックバック期間を使用します。 レポートの列には、「[!UICONTROL Time Taken (in days)]」、「[!UICONTROL Number of] \&lt; コンバージョン指標名1\>」、「% \&lt; コンバージョン指標名1\>」、「\&lt; コンバージョン指標名2\>」、「% \&lt; コンバージョン指標名2\>」などが含まれます。 ルックバック期間より長いコンバージョンは、1行にまとめられます（例えば、レポートで30日間のルックバック期間を使用する場合、30日より長いコンバージョンは、「[!UICONTROL Time Taken (in days)]」値が「30+」の行にまとめられます）。

## クロスアカウントレポート {#cross-account-reporting}

複数のDSPアカウントを持つ組織では、組織のニーズに応じて、カスタムレポートでクロスアカウントデータをオプションで有効にすることができます。 例えば、アカウント Aにアカウント Bのデータへのアクセス権を付与し、アカウント Bにアカウント Cのデータへのアクセス権を付与できます（アカウント Aには付与されません）。 この機能を有効にして設定するには、Adobe アカウントチームにお問い合わせください。

この機能が組織で有効になると、アカウント別に次のレポートタイプのいずれかを[&#x200B; フィルター](report-settings.md)できます：[!UICONTROL Custom]、[!UICONTROL Site]、[!UICONTROL Segment]、[!UICONTROL Geo]、[!UICONTROL Device]、[!UICONTROL Frequency (by Impression)]、および[!UICONTROL Conversion]。

[!UICONTROL Settings] > [!UICONTROL Account]のアカウント設定は、a）自分のアカウントでデータを利用できる他のアカウント、およびb）自分のアカウントのデータにアクセスできる他のアカウントを示します。

## [!UICONTROL Custom Reports] ビュー

[!UICONTROL Reports] > [!UICONTROL Custom Reports]には、生成されたレポート、今後生成が予定されているレポート、失敗したレポートなど、既存のレポートが一覧表示されます。 「[!UICONTROL Report Run]」列には、2024年8月22日からレポートがトリガーされた日付が表示されます。 デフォルトでは、ユーザーが作成したすべてのアーカイブされていないレポートがリストされ、最新のレポートが上部に表示されます。 レポートが定期的または1回限りかどうか、レポートタイプ、宛先タイプ、レポート作成者など、ステータス別にリストをさらにフィルタリングできます。

新しいカスタムレポートを作成したり、既存のレポートを編集したり、複製したりして、新しいレポートを作成したり、すぐにレポートを実行したり、過去4か月間のレポートインスタンスをダウンロードしたり、レポートを削除したりできます。

## レポートのステータス {#custom-report-status}

* **[!UICONTROL Yet to start]:** レポートは実行されていません。

* **[!UICONTROL Report generating]:** レポートは現在作成中です。

* **[!UICONTROL Ready to download]:** （繰り返しレポートのみ） レポートの1つ以上のインスタンスをダウンロードでき、複数のレポートインスタンスがスケジュールされています。

* **[!UICONTROL Failed]:** レポートジョブが失敗しました。 レポート行で個々のレポートインスタンスが失敗した理由を確認するには、[!UICONTROL Download]の横にある下向き矢印![&#128279;](/help/dsp/assets/chevron-down.png "下向き矢印")をクリックします。 失敗したレポートジョブには、エラーアイコン （![エラーインジケーター](/help/dsp/assets/indicator-critical.png "エラーインジケーター")）が表示されます。 エラーアイコンの上にカーソルを置くと、エラーの説明が表示されます。

* **[!UICONTROL Completed]:**&#x200B;非定期レポートの場合、レポートは完了します。 定期的なレポートの場合、すべてのレポートインスタンスが完了します。 過去4か月間に完了したすべてのレポートをダウンロードできます。

* **[!UICONTROL Archived]:** レポートはアーカイブされているため、実行できません。 このステータスは、レポートの生成が複数回失敗した場合に設定されます。 現在、ユーザーインターフェイスからこのステータスを設定することはできません。

>[!MORELIKETHIS]
>
>* [&#x200B; カスタムレポートを作成](/help/dsp/reports/report-create.md)
>* [&#x200B; カスタムレポートをダウンロード &#x200B;](/help/dsp/reports/report-download.md)
>* [&#x200B; カスタムレポート設定](/help/dsp/reports/report-settings.md)
>* カスタムレポートに関する[FAQ](/help/dsp/reports/faq-reports.md)
>* [&#x200B; キャンペーン管理ビューのパフォーマンスレポートの種類](/help/dsp/campaign-management/reports/campaign-reports-about.md)
>* [使用可能なレポート列](/help/dsp/reports/report-columns.md)
>* [&#x200B; レポートの宛先について](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [Google Data Studioでカスタムレポートデータを使用](/help/dsp/reports/report-google-data-studio.md)
