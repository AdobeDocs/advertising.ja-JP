---
title: Advertising Creative体験について
description: パーソナライズされた広告エクスペリエンスを設定し、パフォーマンスに基づいて広告要素を最適化する方法を説明します。
feature: Creative Experiences
exl-id: 91d4b4e5-c646-4485-8149-89f41dc9c3e6
TQID: 'https://experienceleague.adobe.com/eX9wJedhnS994mEpRna6vL2En7vVXEYWp1xs-hz6iBo'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
  - id: d0d9f2ed-c163-44e1-97a1-4ace121416b8
    internal-label: Creative
subfeature_v2:
  - id: fef5c122-6482-4d17-a8ce-4e70b906f1f4
    internal-label: Audiences
  - id: f1a0ef49-c5d6-4fdf-b0dc-ae6685afe30b
    internal-label: Creative experiences
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: b9ba09022f2808d5e88bc5f0c62978866c48b7c0
workflow-type: tm+mt
source-wordcount: '1313'
ht-degree: 0%
---
# Advertising Creative 2.0のエクスペリエンスについて

各広告エクスペリエンスには、1つの広告タイプ（標準ディスプレイ、標準ビデオ、ダイナミックディスプレイ、またはダイナミックビデオ）を含めることができます。 [!DNL Advertising Creative 2.0]は、1つのクリエイティブ ライブラリ内の広告に2つの異なる広告エクスペリエンス構造を提供します。

