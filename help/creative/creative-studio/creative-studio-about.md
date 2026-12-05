---
title: Advertising CreativeのCreative Studioについて
description: Creative Studioを使用して、Adobe Advertising CreativeでAIを活用した広告コンテンツを構築する方法を説明します。
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: d0d9f2ed-c163-44e1-97a1-4ace121416b8
    internal-label: Creative
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: e62c50e9c4086c66f28fce1885f1dde2e2ecee4c
workflow-type: tm+mt
source-wordcount: '1074'
ht-degree: 0%
---
# [!DNL Advertising Creative]の約[!UICONTROL Creative Studio]

[!UICONTROL Creative Studio]は、単一のセッションで複数の形式のディスプレイ広告を作成、サイズ変更、調整できるAI支援の環境です。 自然言語のチャットインターフェイスを通じてAIと対話し、広告コンテンツを生成および変更します。コンテンツフィールドのデザイン作業は手作業で行う必要はありません。

## Workspaceの概要

[!UICONTROL Creative Studio]は3つのタブに分かれています：

**[!UICONTROL Creatives]** – 広告作成の開始点。 Creative Studioから生成された既存のクリエイティブを、折りたたみ可能なクリエイティブライブラリに整理して表示します。 ここから、テンプレートから標準ディスプレイ広告を生成したり、カタログデータから動的ディスプレイクリエイティブを作成したり、既存のクリエイティブを管理したりできます（編集、広告バリエーションの生成、プレビュー、複製、ダウンロード、削除、QA、変更ログのレビュー）。 「[Creative Studioで標準広告を管理](creative-studio-manage-standard-ads.md)」および「[Creative Studioで動的広告を管理](creative-studio-manage-dynamic-ads.md)」を参照してください。

**[!UICONTROL Templates]** — アカウントで使用可能なすべてのディスプレイ広告とビデオ広告のテンプレートを、ソース（すべて、システムテンプレート、ユーザーテンプレート）、ステータス、および広告形式でフィルタリングして表示します。 テンプレートのプレビュー、お気に入り、ラベル付け、ダウンロード、削除を行ったり、既存のディスプレイ広告テンプレートから直接広告生成セッションを開始したりできます。 「[Creative Studioでテンプレートを管理](creative-studio-manage-templates.md)」を参照してください。

**[!UICONTROL Assets]** — テンプレートで使用され、広告生成セッション中にAI チャットメッセージに添付できる画像、ビデオ、オーディオファイルを保存します。 アセットの検索、フィルター、アップロード、ダウンロード、削除を行うことができます。 「[Creative Studioでアセットを管理](creative-studio-manage-assets.md)」を参照してください。

## 主な能力

