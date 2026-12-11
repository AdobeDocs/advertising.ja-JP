---
title: '[!DNL Google Data Studio]でカスタムレポートデータを使用'
description: '[!DNL Google Data Studio]で使用するためにDSP カスタムレポートデータを[!DNL Google Sheets]に配信する方法について説明します。'
feature: DSP Custom Reports
source-git-commit: 1a2f941788dd063406ba3e8d02a995be21b319b4
workflow-type: tm+mt
source-wordcount: '491'
ht-degree: 0%
---
# [!DNL Google Data Studio]でカスタムレポートデータを使用

DSP カスタムレポートデータを[!DNL Google Sheets]に配信し、[!DNL Google Data Studio]のネイティブ [!DNL Google Sheets] コネクタを使用してダッシュボードを構築できます。 DSPは、レポートデータをスプレッドシートに配信します。[!DNL Google Data Studio]は、DSPに直接接続するのではなく、スプレッドシートを読み取ります。

<!-- Author review before publication: Confirm release availability and end-to-end delivery. The supplied workflow specifies replacement rather than appending; the delivery implementation wasn't found for independent verification. Verify empty results, formats, metadata/header removal, numeric/date handling, size limits, and delivery-error notifications. Verify report editing and copying: the inspected UI loads existing subscriptions without restoring the spreadsheet and worksheet metadata used to save Google Sheets targets. -->

[!DNL Google Sheets]宛先は、[!UICONTROL Household Conversions]件のレポートではサポートされていません。

## 前提条件

* 有効なJSON キーとターゲットスプレッドシートを編集するための権限を持つ[!DNL Google Cloud] サービスアカウント。 「[宛先設定を報告](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)」の「[!UICONTROL Google Sheets]宛先設定」を参照してください。
* レポートデータ用の既存の[!DNL Google Sheets] スプレッドシートとワークシート。
* スプレッドシートを読み取ることができる[!DNL Google] アカウントを使用して[!DNL Google Data Studio]にアクセスします。

DSPの配信には、専用のワークシートを使用します。 エンリッチメントデータと数式を別々のワークシートに保管します。同じワークシートに異なるレポートを書くように設定しないでください。

## レポート配信の設定

1. 「[&#x200B; レポート宛先を作成](/help/dsp/reports/report-destinations/report-destination-create.md)」の手順に従って、サービスアカウントの&#x200B;**[!UICONTROL GCP Key (JSON content)]**&#x200B;を使用して[!DNL Google Sheets]宛先を作成します。 [資格情報の要件](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)を参照してください。

1. 「[&#x200B; カスタムレポートを作成](report-create.md)」の手順に従って、レポートデータを設定し、配信をスケジュールします。 Select **[!UICONTROL Google Sheets]**&#x200B;を&#x200B;**[!UICONTROL Destination Type]**&#x200B;として使用し、**[!UICONTROL GCP Key]**&#x200B;から保存先を選択して、**[!UICONTROL Spreadsheet ID]**&#x200B;と&#x200B;**[!UICONTROL Sheet Name]**&#x200B;を入力します。 フィールドの要件については、[配信設定](report-settings.md)を参照してください。

1. レポートの実行後、想定されるデータがスプレッドシートで使用可能であることを確認します。

各配信は、新しい行を追加するのではなく、ターゲットワークシート内の既存のレポートデータを置き換えます。

## スプレッドシートを[!DNL Google Data Studio]に接続

[!DNL Google Data Studio]でダッシュボードとビジュアライゼーションを作成するには、「[Google シートに接続](https://docs.cloud.google.com/data-studio/connect-to-google-sheets)」の[!DNL Google]の指示に従って、DSP レポートの配信設定で設定されているワークシートに[!DNL Google Data Studio]を接続します。

ダッシュボードを構築する前に、配信されたDSP出力を確認します。 レポート記述行（レポート名や生成タイムスタンプなど）が列見出しの上に表示される場合は、それらの行をコネクタのデータ範囲の外に残します。 DSPの日付と指標がデータソースで正しく解釈されていることを確認します。

DSP レポートの生成と[!DNL Google Data Studio]個のデータの鮮度は別々です。 DSP レポートのスケジュールは、新しいデータがスプレッドシートに配信されるタイミングを制御します。開いているダッシュボードに新しいデータがすぐに表示されるとは限りません。

## トラブルシューティング

* **宛先を保存できません：** [&#x200B; サービスアカウントのキー要件](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)を確認してください。
* **保存された宛先が一覧表示されていません：** アカウントの要件とリストを更新する手順については、[[!UICONTROL GCP Key]設定](report-settings.md#google-sheets-delivery)を確認してください。
* **スプレッドシートが更新されていません：** レポートのステータス、スプレッドシート ID、および正確なワークシート名を確認してください。 ワークシートがまだ存在し、サービスアカウントにスプレッドシートを編集する権限が残っていることを確認します。 それでも期待されるデータが届かない場合は、Adobe アカウントチームにお問い合わせください。
* **ダッシュボードに古いデータが表示されます：** [!DNL Google Data Studio]でデータソースの鮮度設定を調査する前に、スプレッドシートで最新のデータを確認してください。
* **日付または指標に誤ったフィールドタイプがあります：** [!DNL Google Data Studio]のソース値とフィールドタイプを確認してください。 レポートの列名と順序は、ダッシュボードのデータソースと一致させます。
* **サービスアカウントキーの変更：** [更新された資格情報](/help/dsp/reports/report-destinations/report-destination-settings.md#google-sheets)を使用して、「[&#x200B; レポートの宛先を編集](/help/dsp/reports/report-destinations/report-destination-edit.md)」の手順に従います。

>[!MORELIKETHIS]
>
>* 「[&#x200B; カスタムレポートについて](report-about.md)」
>* 「[&#x200B; カスタムレポート設定](report-settings.md)」
>* 「[&#x200B; レポート宛先について](/help/dsp/reports/report-destinations/report-destination-about.md)」
>* 「[宛先設定を報告](/help/dsp/reports/report-destinations/report-destination-settings.md)」