* **決定木ターゲティングを使用したエクスペリエンス：** [!DNL Creative]では、決定木モデルを使用して、カスタマージャーニー全体でパーソナライズされた広告エクスペリエンスを設定できます。 ターゲットオーディエンスに応じて、画像、見出し、オファー、ランディングページなど、あらゆる広告要素をカスタマイズできます。

  例えば、シカゴとニューヨークで特定のオーディエンスセグメントに属しているものの、Adobe Analyticsのオーディエンスをニューヨーカーとは異なるランディングページに送っている人に対して、同じクリエイティブバンドルを指定することができます。 また、シカゴとニューヨーク以外の場所に住んでいるセグメント内のユーザーには別のバンドルを、セグメント内に住んでいない他のユーザーには3番目のバンドルを指定することもできます。

  ターゲティングオプションには、次のようなものがあります。

  * Adobe Audience Manager、Adobe Analytics、Advertising DSPのオーディエンスセグメント、アカウント用に読み込まれたその他のファーストパーティセグメント、Advertising DSPのカスタムセグメント、Advertising DSPが提供するサードパーティセグメント、オーディエンスライブラリに組み込まれた既存のAdvertising DSP オーディエンス

  * 特定の地域（国、州、米国内のDMA、都市、郵便番号など）

  * DSP、パブリッシャー、またはパートナーから特定のキーと値のペア（データパスターゲット）が渡されるビューア（SKU=01234567890123またはCart=emptyなど）

  * [!DNL Creative]個のリターゲティングピクセルと指定された属性値

  * 特定のデバイスタイプ、オペレーティングシステム、ブラウザー

  決定ツリーでターゲットオーディエンスブランチを作成したら、クリエイティブのバンドルをブランチに割り当てることで、ターゲットオーディエンスと潜在的なクリエイターを組み合わせることができます。 エクスペリエンスごとに、クリエイティブバンドルの最適化とスケジュールをカスタマイズし、各バンドル内の個々のクリエイターのデフォルトのランディングページとトラッキング URL<!-- later: and any flexible attributes -->を変更できます。

  デフォルトのAI駆動型デシジョンツリーエディター（Beta）では、AI エージェントに対するツリーまたは変更内容を記述し、結果を確認して、インタラクティブなキャンバスを直接編集できます。 既存の手動エディターを使用することもできます。 どちらのエディターも同じタイプのターゲットエクスペリエンスを設定します。 [決定木レイアウト &#x200B;](experience-decision-tree.md)および[決定木ターゲティングでエクスペリエンスを編集](experience-edit-targeting.md)を参照してください。

* **決定木ターゲティングのないエクスペリエンス：** [!DNL Creative]は、オーディエンスを絞り込むことなく、広告エクスペリエンスの広告要素を最適化します。 各エクスペリエンスについて、開始日と終了日および一部のデフォルト設定を指定しますが、ワークフローの多くはエクスペリエンス内で直接実行されません。 クリエイターをエクスペリエンスに直接追加する代わりに、[!UICONTROL Tag Manager]を使用してエクスペリエンスの広告サイズごとに広告タグを作成し、その広告サイズにクリエイターを追加して、クリエイティブの最適化とスケジュールを設定し、ランディングページとトラッキング URLをカスタマイズします<!-- later: and any flexible attributes -->。

>[!NOTE]
>
> これら2種類のエクスペリエンスのワークフローは異なるため、ターゲティングされていないエクスペリエンスをターゲットを絞ったエクスペリエンスに変更したり、ターゲットを絞っていないエクスペリエンスをターゲティングしたりすることはできません。

## Ad serving and optimization

<!-- MORE -->
<!-- When multiple ad variants qualify for an impression -->

[!DNL Creative]は、指定されたターゲティング （該当する場合）、スケジュール、広告のローテーション、最適化目標のオプション、および使用可能な広告在庫に基づいて、エクスペリエンスの1st パーティ広告とトリガーのサードパーティ広告を提供します。

* **スケジュール：** （オプション）特定のクリエイティブを、指定された連続時間に実行するようにスケジュールします。

* **広告のローテーション：**&#x200B;指定された最適化目標、指定されたバンドルシーケンス、または相対的な重みに従って、クリエイティブをアルゴリズムで回転させます。

* **最適化の目標：**&#x200B;最高のクリック率または既存の[Advertising DSP カスタム目標](/help/dsp/optimization/custom-goal.md)に合わせて広告要素を最適化します

  [!DNL Creative]は、エクスペリエンスで最もパフォーマンスの高いアセットにインプレッション共有を与えることで、広告エクスペリエンスを最適化します。 特定のオーディエンスをターゲットにしたエクスペリエンスの場合、ターゲットオーディエンスセットの個々の広告要素のパフォーマンスに基づいて広告を最適化できます。 特定のオーディエンスターゲットを持たないエクスペリエンスの場合、広告要素は、個々の広告要素のパフォーマンスのみに基づいて最適化されます。

例えば、クリックスルー率を最適化するために、最初の2週間はCreative 1を実行し、指定したカスタム目標に対して最適化するために、次の2週間はCreative 2を実行するようにスケジュールできます。

## エクスペリエンスの導入と管理

（必要なすべての広告要素を含む）ライブエクスペリエンスを作成したら、[&#x200B; エクスペリエンス全体のJavaScriptまたはiframe タグを生成できます](experience-tag-export.md)。 エクスペリエンスタグを広告としてAdobe Advertising DSPのキャンペーンにアップロードするか、サードパーティのDSPに広告として実装できます。

>[!NOTE]
>
>階層的なターゲティングの動作は、DSPによって異なる場合があります。 Advertising DSPでは、プレースメントレベルのターゲティングに加えて、広告レベルのターゲティングを適用します。

## エクスペリエンスのパフォーマンスデータ

次のパフォーマンスデータを使用できます。

* [!UICONTROL Creative] > [!UICONTROL Experiences] ビューで[!UICONTROL Metrics] オプションを有効にすると、各エクスペリエンスカードまたは行は、エクスペリエンスが受け取ったインプレッション数とクリック数を示します。

  ![指標オプション &#x200B;](/help/creative/assets/metrics-option.png "指標オプション ")

* [!UICONTROL Experiences] ビューから[任意のエクスペリエンスの詳細なパフォーマンスデータを](experience-performance-details.md)表示できます。

* エクスペリエンス全体のパフォーマンスを監視するには、[&#x200B; カスタムクリエイティブレポート &#x200B;](/help/creative/reports/report-manage.md)を作成します。

## パフォーマンスベースのレコメンデーション {#recommendations}

<!-- May need to add:  When the feature is enabled for your account, t -->

**[!UICONTROL Experiences]** ビューの&#x200B;**[!UICONTROL Recommendations]**&#x200B;列には、標準広告の個々の要素を変更するための候補が表示されます。 提案された変更とその主要業績評価指標への影響を確認し、推奨事項をダウンロードするか、適格な柔軟性の高いHTML5 ディスプレイクリエイティブのバリエーションを生成します。

レコメンデーションでは、広告やクリエイティブのローテーション設定は自動的に変更されません。 生成された広告を保存したら、新しいクリエイティブまたはバンドルをエクスペリエンスに割り当てます。 標準広告に関する[&#x200B; パフォーマンスベースのレコメンデーション &#x200B;](experience-performance-based-recommendations.md)を参照してください。

## アラート指標

[!UICONTROL Alerts]列は、エクスペリエンス、またはその下にあるすべての子クリエイティブに問題がある場合を示します。 ツールバーの右側にある[!UICONTROL Pulse Panel] アイコンは、子クリエイティブを含め、エクスペリエンスにアラートが使用できるかどうかを示します。 詳しくは、「[&#x200B; アラートを表示](/help/creative/reports/alerts-view.md)」を参照してください。

## 顧客体験のステータス {#experience-statuses}

エクスペリエンスのステータスは、手動で設定した&#x200B;*削除済み、*&#x200B;を除き、自動的に設定されます。

| ステータス | 説明 |
| ------ | ----------- |
| [!UICONTROL Live] | エクスペリエンスには、必要なすべての要素が含まれているため、DSPで広告として実装するためのエクスペリエンスタグを生成できます。 ライブ体験は今後も開始される予定です。 |
| [!UICONTROL Draft] | エクスペリエンスのすべての部門にクリエイターが割り当てられているわけではないため、エクスペリエンスは不完全であり、エクスペリエンスタグを生成することはできません。 |
| [!UICONTROL Processing] | 以前はライブ体験が編集されていましたが、現在は不完全です。 エクスペリエンスタグを生成することはできません。 **注：**&#x200B;既にエクスペリエンスのエクスペリエンスタグを実装している場合は、以前のライブバージョンを引き続き提供できます。 後でエクスペリエンスを完成させ、再度公開した場合は、既存のタグ実装を使用して新しいバージョンを提供できます。 |
| [!UICONTROL Deleted] | エクスペリエンスは[!DNL Creative]から削除され、[!UICONTROL Experiences] ビューに表示されなくなります。 |

>[!NOTE]
>
>[!DNL Creative]のエクスペリエンスのステータスに影響を与えずに、DSP内の広告のステータスを変更できます。

## [!UICONTROL Experiences] ビュー

[!UICONTROL Experiences] ビューには、ターゲット設定されたすべてのエクスペリエンスと非ターゲット設定されたすべてのエクスペリエンスが表示されます。 割り当てられたクリエイティブまたはクリエイティブバンドルのエクスペリエンス名、ステータス、開始日と終了日、番号とディメンション、およびエクスペリエンスに動的広告が含まれているかどうかを確認できます。 [!UICONTROL Experiences] ビューで[!UICONTROL Metrics] オプションを有効にすると、各エクスペリエンスカードまたは行は、エクスペリエンスが受け取ったインプレッション数とクリック数を示します。 カードモードの場合は、&lt; ボタンと> ボタンを使用して、複数のクリエイターでエクスペリエンス内のクリエイターをスクロールできます。

エクスペリエンスの作成と管理、エクスペリエンスタグの作成と名前変更、JavaScriptおよびiframe形式でのタグの書き出しを行って、DSPに実装できます。 Advertising DSPを使用している広告主は、オプションで、広告タグをAdvertising DSPキャンペーンに直接アップロードできます。

### 使用可能なアクション

次のアクションを使用できます。 完全なリストについては、クリエイター/エクスペリエンスの章の目次を参照してください。

* [ビュー内のデータのダウンロード](experience-download-view.md)

* ターゲティングを使用したエクスペリエンスを[作成](/help/creative/experiences/experience-create-targeting.md)および[編集](/help/creative/experiences/experience-edit-targeting.md)する

* [Create](/help/creative/experiences/experience-create-no-targeting.md)、[edit](/help/creative/experiences/experience-edit-no-targeting.md)、および[&#x200B; ターゲティングなしでエクスペリエンスの広告タグ &#x200B;](/help/creative/experiences/experience-tag-create-manually.md)を手動で作成する

* [&#x200B; エクスペリエンスを複製](experience-clone.md)

* [&#x200B; エクスペリエンスをプレビュー](experience-preview.md)

* [&#x200B; エクスペリエンスのデモ URL &#x200B;](experience-share-demo-url.md)を共有

* [&#x200B; エクスペリエンスの広告タグを書き出します](experience-tag-export.md)。オプションで、広告タグをAdvertising DSP キャンペーンに直接アップロードすることもできます

* [&#x200B; エクスペリエンスを削除](experience-delete.md)

>[!MORELIKETHIS]
>
>* [決定木ターゲティングでエクスペリエンスを作成](experience-create-targeting.md)
>* [&#x200B; ターゲティングせずにエクスペリエンスを作成](experience-create-no-targeting.md)
