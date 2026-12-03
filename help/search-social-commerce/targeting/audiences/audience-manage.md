---
title: オーディエンスの管理
description: オーディエンスライブラリと、[!DNL Google Ads]、[!DNL Microsoft Advertising]および[!DNL ChatGPT Ads]でサポートされているオーディエンスを管理する方法について説明します。
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: 939c2d3f0d6f9230313d7f68423a05bb39512c08
workflow-type: tm+mt
source-wordcount: '2148'
ht-degree: 0%
---
# オーディエンスの管理

*[!DNL Google Ads]、[!DNL Microsoft Advertising]、[!DNL ChatGPT Ads] アカウントのみ*

オーディエンスは、[&#x200B; ターゲット &#x200B;](audience-targets-manage.md)または[除外](audience-exclusions.md)として、同じ広告ネットワークでサポートされているキャンペーンと広告グループに使用できるユーザーグループです。 広告ネットワークは、ターゲティングできるオーディエンスの規模を決定します。

[!DNL ChatGPT Ads]の場合、[!UICONTROL Targets]と[!UICONTROL Exclusions]のビューではなく、[&#x200B; キャンペーン設定](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)に含めるオーディエンスまたは除外するオーディエンスを選択します。

## [!UICONTROL Library] ビューについて {#audience-view-about}

[!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Library] ビューには、選択した広告主のオーディエンスが一覧表示されます。

### ネットワーク別オーディエンス

**[!UICONTROL Network]** メニューを使用して、表示するオーディエンスを選択します。

* **[!UICONTROL All Other Network]:** [!DNL Google Ads]および[!DNL Microsoft Advertising] オーディエンス （以下を含む）:

  * **[!DNL Google Ads]:**&#x200B;顧客データ ベース、市場内、類似オーディエンス。

  * **[!DNL Microsoft Advertising]:** リマーケティング、動的リマーケティング、カスタム、カスタマーマッチ、市場内などの類似オーディエンス。

* **[!UICONTROL ChatGPT Ads]:**&#x200B;個々の[!DNL ChatGPT Ads] アカウントに属する顧客リスト オーディエンス。

### 必要な権限

* **[!UICONTROL View Audiences]:** オーディエンスデータを表示します。

* **[!UICONTROL Edit Audience Library]:** サポートされているオーディエンスを作成および編集し、行を選択して、サポートされているオーディエンスを削除します。

### 使用可能なアクション

* [顧客リストから [!DNL ChatGPT Ads]  カスタムオーディエンスを作成](#audience-chatgpt-create)

* [顧客データリストからカスタマーマッチオーディエンスを作成する](#audience-customer-list-create)

* [&#x200B; [!DNL Adobe] 件のオーディエンスから [!DNL Google Ads] 件のオーディエンスを作成](#audience-adobe-create)

* [Microsoft Advertising動的リマーケティングオーディエンスの作成](#audience-dynamic-create)

* [顧客データリストを使用した顧客一致オーディエンスの更新](#audience-customer-list-edit)

* [動的リマーケティングオーディエンスの編集](#audience-dynamic-edit)

* [動的リマーケティングオーディエンスの削除](#audience-delete)

* [選択した行のすべてのデータをクリップボードにコピー](#copy-to-clipboard)

## オーディエンスデータソース {#audience-data-sources}

次のデータソースに基づいてオーディエンスを使用できます。

* **Adobe オーディエンスセグメント：** オプトインしたAdobe Audience ManagerまたはAdobe Analytics アカウントを持つ広告主は、既存の[!DNL Adobe] セグメントに基づいて[!DNL Google Ads]人の顧客マッチオーディエンスを使用できます。

  * [!DNL Analytics] アカウントを持つ広告主で、Audience Managerを持っていない場合、オーディエンスはAdobe CX Enterpriseと共有された[!DNL Analytics] セグメントのユーザーIDを使用します。

  * Audience Manager アカウントを持つ広告主の場合、オーディエンスは、Search、Social、およびCommerceを宛先とするAudience Manager セグメントのユーザーIDを使用します。 これには、Adobe CX Enterpriseに公開された[!DNL Analytics]個のセグメントと、Adobe CX Enterprise Audience Libraryを使用して作成されたセグメントが含まれます。

  [!DNL Google Ads] アカウントは、[顧客の一致](https://support.google.com/adspolicy/answer/6299717)の対象で、[&#x200B; ユーザーID セグメント &#x200B;](https://support.google.com/google-ads/answer/9199250)に対してオプトインしている必要があります。 Search, Social, &amp; Commerceの広告主アカウントも、カスタマーマッチオーディエンスの作成を許可するように設定する必要があります。 この機能を有効にするには、Adobe アカウントチームにお問い合わせください。

  顧客データベースのオーディエンスの[!DNL Adobe]個のセグメントデータとcookie同期ファイルは、毎日[!DNL Google Ads]個に同期されます。

* **Adobe Campaignのメールリスト：** Adobe アカウントチームは、[!DNL Campaign]のメールリストから[!DNL Google Ads]のカスタマーマッチオーディエンスを作成および更新するワークフローを設定できます。 ワークフローは、オーディエンスライブラリではなく、[!DNL Campaign]で設定されています。 「[Adobe Campaign メールリストからカスタマーマッチオーディエンスを作成](/help/search-social-commerce/legacy-ui/campaign-management/campaigns/google-audience-from-campaign-email-list.md)」を参照してください。

* **顧客データリスト：**&#x200B;対象アカウントが[!DNL Google Ads]または[!DNL Microsoft Advertising]の広告主は、顧客関係管理（CRM）システムのプライマリ IDを含むCSV ファイルに基づいて、顧客照合オーディエンスを使用できます。 [!DNL ChatGPT Ads]個のアカウントでは、CSVまたはTXT カスタマーリスト [&#128279;](#audience-chatgpt-create)から作成された カスタムオーディエンスをサポートしています。

* **動的リマーケティングリスト：** [!DNL Microsoft Advertising] アカウントを持つ広告主は、製品の閲覧者や過去の購入者など、最近製品を操作したユーザーに基づいてオーディエンスを使用できます。 これらのオーディエンスを活用するには、関連するweb ページに広告ネットワークのJavaScriptコンバージョンタグとオーディエンストラッキングタグが必要です。

  動的リマーケティングオーディエンスは、検索連動型およびオーディエンスネットワーク上のショッピングキャンペーンと共に、商品広告によるユーザーのリターゲティングを行い、検索キャンペーンと共にテキスト広告と動的検索広告によるユーザーのリターゲティングを行うことができます。

  >[!NOTE]
  >
  >動的リマーケティングオーディエンスターゲットの入札修飾子は、[!UICONTROL Auto-optimize Bid Adjustment Values]設定のポートフォリオでは最適化されません。

>[!NOTE]
>
>[!DNL Google Ads]および[!DNL Microsoft Advertising] オーディエンスの場合、Search, Social, &amp; Commerceには、オーディエンスの作成または編集に使用した[!DNL Adobe] セグメントからアップロードした顧客データや顧客データは保存されません。

## 顧客リストから[!DNL ChatGPT Ads] カスタムオーディエンスを作成 {#audience-chatgpt-create}

[!DNL ChatGPT]の&#x200B;*広告は、[!DNL OpenAI]*&#x200B;による試験的な機能です

顧客リストからカスタムオーディエンスを作成して、[!DNL ChatGPT Ads] キャンペーンのユーザーをターゲットまたは除外します。 オーディエンスを作成するには、[!UICONTROL Edit Audience Library]権限が必要です。

作成後に[!DNL ChatGPT Ads] オーディエンスを編集することはできません。 別の顧客リストを使用するには、新しいオーディエンスを作成し、[&#x200B; キャンペーン設定](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)を更新します。

### オーディエンスファイルの準備

最大500 MBのCSV ファイルまたはTXT ファイルを使用します。 サポートされるIDには、生またはSHA-256でハッシュ化されたメールアドレスと電話番号、生のAndroid広告ID （GAID）が含まれます。

* **CSV:**&#x200B;各列のデータを識別するヘッダーを含めます。 サポートされているヘッダーは`email`、`phone_number`、`phone`、`email_sha256`、`phone_number_sha256`および`gaid`です。

* **TXT:** ヘッダー行なしで、行ごとに1つの識別子を含めます。 ファイルをアップロードするときに識別子の種類を選択します。

### リストをアップロードし、オーディエンスを作成します

1. メインメニューで、**[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;をクリックし、**[!UICONTROL Library]** タブをクリックします。

1. **[!UICONTROL Network]** メニューのSelect **[!UICONTROL ChatGPT Ads]**。

1. **[!UICONTROL Create Audience]**&#x200B;をクリックします。

1. **[!UICONTROL Basic Settings]**&#x200B;で、[!DNL ChatGPT Ads]とアカウントを選択します。

1. **[!UICONTROL Audience Details]**&#x200B;に、**[!UICONTROL Audience Name]**&#x200B;とオプションの&#x200B;**[!UICONTROL Description]**&#x200B;を入力します。

1. リンクされた[!DNL Adobe]と[!DNL ChatGPT]個のプライバシーポリシーを読み、チェックボックスを選択して、その条件に同意していることを示します。

1. **[!UICONTROL Audience file]**&#x200B;で、デバイスまたはネットワークからファイルを選択します。

1. （TXT ファイルのみ） **[!UICONTROL Identifier type]**&#x200B;をSelect: *[!UICONTROL Email]*、*[!UICONTROL Phone]*、*[!UICONTROL Android advertising ID (GAID)]*、*[!UICONTROL Hashed Email (SHA-256)]*、または&#x200B;*[!UICONTROL Hashed Phone (SHA-256)]*。

1. **[!UICONTROL Upload File]**&#x200B;をクリックし、アップロードが完了するのを待ちます。

1. **[!UICONTROL Review and Save]**&#x200B;をクリックします。

1. 設定を確認します。 設定を変更するには、該当するセクションの&#x200B;**[!UICONTROL Edit]**&#x200B;をクリックします。

1. **[!UICONTROL Create]**&#x200B;をクリックします。

処理には時間がかかる場合があります。 [!UICONTROL Library] ビューで、**[!UICONTROL Refresh]**&#x200B;をクリックしてオーディエンスデータを更新します。

処理後、[&#x200B; キャンペーン設定](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)で&#x200B;**[!UICONTROL Include audience]**&#x200B;または&#x200B;**[!UICONTROL Exclude audience]**&#x200B;のオーディエンスを選択します。 オーディエンスは、キャンペーンと同じアカウントに属し、含める場合と除外する場合の適格要件を満たす必要があります。

## 顧客データリストからカスタマーマッチオーディエンスを作成する {#audience-customer-list-create}

顧客の一致のみ&#x200B;*の対象となる*[!DNL Google Ads]&#x200B;および[!DNL Microsoft Advertising] アカウント

[!DNL Microsoft Advertising]の場合、ファイルに電子メールアドレスを含めることができます。 [!DNL Google Ads]の場合、ファイルには、電子メールアドレス、郵送先住所、電話番号、ユーザーID、またはモバイルデバイス IDを含めることができます。

1. 顧客データを必要な形式で、最大10 MBのCSV ファイルを準備します。

   氏名、メールアドレス、電話番号は、SHA-256を使用してハッシュ化する必要があります。 選択した識別子タイプに対する広告ネットワークの書式設定要件に従います。 カスタマッチリストの準備については、[Google Adsの書式設定ガイドライン &#x200B;](https://support.google.com/google-ads/answer/7476159)または[Microsoft Advertisingの手順を参照してください](https://help.ads.microsoft.com/#apex/ads/en/56921)。

1. メインメニューで、**[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;をクリックし、**[!UICONTROL Library]** タブをクリックします。

1. **[!UICONTROL Network]** メニューのSelect **[!UICONTROL All Other Network]**。

1. **[!UICONTROL Create Audience]**&#x200B;をクリックします。

1. **[!UICONTROL Basic Settings]**&#x200B;で、広告ネットワークとアカウントを選択します。

1. **[!UICONTROL Data Source]**&#x200B;で、「顧客リスト」オプションを選択します。

1. **[!UICONTROL Audience Name]**&#x200B;を入力し、**[!UICONTROL Data Upload Type]**&#x200B;を選択します。

   * ([!DNL Microsoft Advertising]) **[!UICONTROL Emails]**.

   * （[!DNL Google Ads]） **[!UICONTROL Emails, Phones, and/or Mailing Addresses]**、**[!UICONTROL User IDs]**、または&#x200B;**[!UICONTROL Mobile Device IDs]**。

     ユーザーID リストは、[!DNL Google Ads] アカウントがユーザーID セグメントに対して適格でオプトインされている場合にのみ使用してください。

1. （モバイルデバイス ID リストのみ） **[!UICONTROL OS Type]**&#x200B;をSelectし、**[!UICONTROL App ID]**&#x200B;を入力します。

   Android アプリの場合、`https://play.google.com/store/apps/details?id=com.example.game`の`com.example.game`など、[!DNL Google Play]のパッケージ名を使用します。 IOS アプリの場合は、`id284882215`など、[!DNL App Store]のアプリケーション IDを使用します。 開発チームがIDを指定できます。

1. **[!UICONTROL Select File]**&#x200B;で、デバイスまたはネットワークからCSV ファイルを選択します。

1. 「[!DNL Adobe]」および「ad network」のプライバシーポリシーに同意することを示すチェックボックスをSelectします。

1. （[!DNL Google Ads]; オプション）欧州経済地域（EEA）または英国（UK）でビジネスを行い、必要なすべてのユーザーの同意を収集している場合は、同意チェックボックスを選択して、広告および広告のパーソナライゼーションに対する同意ステータスを&#x200B;**[!UICONTROL GRANTED]**&#x200B;として送信します。

   チェックボックスをオフのままにすると、同意ステータスが&#x200B;**[!UICONTROL UNSPECIFIED]**&#x200B;として送信されます。 [!DNL Google Ads]は、不特定の同意ステータスを持つEEA ユーザーと英国ユーザーのデータを無視します。これにより、データの不整合やパフォーマンスの問題が発生する可能性があります。

1. **[!UICONTROL Upload File]**&#x200B;をクリックし、アップロードが完了するのを待ちます。

1. 利用可能な場合は、**[!UICONTROL Membership Days]**&#x200B;を含め、残りのオーディエンス設定を構成します。

   メンバーシップ日数は、ユーザー<!-- cookies -->がオーディエンスに残る期間を指定します。 選択したアカウントとオーディエンスタイプのフォームに表示される制限に従います。

1. **[!UICONTROL Review and Save]**&#x200B;をクリックします。

1. 設定を確認します。 設定を変更するには、該当するセクションの&#x200B;**[!UICONTROL Edit]**&#x200B;をクリックします。

1. **[!UICONTROL Create]**&#x200B;をクリックします。

広告ネットワークがファイルを処理するのに最大24時間かかる場合があります。 カスタマーマッチとその制限[&#128279;](https://support.google.com/displayvideo/answer/9539301)に関するGoogle Ads ドキュメントを参照してください。

## [!DNL Adobe]人のオーディエンスから[!DNL Google Ads]人の顧客一致オーディエンスを作成 {#audience-adobe-create}

*Adobe AdvertisingとAdobe Audience ManagerまたはAdobe AdvertisingとAdobe Analyticsの統合のみを持つ広告主*

選択した[!DNL Adobe] セグメントごとに個別の[!DNL Google Ads] オーディエンスが作成されます。 新しい各オーディエンスは、元の[!DNL Adobe] オーディエンスと同じ名前になります。 ライブラリ内でこれらのオーディエンスを編集することはできません。

1. 前提条件を完了します。

   1. [!DNL Adobe]管理者またはアカウントマネージャーに、広告主の顧客マッチオーディエンスを有効にするように依頼します。

   1. [Adobe Experience Platform Identity Service](https://experienceleague.adobe.com/docs/id-service/using/home.html?lang=ja){target="_blank"} バージョン 2.0以降を実装します。

   1. オーディエンスを追跡する必要がある広告主のweb ページに、可能な限り高いレベルで次のタグをデプロイします。

      `<script src="//pixel.everesttech.net/rlsa/<Advertising_Cloud_UserID>" type="text/javascript"> </script>`

      `Advertising_Cloud_UserID`を広告主の一意の数値ユーザーIDに置き換えます。

   1. 承認済みユーザー[が、Adobe CX Enterprise](/help/search-social-commerce/legacy-ui/admin/sync-adobe-audiences.md)の広告主の組織アカウントとの同期を設定します。

1. メインメニューで、**[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;をクリックし、**[!UICONTROL Library]** タブをクリックします。

1. **[!UICONTROL Network]** メニューからSelect **[!UICONTROL All Other Network]**&#x200B;を選択し、**[!UICONTROL Create Audience]**&#x200B;をクリックします。

1. **[!UICONTROL Basic Settings]**&#x200B;で、[!DNL Google Ads]とアカウントを選択します。

1. **[!UICONTROL Data Source]**&#x200B;で、「[!DNL Adobe] オーディエンス」オプションを選択します。

   Adobe Account Managerに連絡するように求めるプロンプトが表示された場合、この機能は広告主に対して有効になっていません。 有効になるまで続行できません。

1. **[!UICONTROL Adobe Audience]**&#x200B;で、1つ以上の使用可能なセグメントを選択します。 リストを検索できます。

1. Selectは、**[!UICONTROL Audience Type]**&#x200B;で使用可能な顧客リストのユーザーID オプションです。

1. 「[!DNL Adobe]」および「ad network」のプライバシーポリシーに同意することを示すチェックボックスをSelectします。

1. 利用可能な場合は、**[!UICONTROL Membership Days]**&#x200B;を含め、残りのオーディエンス設定を構成します。

   選択したアカウントとオーディエンスタイプのフォームに表示される制限に従います。

1. **[!UICONTROL Review and Save]**&#x200B;をクリックして設定を確認し、**[!UICONTROL Create]**&#x200B;をクリックします。

Search, Social, &amp; Commerceは、[!DNL Google] トラッキング URLを各ソースセグメントに自動的にプッシュして、[!DNL Google]がオーディエンスをトラッキングできるようにします。 [!DNL Google]は、オーディエンスの処理に最大24時間かかる場合があります。

>[!TIP]
>
>リアルタイムのセグメンテーションには、Audience Managerで作成したオーディエンスを利用できます。 Adobe CX Enterpriseに同期された[!DNL Analytics] セグメントは、毎日同期されるため、母集団が少ない可能性があります。 セグメントに適格なユーザーは、翌日まで含めることはできません。

## Microsoft Advertising動的リマーケティングオーディエンスの作成 {#audience-dynamic-create}

同じトラッキングタグを使用して、複数の動的リマーケティングオーディエンスを作成できます。

1. 必要な製品IDとページタイプのパラメーター[&#128279;](https://help.ads.microsoft.com/#apex/ads/en/56910/1/#exp85)を含むMicrosoft Advertising ユニバーサルイベントトラッキング （UET） タグを、関連するweb ページに実装します。 タグの名前を指定します。

1. メインメニューで、**[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;をクリックし、**[!UICONTROL Library]** タブをクリックします。

1. **[!UICONTROL Network]** メニューからSelect **[!UICONTROL All Other Network]**&#x200B;を選択し、**[!UICONTROL Create Audience]**&#x200B;をクリックします。

1. **[!UICONTROL Basic Settings]**&#x200B;で、[!DNL Microsoft Advertising]とアカウントを選択します。

1. **[!UICONTROL Data Source]**&#x200B;で、動的リマーケティングリストオプションを選択します。

1. **[!UICONTROL Audience Name]**&#x200B;を入力します。

1. **[!UICONTROL Tag Name]**&#x200B;で、ユーザーがオーディエンスを構成するweb ページでUET タグを選択します。

1. **[!UICONTROL Whom to add to your audience]**&#x200B;で、**[!UICONTROL General Visitors]**、**[!UICONTROL Product Searchers]**、**[!UICONTROL Product Viewers]**、**[!UICONTROL Past Buyers]**&#x200B;または&#x200B;**[!UICONTROL Shopping Cart Abandoners]**&#x200B;を選択します。

1. 利用可能な場合は、**[!UICONTROL Membership Days]**&#x200B;を含め、残りのオーディエンス設定を構成します。 フォームに表示されている制限に従います。

1. **[!UICONTROL Review and Save]**&#x200B;をクリックして設定を確認し、**[!UICONTROL Create]**&#x200B;をクリックします。

動的リマーケティングオーディエンスは、少なくとも300人のユーザーが含まれれば、ターゲティングの対象となります。

## 顧客データリストを使用した顧客一致オーディエンスの更新 {#audience-customer-list-edit}

*[!DNL Google Ads]および[!DNL Microsoft Advertising] アカウントのみ*

データファイルから作成された顧客一致オーディエンスを更新できますが、[!DNL Adobe]個のオーディエンスから作成された[!DNL Google Ads]個のオーディエンスを更新することはできません。 メンバーを追加または削除したり、既存のすべてのメンバーを置き換えたりできます。 複数のライブラリオーディエンスを一度に編集したり、**[!UICONTROL Audience Name]**、**[!UICONTROL Data Source]**、**[!UICONTROL Data Upload Type]**&#x200B;を変更したりすることはできません。

1. 元のリストと同じデータタイプを使用して、必要な形式で最大10 MBのCSV ファイルを準備します。

   氏名、メールアドレス、電話番号は、SHA-256を使用してハッシュ化する必要があります。 選択した識別子タイプに対する広告ネットワークの書式設定要件に従います。 カスタマッチリストの準備については、[Google Adsの書式設定ガイドライン &#x200B;](https://support.google.com/google-ads/answer/7476159)または[Microsoft Advertisingの手順を参照してください](https://help.ads.microsoft.com/#apex/ads/en/56921)。

1. メインメニューで、**[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;をクリックし、**[!UICONTROL Library]** タブをクリックします。

1. **[!UICONTROL Network]** メニューのSelect **[!UICONTROL All Other Network]**。

1. 1人のオーディエンスの横にあるチェックボックスをSelectし、一括操作ツールバーの「**[!UICONTROL Edit]**」をクリックします。

1. （モバイルデバイス ID リストのみ）元のリストと同じアプリとオペレーティングシステムを使用して、**[!UICONTROL OS Type]**&#x200B;をSelectし、もう一度&#x200B;**[!UICONTROL App ID]**&#x200B;を入力します。

1. **[!UICONTROL Select Action]**&#x200B;で、次を選択します。

   * **[!UICONTROL Add]:** アップロードされたファイルから、まだオーディエンスに含まれていないメンバーを追加します。

   * **[!UICONTROL Delete]:** アップロードしたファイルのメンバーをオーディエンスから削除します。

   * **[!UICONTROL Replace]:**&#x200B;既存のすべてのオーディエンスメンバーを、アップロードされたデータに置き換えます。

1. **[!UICONTROL Select File]**&#x200B;で、CSV ファイルを選択し、プライバシーポリシーに同意し、該当する同意設定を設定します。

   オーディエンスを更新するたびに、新しいファイルのアップロードとプライバシーポリシーの承認が必要になります。

1. **[!UICONTROL Upload File]**&#x200B;をクリックし、アップロードが完了するのを待ちます。

1. **[!UICONTROL Review and Save]**&#x200B;をクリックして設定を確認し、**[!UICONTROL Update]**&#x200B;をクリックします。

広告ネットワークがオーディエンスの更新を処理するのに時間がかかる場合があります。

## 動的リマーケティングオーディエンスの編集 {#audience-dynamic-edit}

[!DNL Microsoft Advertising]動的リマーケティングオーディエンスの名前、UET タグ、訪問者タイプを変更できます。 複数のライブラリオーディエンスを一度に編集することはできません。

1. メインメニューで、**[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;をクリックし、**[!UICONTROL Library]** タブをクリックします。

1. **[!UICONTROL Network]** メニューのSelect **[!UICONTROL All Other Network]**。

1. 1つの動的リマーケティングオーディエンスの横にあるチェックボックスをSelectし、一括アクションツールバーの「**[!UICONTROL Edit]**」をクリックします。

1. **[!UICONTROL Audience Name]**、**[!UICONTROL Tag Name]**&#x200B;または&#x200B;**[!UICONTROL Whom to add to your audience]**&#x200B;を編集します。

1. フォームで編集可能なその他の設定を設定します。

1. **[!UICONTROL Review and Save]**&#x200B;をクリックして設定を確認し、**[!UICONTROL Update]**&#x200B;をクリックします。

## 動的リマーケティングオーディエンスの削除 {#audience-delete}

[!DNL Microsoft Advertising]個の動的リマーケティングオーディエンスを1つずつ削除できます。 ライブラリから他の[!DNL Google Ads]または[!DNL Microsoft Advertising]個のオーディエンスタイプを削除することはできません。

1. メインメニューで、**[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;をクリックし、**[!UICONTROL Library]** タブをクリックします。

1. **[!UICONTROL Network]** メニューのSelect **[!UICONTROL All Other Network]**。

1. 動的リマーケティングオーディエンスの横にあるチェックボックスをSelectに設定します。

1. 一括操作ツールバーで、**[!UICONTROL Delete]**&#x200B;をクリックします。

1. 確認メッセージで、**[!UICONTROL Confirm]**&#x200B;をクリックします。

## 選択した行のすべてのデータをクリップボードにコピー {#copy-to-clipboard}

ビューに表示されるフィルターと列に従って、選択した行に表示される情報をコピーします。 情報はタブ区切り値（TSV）として保存されます。

1. データをコピーする各行の横にあるチェックボックスをSelectします。

1. 一括操作ツールバーで、**[!UICONTROL Copy]**&#x200B;をクリックします。

>[!MORELIKETHIS]
>
>* [および [!DNL Microsoft Advertising]](audience-targets-manage.md)のオーディエンスターゲットを管理 [!DNL Google Ads] 
>* [および [!DNL Microsoft Advertising]](audience-exclusions.md)のオーディエンス除外の管理 [!DNL Google Ads] 
