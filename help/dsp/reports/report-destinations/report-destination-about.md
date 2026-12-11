---
title: レポートの宛先について
description: カスタムレポートの配信場所の管理について説明します。
feature: DSP Custom Reports
exl-id: f1cc7a0d-13cb-4a27-816b-897f373984a6
TQID: 'https://experienceleague.adobe.com/l9Fbughu2gYhR6rZujlWI0NNXtvMXtk3flVcmYZTceQ'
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
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 8731ed75ef127c285618a232d247df931d0b7bcf
workflow-type: tm+mt
source-wordcount: '223'
ht-degree: 3%
---
# レポートの宛先について

カスタムレポート用の&#x200B;*[!DNL report destinations]*&#x200B;という配信場所を作成および管理できます。 レポートの宛先を設定したら、各カスタムレポートを単一の宛先タイプの1つ以上の場所に配信するように設定できます。 レポートを保存すると、宛先の種類を変更することはできません。

## 使用可能な[!UICONTROL Destination Types]

* [!DNL Amazon Simple Storage Service] ([!DNL S3])
* FTP
* FTP SSL （ベータ版）
* [!DNL Google Sheets]：保存された宛先には、サービス アカウントの資格情報が含まれています。 各レポートには、ターゲットスプレッドシートとワークシートが個別に指定され、レポートフォームには1つのアクティブなターゲットが含まれます。 [!DNL Google Data Studio] ダッシュボードで配信されたデータを使用するには、「[Google Data Studioでカスタムレポートデータを使用](/help/dsp/reports/report-google-data-studio.md)」を参照してください。
* SFTP

>[!NOTE]
>
> また、カスタムレポートをメール受信者に配信することもできます。メール受信者は、保存されたレポート宛先を必要としません。 レポート設定内で、保存先の代わりにメール受信者を指定できます。

## [!UICONTROL Report Destinations] ビュー

[!UICONTROL Report Destinations] ビューには、既存のすべての宛先と、各宛先にリンクされているレポートの数が表示されます。 宛先タイプでリストをフィルタリングできます。

このビューから、新しい宛先を作成したり、既存の宛先を編集および削除したりできます。

>[!NOTE]
>
>既存のレポート宛先の資格情報を更新しても、資格情報が有効である限り、レポート配信が中断されることはありません。

![&#x200B; レポートの宛先](/help/dsp/assets/report-destinations.png)

>[!MORELIKETHIS]
>
>* [&#x200B; レポートの宛先を作成](/help/dsp/reports/report-destinations/report-destination-create.md)
>* [宛先の設定を報告](/help/dsp/reports/report-destinations/report-destination-settings.md)
>* [[!UICONTROL Report Destination]](/help/dsp/reports/report-destinations/report-destination-edit.md)を編集
>* [&#x200B; レポートの宛先を削除](/help/dsp/reports/report-destinations/report-destination-delete.md)