* **広告テンプレートの作成と管理：**

  * **AIを使用してテキストから生成：** [&#x200B; テキストプロンプト &#x200B;](creative-studio-manage-templates.md#template-generate-from-text)からディスプレイ広告テンプレートを生成します（オプションでブランドプロファイルと画像を含む）。 複数の結果を確認し、エディターでテンプレートを開いて、新しいコピーをカスタマイズして保存します。

  * **AIを使用して画像から生成：** [既存の静的ディスプレイ広告画像を編集可能なテンプレートに変換](creative-studio-manage-templates.md#template-generate-from-image)。 Creativeライブラリから画像の広告をSelectし、生成されたテンプレートを確認して、自然言語を使用して変更をリクエストします。 テンプレートエディターを開いて手動で変更し、テンプレートを保存します。

  * **ディスプレイ広告とビデオ広告のテンプレートを作成：** ディスプレイ広告のテンプレートとビデオ広告のテンプレートの両方を作成および管理します。 テンプレートを作成するときは、キャンペーン形式に合わせて[!UICONTROL Display Ad Template]または[!UICONTROL Video Ad Template]を選択します。

  * **HTML5 テンプレートの読み込み：**&#x200B;既存のHTML5広告テンプレートをZIP ファイルとしてアップロードして読み込みます。 [!UICONTROL Import Templates] ダイアログでは、読み込む前に広告主とテンプレート名を割り当てることができます。

  * **テンプレートの整理：** テンプレートをお気に入りにマークし、ラベルを適用し、ステータス、形式、ソースでフィルタリングして、テンプレートライブラリを整理しておきます。

* **広告の作成：**

  * **AIを使用して標準の広告コンテンツを生成：** [!UICONTROL Ad Variations Generator]を使用して、自然言語のチャットインターフェイスを通じて広告コンセプトとバリエーションを生成します。 AI アシスタントは、見出し、サブヘッドライン、CTA、本文、背景画像のバリエーションを生成でき、同じセッションで新しいサイズのテンプレートを作成することもできます。 1 セッションにつき最大10個のコンセプトをアクティブにできます。

  * **パフォーマンスベースのレコメンデーションに基づいて行動：** パフォーマンスレコメンデーションを使用したエクスペリエンスの場合は、[!UICONTROL Ad Variations Generator]を開いて[広告要素の変更を提案した内容に基づいて、適格な柔軟なHTML5 ディスプレイクリエイターのバリエーションを作成します](/help/creative/experiences/experience-performance-based-recommendations.md)。 このワークフローには、フリーフォーム広告の生成とは異なるステップがあります。

  * **フィードを使用した動的なクリエイティブの作成：**&#x200B;動的な広告キャンペーンの場合、製品またはコンテンツカタログを接続して大規模に広告を生成し、AI エージェントを使用してカタログ生成された広告の組み合わせをフィルタリング、プレビュー、品質チェックします。

* **広告コンテンツと形式のカスタマイズ：**

  * **ブランドガイドラインの適用：** [&#x200B; ブランドプロファイル &#x200B;](/help/creative/brands/brand-manage.md)が適用されると、AIはブランドのロゴ、カラーパレット、音声ガイドライン、画像標準、チャネルガイドラインを使用して、生成されたコンテンツをブランドに即したものにします。

  * **ライブラリアセットの添付：** アセットライブラリから選択して、画像やその他のアセットをAI チャットメッセージに直接添付し、コンテンツ生成中もビジュアルコンテキストを利用できるようにします。

  * **広告のサイズ変更：**&#x200B;広告のサイズを1回の手順でIAB標準ディメンションに変更します。 AIがフォーマットごとにコンテンツの配置とサイズを自動的に調整し、キャンバスのコントロール（ズームイン/アウト、画面に合わせる、アニメーションを再生する）が各サイズのレビューに役立ちます。

## 広告制作ワークフロー

<!-- Add links to the other workflows!!!!! -->

| ワークフロー | 使用するタイミング |
| --- | --- |
| [&#x200B; テンプレートから標準広告を生成](creative-studio-manage-standard-ads.md) | ディスプレイ テンプレートまたはビデオ テンプレートをSelectし、[!UICONTROL Ad Variations Generator]を使用して、AIが生成したコンテンツのバリエーションを作成します。 テンプレートが既に存在していて、AIによるコンテンツ生成が必要な場合に最適です。 |
| [&#x200B; パフォーマンスベースのレコメンデーションから標準広告を生成](/help/creative/experiences/experience-performance-based-recommendations.md) | [!UICONTROL Experiences]で、[!UICONTROL Recommendations]列の提案を確認し、対象となる柔軟なHTML5 ディスプレイクリエイティブのバリエーションを生成します。 パフォーマンスデータに基づいて広告要素の変更を提案する場合に最適です。 |
| [動的なクリエイティブの管理](creative-studio-manage-dynamic-ads.md) | 製品またはコンテンツカタログをテンプレートに接続し、カタログフィールドをテンプレート要素にマッピングしてから、AI エージェントを使用して生成されたすべての広告の組み合わせをプレビューおよびQAします。 カタログ主導の大規模なキャンペーンに最適です。 |
| [&#x200B; テキストからテンプレートを生成](creative-studio-manage-templates.md#template-generate-from-text) | ディスプレイ広告テンプレートを記述し、オプションでブランドプロファイルと画像を選択し、AIが生成した結果から選択します。 既存の広告デザインがない新しいテンプレートが必要な場合に最適です。 |
| [画像からテンプレートを生成](creative-studio-manage-templates.md#template-generate-from-image) | （Betaの機能）既存の静的なディスプレイ広告イメージをCreative ライブラリから編集可能なテンプレートに変換し、自然言語を使用して変更をリクエストし、テンプレートを編集して保存します。 既存の画像広告を開始デザインとして使用する場合に最適です。 |
| 新しいテンプレートを作成する | 空白のキャンバスから開始して、ディスプレイまたはビデオテンプレートを作成します。 既存のテンプレートがお客様のニーズを満たしていない場合に最適です。 |
| HTML 5 テンプレートのアップロード | ZIP ファイルとしてパッケージ化された1つ以上のHTML5広告テンプレートを読み込みます。 実稼動対応のHTML5 クリエイターが[!DNL Advertising Creative]以外で作成されている場合に最適です。 |

## 標準的な広告と動的な広告の比較

[!UICONTROL Creative Studio]は、AI エージェントの動作を決定する2つの広告コンテンツ モデルをサポートしています。

**標準広告** – すべての広告コンテンツを提供または生成します。 AI エージェントは、テンプレートレイアウトの制約内で任意のコンテンツフィールド（見出し、CTA、画像、色、コピートーン）を生成、変更、置換できます。 完成した標準広告は、広告主とライブラリを選択してクリエイティブライブラリに保存され、バンドルに添付するオプションも用意されています。 標準広告は、カスタムメッセージ施策に最適です。

**動的広告** — コンテンツは製品またはコンテンツカタログによって駆動されます。 4段階のガイド付きワークフローでは、テンプレートの選択、カタログフィールドとテンプレート要素のマッピング、広告セットの設定を順を追って説明します。 設定が完了すると、AI エージェントはQAとプレビュー役割に移行します。カタログフィールドごとの広告のフィルタリング、品質問題（文字制限、コンテンツオーバーフロー、壊れた画像、コンプライアンス）のフラグ付け、カタログ全体の組み合わせの分析が可能ですが、カタログから取得したコンテンツを直接変更することはできません。 動的な広告コンテンツを変更するには、ソースカタログを更新します。

>[!MORELIKETHIS]
>
>* [Creative Studioで標準広告を管理](creative-studio-manage-standard-ads.md)
>* [Creative Studioで動的なクリエイティブを管理](creative-studio-manage-dynamic-ads.md)
>* [Creative Studioでテンプレートを管理](creative-studio-manage-templates.md)
>* [Creative Studioでアセットを管理](creative-studio-manage-assets.md)
>* [Advertising Creativeでブランドプロファイルを管理](/help/creative/brands/brand-manage.md)
>* [!UICONTROL Creative Studio]&#x200B;[&#128279;](/help/creative/creative-studio/creative-studio-content-credentials.md)のC2PA メタデータ
