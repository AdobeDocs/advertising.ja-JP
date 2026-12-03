---
title: '[!DNL ChatGPT Ads]のカスタムオーディエンスの管理'
description: ChatGPT広告キャンペーンの顧客リストオーディエンスを作成および削除する方法について説明します。
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: ee30758d-9ffe-4cd7-8f26-0d4394f041f6
    internal-label: Demand Side Platform
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5c8abd9803b9b84634160c93c29da110e232b2a0
workflow-type: tm+mt
source-wordcount: '402'
ht-degree: 0%
---
# [!DNL ChatGPT Ads]のカスタムオーディエンスの管理

*Beta機能*

顧客リストからカスタムオーディエンスを作成して、[!DNL ChatGPT Ads] キャンペーンのユーザーをターゲットにしたり除外したりできます。 これらのオーディエンスは、選択した[会話型広告アカウント &#x200B;](account-manage.md)に属しており、通常のDSP オーディエンスとは別に管理されます。

[!UICONTROL Conversational Ads Beta] > [!UICONTROL Audiences] ビューには、各オーディエンスのステータス、一致したユーザー数、説明、オーディエンス IDが一覧表示されます。 一致したユーザー数は、アップロードした識別子の数ではなく、範囲として表示されます。

## カスタムオーディエンスの作成 {#audience-create}

作成後にオーディエンスを編集することはできません。 別の顧客リストを使用するには、新しいオーディエンスを作成し、[&#x200B; キャンペーンターゲティング &#x200B;](campaign-manage.md#campaign-settings)を更新します。

### オーディエンスファイルの準備

最大500 MBの空でないCSV ファイルまたはTXT ファイルを使用します。 サポートされるIDには、生またはSHA-256でハッシュ化されたメールアドレスと電話番号、生のAndroid広告ID （GAID）が含まれます。

* **CSV:**&#x200B;各列のデータを識別するヘッダーを含めます。 サポートされているヘッダーは`email`、`phone_number`、`phone`、`email_sha256`、`phone_number_sha256`および`gaid`です。

* **TXT:**&#x200B;行ごとに1つの識別子を含めます。 ファイルをアップロードするときに識別子の種類を選択します。

### リストをアップロードし、オーディエンスを作成します

1. メインメニューで、**[!UICONTROL Conversational Ads Beta]**&#x200B;をクリックします。

1. サブメニューで、**[!UICONTROL Audiences]**&#x200B;をクリックします。

1. 右上で、広告主と[!DNL ChatGPT Ads] アカウントを選択します。

1. **[!UICONTROL Create audience]**&#x200B;をクリックします。

1. **[!UICONTROL Audience name]**&#x200B;とオプションの&#x200B;**[!UICONTROL Description]**&#x200B;を入力します。

1. **[!UICONTROL Audience file]**&#x200B;の場合は、**[!UICONTROL Choose file]**&#x200B;をクリックし、ファイルを見つけて選択します。

1. （TXT ファイルのみ） Select the **[!UICONTROL Identifier type]**: *電子メール*、*電話*、*Android広告ID （GAID）*、*ハッシュ化された電子メール （SHA-256）*、または&#x200B;*ハッシュ化された電話（SHA-256）*。

1. リンクされたプライバシーポリシーを読み、**[!UICONTROL I agree to these privacy policies.]**&#x200B;を選択します。

1. **[!UICONTROL Create audience]**&#x200B;をクリックします。

処理には時間がかかる場合があります。 「**[!UICONTROL Refresh]**」をクリックして、オーディエンスのステータスと一致したユーザー数を更新します。 作成に通常よりも時間がかかる場合は、オーディエンスを再度作成する前に、数分後にもう一度リストを確認してください。

### キャンペーンでのオーディエンスの使用 {#audience-eligibility}

[&#x200B; キャンペーン設定](campaign-manage.md#campaign-settings)の[!UICONTROL Include audience]および[!UICONTROL Exclude audience] フィールドを使用します。

* **インクルージョン：** オーディエンスの準備が整っており、少なくとも25,000人のユーザーが一致している必要があります。

* **除外：** オーディエンスの準備が整っている必要がありますが、一致するユーザーの最小数はありません。

まだ処理中、処理失敗、または一致するユーザーがないオーディエンスは選択できません。 同じオーディエンスを含めることも除外することもできません。

## カスタムオーディエンスの削除 {#audience-delete}

オーディエンスを削除すると、[!DNL OpenAI]にアーカイブされます。 アクションは元に戻すことができません。

1. メインメニューで、**[!UICONTROL Conversational Ads Beta]**&#x200B;をクリックします。

1. サブメニューで、**[!UICONTROL Audiences]**&#x200B;をクリックします。

1. 右上で、広告主と[!DNL ChatGPT Ads] アカウントを選択します。

1. オーディエンスの&#x200B;**[!UICONTROL Actions]**&#x200B;列で、**[!UICONTROL ...]>[!UICONTROL Delete]**&#x200B;をクリックします。

1. 確認メッセージで、**[!UICONTROL Delete audience]**&#x200B;をクリックします。

>[!MORELIKETHIS]
>
>* DSP[&#128279;](about.md)の会社概要 [!DNL ChatGPT Ads] 
>* [会話型広告キャンペーンの管理](campaign-manage.md)
>* [会話型広告アカウントの管理](account-manage.md)
