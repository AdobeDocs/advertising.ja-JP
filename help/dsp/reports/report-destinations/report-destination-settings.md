---
title: レポート宛先の設定
description: 宛先タイプ別に、レポート宛先に必要な詳細を確認します。
feature: DSP Custom Reports
exl-id: 1437ceea-111a-4c2e-a439-037b3a35865c
TQID: 'https://experienceleague.adobe.com/VB5UY9vm147LQJMKKyGOlhZdNcq6mVDYTT0Ef4RcwVs'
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
  - id: e8b92199-d82f-4b20-9fc3-ffe694f93ce5
    internal-label: Planner
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: d5a6146a6904947286f570f9acf0566b21d5b909
workflow-type: tm+mt
source-wordcount: '486'
ht-degree: 0%
---
# レポート宛先の設定

メール以外のレポートの宛先に必要な詳細は、宛先タイプによって異なります。

>[!NOTE]
>
> また、カスタムレポートをメール受信者に配信することもできます。メール受信者は、保存されたレポート宛先を必要としません。 レポート設定内で、保存先の代わりにメール受信者を指定できます。

## [!UICONTROL FTP]

**[!UICONTROL Name]:**&#x200B;宛先の特定に役立つ名前。

**[!UICONTROL Server]:** サーバーのホスト名。

**[!UICONTROL Port]:** サーバーで使用するポート番号。 デフォルトは&#x200B;*[!UICONTROL 21]*&#x200B;です。

**[!UICONTROL Username]:** サーバーにサインインするユーザー名。

**[!UICONTROL Password]:** サーバーにサインインするためのパスワード。

**[!UICONTROL Path (Optional)]:** ファイルのアップロード先のサーバーパス。

## [!UICONTROL FTP SSL]

**[!UICONTROL Name]:**&#x200B;宛先の特定に役立つ名前。

**[!UICONTROL Server]:** サーバーのホスト名。

**[!UICONTROL Port]:** サーバーで使用するポート番号。 デフォルトは&#x200B;*[!UICONTROL 21]*&#x200B;です。

**[!UICONTROL Username]:** サーバーにサインインするユーザー名。

**[!UICONTROL Password]:** サーバーにサインインするためのパスワード。

**[!UICONTROL Path (Optional)]:** ファイルのアップロード先のサーバーパス。

## [!UICONTROL Google Sheets] {#google-sheets}

**[!UICONTROL Name]:**&#x200B;宛先の特定に役立つ名前。

**[!UICONTROL GCP Key (JSON content)]:** レポート配信に使用される[!DNL Google Cloud] サービス アカウントの完全なJSON キーのコンテンツです。ファイル名またはパスではありません。 キーは、[!DNL Google]が受け入れる有効なサービス アカウント キーである必要があります。 保存先を保存すると、DSPはキーを[!DNL Google]で検証しますが、レポートの対象スプレッドシートまたはワークシートへのアクセスを確認しません。

**[!UICONTROL How to create a GCP key]**&#x200B;を展開して、[!DNL Google Sheets API]を有効にし、サービスアカウントを作成し、そのJSON キーをダウンロードし、スプレッドシートを&#x200B;*[!UICONTROL Editor]*&#x200B;としてサービスアカウントと共有する手順を確認します。

各ターゲットスプレッドシートを、JSON キーの`client_email`値であるサービスアカウントの電子メールアドレスと共有し、編集権限を付与します。 キーを別のサービスアカウントの資格情報に置き換える場合は、新しいサービスアカウントにリンクされたレポートで使用されるすべてのスプレッドシートへのアクセス権を付与します。

キーが拒否された場合は、JSON コンテンツが完了していることを確認し、キーが無効化、削除、または取り消されたかどうかを[!DNL Google Cloud]管理者に確認します。 [!DNL Google]の確認がタイムアウトするか、利用できない場合は、もう一度保存してください。

>[!IMPORTANT]
>
>JSON キーに秘密鍵証明書が含まれています。 レポート、スプレッドシート、スクリーンショットには含めないでください。

宛先には、資格情報のみが保存されます。 [&#x200B; レポート設定](/help/dsp/reports/report-settings.md#google-sheets-delivery)で、対象となるスプレッドシートとワークシートを指定します。 [!DNL Google Data Studio] ダッシュボードで配信されたデータを使用するための完全なワークフローについては、「[Google Data Studioでカスタムレポートデータを使用](/help/dsp/reports/report-google-data-studio.md)」を参照してください。

## [!UICONTROL S3]

**[!UICONTROL Name]:**&#x200B;宛先の特定に役立つ名前。

**[!UICONTROL S3 Bucket URL]:** レポートのアップロード先となる[!DNL Amazon Simple Storage Service] （S3） バケット上のフォルダーへの完全パス。 例：`s3://dsp_account/reports`

**[!UICONTROL Access Key ID]:** （[!DNL Amazon S3]） バケットへのアクセス キーID （[!DNL Amazon]から提供）。

**[!UICONTROL Secret Access Key]:** （[!DNL Amazon S3]） バケットへの秘密アクセス キー（[!DNL Amazon]様から提供）。

## [!UICONTROL SFTP]

**[!UICONTROL Name]:**&#x200B;宛先の特定に役立つ名前。

**[!UICONTROL Server]:** サーバーのホスト名。

**[!UICONTROL Port]:** サーバーで使用するポート番号。 デフォルトは&#x200B;*[!UICONTROL 21]*&#x200B;です。

**[!UICONTROL Username]:** サーバーにサインインするユーザー名。

**[!UICONTROL Password]:** サーバーにサインインするためのパスワード。

**[!UICONTROL Path (Optional)]:** ファイルのアップロード先のサーバーパス。

>[!MORELIKETHIS]
>
>* [&#x200B; レポートの宛先について](/help/dsp/reports/report-destinations/report-destination-about.md)
>* [&#x200B; レポートの宛先を作成](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [[!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)を編集
>* [&#x200B; レポートの宛先を削除](/help/dsp/reports/report-destinations/report-destination-delete.md)
