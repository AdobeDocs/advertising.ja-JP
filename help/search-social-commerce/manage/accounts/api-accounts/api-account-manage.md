---
title: （新しいUI）広告ネットワークアカウントの管理
description: 広告ネットワーク APIを介して同期された広告ネットワークの新しいUIで、アカウントの詳細を設定および管理する方法について説明します。
feature: Search Campaign Management
exl-id: a50b2943-7568-401c-be5b-ff6f62629488
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
source-git-commit: fe08aecf6e525edee125f7022160b14451492b25
workflow-type: tm+mt
source-wordcount: '3377'
ht-degree: 0%
---
# （新しいUI） API接続による広告ネットワークアカウントの管理

これらの手順では、認証、接続更新、ステータスチェックなど、APIを介してSearch、Social、およびCommerceが同期するアドネットワークアカウントを管理する方法について説明します。

アカウントを作成、編集、または再認証するには、アカウントを編集する権限が必要です。

各広告ネットワークで使用できる機能について詳しくは、「[&#x200B; サポートされているインベントリ &#x200B;](/help/search-social-commerce/introduction/supported-inventory.md)」を参照してください。

## [!UICONTROL Accounts] ビューについて {#account-view-about}

[!UICONTROL Manage] > [!UICONTROL Accounts] ビューには、選択した広告主アカウントのフィルタリングされたビュー内のすべての広告ネットワークアカウントが一覧表示されます。 アカウント名をクリックして、そのアカウント用にフィルタリングされた[!UICONTROL Campaigns] ビューを開きます。

### アカウント認証とアクセスステータス {#authentication-status}

認証とアクセスの詳細は、広告ネットワークとアカウントで利用可能な情報によって異なります。 有効または正常に認証されたアカウントには、引き続き権限が欠落している可能性があります。

次の列には、アカウントのステータス、認証およびアクセスの詳細が表示されます。

* **[!UICONTROL Status]:** アカウントの操作ステータス。認証と権限とは別です。 有効なアカウントは、広告ネットワークとデータを同期し、サポートされているアカウント管理および最適化機能を使用できます。 無効なアカウントは、Search, Social, &amp; Commerce内のアクティビティを停止します。 アカウントのステータス表示では、**[!UICONTROL Enabled]**&#x200B;には緑色のインジケーター、**[!UICONTROL Disabled]**&#x200B;には赤色のインジケーター、**[!UICONTROL Pending]**&#x200B;にはオレンジ色のインジケーターが使用されます。 ビューまたはアカウント設定から[&#x200B; アカウントを有効または無効にできます](#enable-disable-account)。

* **[!UICONTROL Authenticated]:** アカウントが認証されているかどうか：

  * **[!UICONTROL Yes]:** アカウントが認証されました。

  * **[!UICONTROL No]:** アカウントが認証されていません。 認証エラーが使用可能な場合は、赤い警告アイコンの上にカーソルを置くと、エラーが表示されます。

  * **[!UICONTROL Not Applicable]:**&#x200B;認証は、APIを介して接続するのではなく、アカウントのデータをアップロードするため、適用されません。

  * **[!UICONTROL Expiring in N days]**、**[!UICONTROL Expiring today]**、または&#x200B;**[!UICONTROL Expired]:**&#x200B;有効期限に関する情報が利用可能で、トークンが14日以内に期限切れになったり、既に期限切れになったりすると、トークンの有効期限に関する警告が&#x200B;**[!UICONTROL Yes]**&#x200B;に置き換わります。 警告アイコンをクリックして、アカウントのアクセスの詳細と[再認証](#reauthenticate)を表示します。

* **[!UICONTROL Manager Account for Cross-Account Conversions]:** （[!DNL Google Ads] アカウントのみ）クロスアカウントコンバージョンアップロードに使用される関連マネージャーアカウントのID。 マネージャーアカウントでエラーが発生すると、IDの横に警告アイコンが表示されます。 エラーを表示するには、アイコンの上にカーソルを置きます。 マネージャーアカウントの資格情報は、広告ネットワークアカウントの資格情報とは別です。 マネージャーアカウントの資格情報を追加または更新するには、**[!UICONTROL Setup]** > **[!UICONTROL Manager Accounts]**&#x200B;を使用します。 「[&#x200B; マネージャーアカウントの管理](/help/search-social-commerce/set-up/manager-account-manage.md)」を参照してください。

* **[!UICONTROL Access Level]:** アクセス レベルの値が使用できない場合に、**[!UICONTROL Full]**、**[!UICONTROL Limited]**、**[!UICONTROL None]**&#x200B;または&#x200B;**[!UICONTROL Not Applicable]**&#x200B;などの報告されたアカウント アクセス レベル。

  権限がない場合は、警告アイコンをクリックして、アカウントのアクセスの詳細を表示します。 **[!UICONTROL Access]** セクションには、権限が&#x200B;**[!UICONTROL Granted]**&#x200B;または&#x200B;**[!UICONTROL Missing]**&#x200B;として一覧表示されます。 影響の詳細が使用可能な場合、**[!UICONTROL Not working]** セクションには、影響を受ける機能が一覧表示されます。 [再認証](#reauthenticate)して権限を更新するには、**[!UICONTROL Update Access]**&#x200B;をクリックします。

### 使用可能なアクション

使用可能なアクションは、権限とアカウントタイプによって異なります。

* [広告ネットワークアカウントの詳細の作成](#create-account)

* [広告ネットワークアカウントの詳細を編集](#edit-account)

* [広告ネットワークアカウントの再認証](#reauthenticate)

* [広告ネットワークアカウントを有効または無効にする](#enable-disable-account)

* [アカウントデータを広告ネットワークと同期する](sync-api-accounts.md)

* [[!UICONTROL Accounts] ビューでのパフォーマンス グラフの表示](#account-performance-graph)

* [[!UICONTROL Accounts] ビューからのデータビューレポートの管理](#account-reports)

## [!DNL Meta Ads] トークンの拡張と有効期限の通知 {#meta-token-expiration}

[!DNL Meta Ads] アカウントの場合、Search, Social, &amp; Commerceは、有効期限が切れる14日前に認証トークンを自動的に拡張しようとします。 拡張機能が成功した場合、アラートは送信されず、ユーザーの操作は必要ありません。

拡張機能が失敗した場合、[!UICONTROL Accounts] ビューにはトークン有効期限の警告が表示され、[!UICONTROL Notification Center]は有効期限の7、5、2、および1日前にアカウントにアクセスできるすべてのユーザーにメール通知を送信します。

各メールには次が含まれます。

* アカウント名とトークンの有効期限までの日数。

* 認証されたユーザーの名前とメールアドレス。これにより、受信者は誰が行動する必要があるのかを把握できます。

* [への直接リンクは、アカウントを再認証します](#reauthenticate)。

* トークンの有効期限が切れると機能が停止します。

## 広告ネットワークアカウントの詳細の作成 {#create-account}

アカウントの同期を有効にするには、アカウントのアクセス資格情報と追跡オプションを含み、ステータスが&#x200B;*enabled*&#x200B;の対応するアカウントレコードを作成する必要があります。

>[!NOTE]
>
>広告ネットワークで実際のアカウントを作成するには、広告ネットワークのweb サイトに移動します。

1. メインメニューで、**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**&#x200B;をクリックします。

1. **[!UICONTROL Create Account]**&#x200B;をクリックします。

1. 広告ネットワークの名前をクリックして、アカウント設定を開きます。

1. （[!DNL ChatGPT Ads]と[!DNL Yandex]を除くすべての広告ネットワーク）「**[!UICONTROL Authenticate]**」タブで、広告主の資格情報を使用してポップアップウィンドウでサインインを完了し、要求されたアカウントアクセスを許可します。

   セットアップ画面は自動的に更新され、認証が成功すると&#x200B;**[!UICONTROL Authentication Successful]**&#x200B;と表示されます。 ログインウィンドウを再度開く必要がある場合は、**[!UICONTROL Open login again]**&#x200B;をクリックします。 ブラウザーがウィンドウをブロックする場合は、ブラウザーの設定を編集して、サイトのポップアップを許可します。

   [!DNL Meta Ads]の場合、欠落している権限とその影響を警告で特定します。 認証が成功したからといって、必ずしもすべての要求された権限が付与されたとは限りません。

   **[!UICONTROL Next]**&#x200B;をクリックして続行します。

1. 使用可能な各タブで[&#x200B; アカウント設定](#account-settings-api)を指定します。 ポップアップで認証されたアカウントの場合、**[!UICONTROL Select Accounts]** タブの&#x200B;**[!UICONTROL Linked Ad Accounts]**&#x200B;から同期するアカウントを選択します。

1. **[!UICONTROL Save]**&#x200B;をクリックします。

   アカウント内のすべてのキャンペーンの最近のコストとクリックデータは、検索、ソーシャル、Commerceの時間単位で更新されます。 デフォルトでは、広告ネットワークに応じて、過去5～10日間データを利用できます。 ただし、必要に応じて、プロジェクト立ち上げチームは過去60日間までのデータを取得できます。

## 広告ネットワークアカウントの詳細を編集 {#edit-account}

アカウントのアクティビティを有効または無効にするには、アカウント全体でデフォルトのトラッキングパラメーターを変更するか、トラッキングとレポートに使用する[!DNL Analytics] レポートスイートを変更して、アカウントの詳細を編集します。 接続または権限を更新するには、アカウント設定または[!UICONTROL Accounts] ビューから[&#x200B; アカウントを再認証できます](#reauthenticate)。

>[!NOTE]
>
>広告ネットワーク上の実際のアカウントを編集するには、広告ネットワークのweb サイトに移動します。

1. メインメニューで、**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**&#x200B;をクリックします。

1. 次のいずれかの方法でアカウントをSelectします。

   * アカウント名の横にあるチェックボックスをSelectし、一括操作ツールバーの「**[!UICONTROL Edit]**」をクリックします。

   * アカウント名の上にカーソルを置き、**...**&#x200B;をクリックしてから、**[!UICONTROL Edit]**&#x200B;をクリックします。

1. 使用可能なタブで[&#x200B; アカウント設定](#account-settings-api)を編集します。

1. **[!UICONTROL Save]**&#x200B;をクリックします。

   >[!NOTE]
   >
   >Search, Social, &amp; Commerceは、新しいアカウントデータを広告ネットワーク上のアカウントデータと同期させる必要があります。 Search, Social, &amp; Commerceによって広告ネットワーク上の変化が検出されると、1日に1回、またはそれ以上の頻度で自動的に行われます。

## 広告ネットワークアカウントの再認証 {#reauthenticate}

*ポップアップ認証を使用するアカウントの場合。[!DNL ChatGPT Ads]または[!DNL Yandex] アカウントには適用できません*

アカウントの広告ネットワーク接続を更新したり、権限を更新したりするには、アカウントを再認証します。

1. （同じブラウザーアプリケーションで同じ広告ネットワークの別のアカウントにログインしている場合）広告主以外のアカウントからログアウトします。

1. メインメニューで、**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**&#x200B;をクリックします。

1. 次のいずれかの方法で認証を開きます。

   * （アカウントの&#x200B;**[!UICONTROL Authenticated]**&#x200B;値が&#x200B;**[!UICONTROL No]**&#x200B;の場合）アカウント名にカーソルを合わせ、**...**&#x200B;をクリックし、使用可能な場合は&#x200B;**[!UICONTROL Re authenticate]**&#x200B;をクリックします。

   * （トークンの有効期限に関する警告が表示された場合） **[!UICONTROL Authenticated]**&#x200B;列の警告アイコンをクリックし、**[!UICONTROL Reauthenticate]**&#x200B;をクリックします。

   * （権限がない場合） **[!UICONTROL Access Level]**&#x200B;列の警告アイコンをクリックし、**[!UICONTROL Update Access]**&#x200B;をクリックします。

   * （アカウント設定から）アカウント名の横にあるチェックボックスをSelectし、一括操作ツールバーの&#x200B;**[!UICONTROL Edit]**&#x200B;をクリックするか、アカウント名にカーソルを合わせたまま、**...**&#x200B;をクリックし、**[!UICONTROL Edit]**&#x200B;をクリックします。 **[!UICONTROL Account Details]** タブの&#x200B;**[!UICONTROL Account Authentication]**&#x200B;で、**[!UICONTROL Re authenticate]**&#x200B;をクリックします。

1. 広告主の資格情報を使用してポップアップウィンドウでサインインを完了し、要求されたアカウントアクセスを許可します。

   新しいアクセストークンは、再認証が成功すると自動的に保存されます。 他のアカウント設定も変更する場合は、**[!UICONTROL Save]**&#x200B;をクリックして変更を保存します。

   [!DNL Meta Ads]の場合、情報メッセージは、再認証が成功した後に欠落している権限を識別します。 影響を受ける機能を特定するには、[&#x200B; アクセスの詳細](#authentication-status)を確認してください。

## 広告ネットワークアカウントを有効または無効にする {#enable-disable-account}

広告ネットワークアカウントを有効にすると、Search, Social, &amp; Commerceは、キャンペーンデータをアカウントと（サポートされている場合）同期し、ポートフォリオ内のキャンペーンの自動入札やキャンペーン予算をプッシュします。 広告ネットワークアカウントを無効にすると、Search、Social、およびCommerceは、アカウント上のすべてのアクティビティを停止します。 アカウントがアクティブな間に収集されたデータは引き続き保存されますが、キャンペーン管理ビューとレポートには、アカウントが無効になっている期間のデータは含まれません。 後でアカウントを再度有効にして、アカウントのアクティビティを再開できます。

1. メインメニューで、**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**&#x200B;をクリックします。

1. 次のいずれかの操作を行います。

   * （[!UICONTROL Accounts] ビューから）:

     * （アカウントを有効にするには） Select アカウント名の横にあるチェックボックスをオンにし、一括操作ツールバーの「**[!UICONTROL Enable]**」をクリックします。

     * （アカウントを無効にするには） アカウント名の横にあるチェックボックスをSelectし、一括操作ツールバーの「**[!UICONTROL Disable]**」をクリックします。

   * （アカウント設定から）:

     1. 次のいずれかの方法でアカウントをSelectします。

        * アカウント名の上にカーソルを置き、**...**&#x200B;をクリックしてから、**[!UICONTROL Edit]**&#x200B;をクリックします。

        * アカウント名の横にあるチェックボックスをSelectし、一括操作ツールバーの「**[!UICONTROL Edit]**」をクリックします。

     1. 「**[!UICONTROL Account Details]**」タブで、**[!UICONTROL Account Enabled]**&#x200B;をオンにしてアカウントを有効にするか、オフにしてアカウントを無効にします。

     1. **[!UICONTROL Save]**&#x200B;をクリックします。

## [!UICONTROL Accounts] ビューでのパフォーマンス グラフの表示 {#account-performance-graph}

指定した日付範囲と通貨のフィルタービューで、アカウント間で合計される最大3つの指標を含むパフォーマンスグラフを開いて設定します。

### パフォーマンスグラフを表示

1. メインメニューで、**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**&#x200B;をクリックします。

1. 日付範囲を指定し、パフォーマンスを表示するアカウントのフィルターを適用します。

1. データテーブルの上にある「![&#x200B; グラフ &#x200B;](/help/search-social-commerce/assets/charts.png " グラフ ")」をクリックします。

1. （オプション） **[!UICONTROL Currency]**&#x200B;と&#x200B;**[!UICONTROL Metrics]**&#x200B;を使用して、通貨と、チャートに含める最大3つの指標を指定します。

### 表示されているパフォーマンスグラフを非表示にする

* データテーブルの上にある「![&#x200B; グラフ &#x200B;](/help/search-social-commerce/assets/charts.png " グラフ ")」をクリックします。

## [!UICONTROL Accounts] ビューからのデータビューレポートの管理 {#account-reports}

[!UICONTROL Accounts] ビューの1つ以上のアカウントのデータ行を含むレポートを生成し、レポートをMicrosoft Excel ワークシート ファイル （XLSX形式）としてダウンロードします。 レポートには、指定した日付範囲のビューに表示される列が含まれます。

生成に失敗した完了レポートとレポートを削除できます。

### フィルタリングされたデータ行を含むレポートを生成する

1. メインメニューで、**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**&#x200B;をクリックします。

1. 日付範囲を指定し、ダウンロードするデータのフィルターを適用します。

1. データをダウンロードするアカウントを指定します。

   * 特定のアカウントのデータをダウンロードするには、アカウントの横にあるチェックボックスをオンにします。

   * フィルタリングされたビュー内のすべてのアカウントのデータをダウンロードするには、すべてのチェックボックスをオフのままにします。

1. データテーブルの上にあるツールバーで、![&#x200B; レポートをダウンロード &#x200B;](/help/search-social-commerce/assets/download.png " レポートをダウンロード ") **[!UICONTROL Reports]**&#x200B;をクリックします。

1. [!UICONTROL Grid Reports] ダイアログで、デフォルトの&#x200B;**[!UICONTROL Report Name]**&#x200B;を保持するか、別の名前を入力して、**[!UICONTROL Generate]**&#x200B;をクリックします。

   レポートが&#x200B;**[!UICONTROL Recently Generated]** リストに追加されました。

1. （オプション）完了したファイルをダウンロードするには、ファイル名の横にある![&#x200B; ダウンロード &#x200B;](/help/search-social-commerce/assets/download.png " ダウンロード ")をクリックします。

   ファイルは、ブラウザーの通常の手順に従ってダウンロードされます。

### 完成したレポートをダウンロード

1. メインメニューで、**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**&#x200B;をクリックします。

1. データテーブルの上にあるツールバーで、![&#x200B; レポートをダウンロード &#x200B;](/help/search-social-commerce/assets/download.png " レポートをダウンロード ") **[!UICONTROL Reports]**&#x200B;をクリックします。

1. [!UICONTROL Grid Reports] ダイアログの&#x200B;**[!UICONTROL Recently Generated]** リストで、ファイル名の横にある![&#x200B; ダウンロード &#x200B;](/help/search-social-commerce/assets/download.png " ダウンロード ")をクリックします。

   ファイルは、ブラウザーの通常の手順に従ってダウンロードされます。

### レポートの削除

1. メインメニューで、**[!UICONTROL Manage]** \> **[!UICONTROL Accounts]**&#x200B;をクリックします。

1. データテーブルの上にあるツールバーで、![&#x200B; レポートをダウンロード &#x200B;](/help/search-social-commerce/assets/download.png " レポートをダウンロード ") **[!UICONTROL Reports]**&#x200B;をクリックします。

1. [!UICONTROL Grid Reports] ダイアログの&#x200B;**[!UICONTROL Recently Generated]** リストで、完了したレポートまたは生成に失敗したレポートの名前の横にある![削除](/help/search-social-commerce/assets/delete-new.png "削除")をクリックします。

1. 削除を確認します。

## 広告ネットワークアカウント設定 {#account-settings-api}

アカウント設定は広告ネットワークによって異なります。 以下のすべての設定が表示されない場合があります。

### [!UICONTROL Authenticate] タブ

（ポップアップ認証を使用するアカウントの作成中に表示）広告主の資格情報を使用して広告ネットワークに接続します。 タブには接続ステータスが表示され、ログインポップアップを再度開くための&#x200B;**[!UICONTROL Open login again]**&#x200B;が含まれています。

### [!UICONTROL Select Accounts]/[!UICONTROL Account Details] タブ {#account-details}

[!DNL ChatGPT Ads] アカウントの場合、タブの名前は&#x200B;**[!UICONTROL Enter Account Details]**&#x200B;です。

**[!UICONTROL Account Name]:**&#x200B;検索、ソーシャル、およびCommerce内のアカウントに表示される名前。

>[!NOTE]
>
>Search、Social、CommerceとAdobe Analyticsの統合があり、検索アカウントの名前を変更した場合は、Adobe アカウントチームにマッピングを更新するように依頼します。

**[!UICONTROL Linked Ad Accounts]:** （ポップアップ認証を使用するアカウントの作成中に表示）同期する広告ネットワークアカウント。 ネットワークログインにリンクされている広告アカウントから選択します。

**[!UICONTROL Access Key]:** （[!DNL ChatGPT Ads] アカウントのみ。必須）広告アカウントへの接続に使用されるアクセスキー。 [!DNL ChatGPT Ads] アカウントはポップアップ認証を使用していません。

**[!UICONTROL Search, Social, & Commerce Tracking]> [!UICONTROL Enable Tracking]:** （[!DNL ChatGPT Ads] アカウントのみ）ランディングページのサフィックス ベースのトラッキングを有効にするかどうかを指定します。 新規アカウントのトラッキングはデフォルトでオフになっています。 [&#x200B; キャンペーンの[!UICONTROL Campaign Tracking] タブ &#x200B;](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)で、個々のキャンペーンのトラッキングを設定することもできます。

追加のランディングページ URL パラメーターを指定するには、[&#x200B; キャンペーンレベル [!UICONTROL Landing Page Suffix]](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)または[広告グループレベル [!UICONTROL Landing Page Suffix]](/help/search-social-commerce/manage/ad-groups/ad-group-settings-chatgpt.md)を使用します。

>[!NOTE]
>
>[!DNL ChatGPT Ads]の場合、このトラッキング設定は、[&#x200B; ピクセル &#x200B;](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md)および[&#x200B; コンバージョンイベント &#x200B;](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)の作成とは別です。 キャンペーンデータを[!DNL Adobe Analytics]に送信するには、[[!UICONTROL Set up Adobe Analytics] タブ &#x200B;](#adobe-analytics)でレポートスイートも選択します。

**[ログインの詳細]:** （[!DNL Yandex] アカウントのみ）使用するアカウント資格情報：

* **[!UICONTROL Login]:** アカウントへのAPI アクセスを有効にするログイン名またはID。

* **[!UICONTROL Password]:** アカウントのパスワード。

* **[!UICONTROL Access Key]:**&#x200B;使用する開発者アカウントのアクセス キー。

* **[!UICONTROL Application ID]:** アカウントに使用する開発者トークン。 同じトークンがすべての[!DNL Yandex] アカウントに使用されます。

* **[!UICONTROL Purse Campaign ID]:** （[!DNL Yandex] アカウント （共有アカウント設定が無効になっているアカウントのみ、オプション）アカウント内のすべての広告キャンペーンの支払いに使用されるキャンペーンの数値ID。

* **[!UICONTROL Finance Token]:** （[!DNL Yandex] アカウントで、共有アカウント設定が無効になっている場合のみ、オプション）金融関連のAPI呼び出し（ポートフォリオ最適化のために広告主キャンペーン間で資金を再配分する場合など）用の開発者トークン。

**[!UICONTROL Currency]:** （読み取り専用）アカウントに使用される通貨の略語。 この値は、レコードを保存すると、広告ネットワーク上のアカウントに設定された通貨で自動的に入力されます。

**[!UICONTROL Time Zone]:**&#x200B;広告主のタイムゾーン。 この値は、レコードを保存すると、広告主のSearch, Social, &amp; Commerce アカウント用に設定されたタイムゾーンで自動的に入力されます。

**[!UICONTROL Login]:** （読み取り専用） アカウントへのログインに使用したユーザーアカウント。

**[!UICONTROL Account Synchronization and Management]> [!UICONTROL Account Enabled]:** Search, Social, &amp; Commerceは、キャンペーンデータをアカウントと（サポートされている場合）同期し、ポートフォリオ内のキャンペーンの自動入札やキャンペーン予算をプッシュします。

**[!UICONTROL Account Authentication]> [!UICONTROL Re authenticate]:** （ポップアップ認証を使用するアカウントの編集中に表示）接続を更新するか、アカウント権限を更新します。 新しいアクセストークンは、再認証が成功すると自動的に保存されます。

## [!UICONTROL Setup Tracking] タブ

*[!DNL ChatGPT Ads] アカウントでは利用できません。 代わりに[[!UICONTROL Enter Account Details] タブ &#x200B;](#account-details)でトラッキングを設定します。*

<!-- This should be the name of the whole left side of options -- they're all enabled/disabled depending on whether you enable our tracking -->

**[!UICONTROL Search, Social, & Commerce Tracking]:** Adobe Advertising コンバージョントラッキングサービスを使用してトラッキングを有効にするかどうかを指定します。 この方法では、一意のクリックトラッキング IDを生成し、ユーザーをトラッキング目的でAdobe Advertising サーバーにリダイレクトしてから、クライアントのランディングページに送信します。 このメソッドには、オプションでカスタマイズできるデフォルトのトラッキングオプションがあり、各URLに追加するパラメーターを指定することもできます。

この機能を有効にするには、**[トラッキングを有効にする]**&#x200B;をオンにします。

>[!NOTE]
>
>* この設定を変更した場合は、アカウントのトラッキング URLを再生成する必要があります。
>* キャンペーンレベルのトラッキングオプションは、アカウントレベルの設定を上書きします。

**[!UICONTROL Tracking Type]:** （Search, Social, &amp; Commerce トラッキングが有効になっている場合）エンドユーザーを最終URLまたは宛先URLにリダイレクトする方法。 選択したオプションは、アカウントまたはキャンペーンのすべての入札単位に適用されます。 デフォルトのアカウントレベル設定は広告主のトラッキング設定から継承され、デフォルトのキャンペーンレベル設定はアカウント設定から継承されます。

* *[!UICONTROL Standard]:* エンドユーザーを指定されたURLにリダイレクトします。

* *[!UICONTROL Token]:* エンドユーザーをURLにリダイレクトし、クリック用の検索、ソーシャル、およびCommerce ID （`ef_id`）をクエリ文字列パラメーターとして記録します。このパラメーターはトークンとして使用されます。 オフラインのトランザクションをレポートする場合、Search、Social、およびCommerceでAdobe Analyticsとデータを交換する場合、または[!DNL Apple Safari] ブラウザー内で発生するすべてのコンバージョンをトラッキングする場合は、このオプションを選択します。

>[!NOTE]
>
>* [!UICONTROL Standard]から[!UICONTROL Token]に切り替える場合、またはその逆の場合は、アカウントのトラッキング URLを再生成する必要があります。
>* アカウントレベルの設定は、キャンペーンレベルで上書きできます。

**[!UICONTROL Auto Update]:** （検索、ソーシャル、およびCommerce トラッキングが有効になっている場合）は、ブラウザーとサーバー間で互換性を保つためにトラッキング URLを標準化します。 Search, Social, &amp; Commerceは、次の同期中に、次の情報を自動的にアドネットワークにアップロードします。（a） トラッキングテンプレートのSearch, Social, &amp; Commerce トラッキングパラメーターと、最終的なURLに追加された同じパラメーター、または（b） Search, Social, &amp; Commerce トラッキングコードが埋め込まれた新しい宛先URL。 [Adobe AdvertisingとAdobe Analyticsの統合](https://experienceleague.adobe.com/docs/advertising/integrations/analytics/overview.html?lang=ja)およびサーバーサイド AMO ID （s_kwcid）設定を持つ広告主の場合、アップロードには[!DNL Google Ads] アカウントと[!DNL Microsoft Advertising] アカウントの[AMO ID パラメーター](/help/integrations/analytics/ids.md#amo-id)も含まれます。 デフォルトのアカウントレベル設定は、広告主のトラッキング設定から継承されます。 アカウントレベルの設定は、キャンペーンレベルで上書きできます。

トラッキング URLは、同期されていないエンティティ（つまり、追加された新しいエンティティとプロパティが変更された既存のエンティティ）に対してのみ毎日更新されます。 したがって、既存の広告主/アカウント/キャンペーンに対してこの設定を「無効」から「有効」に変更した場合、既に同期している既存のエンティティのトラッキング URLは更新されません。 既存の同期中のエンティティのURLにトラッキングを追加するには、Adobe アカウントチームに連絡し、1回限りの手動同期プロセスをリクエストしてください。 自動アップロードプロセスは、今後の変更を処理します。

**[!UICONTROL URL Encoding]:** （Search, Social, &amp; Commerce トラッキングが有効になっている場合、リンク先URLを持つアカウントのみ） エンドユーザーのアドレスバー内のベース URLをエンコードします（`=`ではなく`%3D`など）。

**[!UICONTROL Tracking Level]:** （Search, Social, &amp; Commerce トラッキングが有効になっている場合、アカウントレベルとキャンペーンレベルで利用可能です。並列トラッキングが有効な広告ネットワークには適用されません） リダイレクトと追加パラメーターを関連URLに追加することで、クリックと収益をトラッキングするレベル：

* *[!UICONTROL Keyword]:* キーワードレベルでのみデータを追跡します。 [!DNL Yandex]では利用できません。

* *[!UICONTROL Ad]:*&#x200B;広告レベルでのみデータを追跡します。 [!DNL Naver]では利用できません。

* *[!UICONTROL Keyword and Ad]:* キーワードレベルと広告レベルの両方でデータを追跡します。 [!DNL Naver]および[!DNL Yandex]では利用できません。

**[!UICONTROL Landing Page Suffix]** （[!DNL Google Ads]および[!DNL Microsoft Advertising] アカウントのみ。オプション）情報を追跡するために最終的なURLの末尾に追加するパラメーター。企業が追跡する必要があるすべてのパラメーターを含めます。

例：`param1=value1&param2=value2`

Adobe Advertising クリック トラッキングを使用するアカウントでは、サフィックスに広告ネットワークのクリック ID （[!DNL Microsoft Advertising]の`msclkid`; Googleの`gclid`）を含める必要があります。 Adobe Analyticsとの統合を持つアカウントでは、AMO ID パラメーター（`s_kwcid`で始まる）を使用する必要があります。 アカウントにサーバーサイド AMO ID実装がある場合、ユーザーが広告をクリックするとパラメーターが自動的に追加されます。それ以外の場合は、ここで手動で追加する必要があります。  [!DNL Google Ads]&#x200B;[&#128279;](/help/search-social-commerce/tracking/formats-click-tracking-google.md)の[必要なサフィックス形式と [!DNL Microsoft Advertising]](/help/search-social-commerce/tracking/formats-click-tracking-microsoft.md)の必要なサフィックス形式を参照してください。

>[!NOTE]
>
>* このフィールドは、[!UICONTROL Auto Update] トラッキング設定で更新されません。
>* 下位レベルの最終URL サフィックスは、アカウントレベルのサフィックスを上書きします。 メンテナンスを容易にするために、個々のアカウントコンポーネントに対して異なるトラッキングが必要でない限り、アカウントレベルのサフィックスのみを使用します。 広告グループレベル以下でサフィックスを設定するには、広告ネットワークのエディターを使用します。

**アカウントトラッキング URL**: （[!DNL Google Ads]、[!DNL LY Ads]、および[!DNL Microsoft Advertising] アカウントのみ。オプション）アカウントのデフォルトのトラッキングテンプレート。すべてのオフランディングドメインのリダイレクトとトラッキングパラメーターを指定し、最後のページ URLもパラメーターに埋め込みます。 例：リダイレクトを含める`{lpurl}?source={network}&id=5`または`http://www.trackingservice.example.com/?url={lpurl}?source={network}&id=5`。

* 最終的なURLを埋め込むには：

  * （[!DNL Google Ads]および[!DNL Microsoft Advertising]のみ）トラッキングテンプレートの最終的なURLを示すパラメーターのリストについては、[[!DNL Google Ads]  ドキュメント &#x200B;](https://support.google.com/google-ads/answer/6305348)の「使用可能な[!DNL ValueTrack] パラメーター」の節の「トラッキングテンプレートのみ」パラメーター（[!DNL Microsoft Advertising]のみ） [[!DNL Microsoft Advertising]  ドキュメント &#x200B;](https://help.ads.microsoft.com/#apex/3/en/56799)または（[!DNL Google Ads]のみ）を参照してください。

  * （[!DNL LY Ads]のみ） パラメーター`!{lpurl}`を使用して、ランディングページ URLを示します。

* 必要に応じて、URL パラメーターと、キャンペーン用に定義された任意のカスタムパラメーターを、アンパサンド（&amp;）で区切って含めることができます（`{lpurl}?matchtype={matchtype}&device={device}`）。

* オプションで、サードパーティのリダイレクトとトラッキングを追加できます。

* キャンペーン設定に「[!UICONTROL EF Redirect]」と「[!UICONTROL Auto Upload]」が含まれている場合、レコードを保存すると、Search、Social、およびCommerceに独自のリダイレクトコードとトラッキングコードが自動的にプレフィックスされます。

>[!NOTE]
>
>* [!DNL Google Ads]の場合、並列追跡を有効にするソースからのクリックに代わらないマクロの使用を避けてください。 広告主がマクロを使用する必要がある場合は、Adobe アカウントチームがカスタマーサポートまたは実装チームと協力してマクロを追加します。
>* 最も詳細なレベルのトラッキングテンプレートは、より高いレベルのすべての値を上書きします。 例えば、アカウント設定とキーワード設定の両方に値が含まれている場合、キーワード値が適用されます。
>* 広告、サイトリンク、またはキーワードレベルでトラッキングテンプレートを更新すると、関連する広告がレビュー用に再送信されます。 承認のために広告を再送信することなく、アカウントレベル、キャンペーンレベル、広告グループレベルでトラッキングテンプレートを更新できます。

## [!UICONTROL Set up Adobe Analytics] タブ {#adobe-analytics}

これらの設定は、[[!DNL Adobe Analytics for Advertising] 統合](/help/integrations/analytics/overview.md)を持つ広告主が使用できます。

**[!UICONTROL Adobe Analytics Report Suite]:** （オプション） Search, Social, &amp; Commerceがアドネットワークから収集したデータを送信する1つ以上のAnalytics レポートスイート （アカウントのエンティティ分類とクリックデータを含む）。 この機能は、サポートされている広告ネットワークでのみ使用できます。<!-- What are the repercussions of changing the suites? Timing of updated data? -->

[!DNL ChatGPT Ads] アカウントの場合、キャンペーンデータを受信するレポートスイートを選択し、[[!UICONTROL Enter Account Details] タブ &#x200B;](#account-details)で&#x200B;**[!UICONTROL Enable Tracking]**&#x200B;をオンにします。

レポートスイートにデータを表示するには、（a）アカウントにサーバーサイド AMO ID機能を設定するか、（b）広告主レベルの「[!UICONTROL Enable Advertising reporting in Analytics]」設定を有効にする必要があります。 さらに、広告主の[!DNL Analytics] アカウントは、Search、Social、およびCommerceからデータを受信するように設定する必要があります。 詳しくは、Adobe アカウントチームにお問い合わせください。

**[!UICONTROL Adobe Analytics Conversion Reporting]: [!UICONTROL Enable conversion reporting in Adobe Analytics]:** （[!DNL Meta Ads] アカウント；オプション）キャンペーン内のすべての広告に[AMO ID （s_kwcid） トラッキングパラメーター](/help/search-social-commerce/tracking/amo-id-tracking-parameter.md)を追加します。 このパラメーターを使用すると、Adobe Analyticsは、エンティティの分類とクリックデータとともに、指定されたレポートスイート内のMeta Ads キャンペーンにコンバージョンを関連付けることができます。

>[!MORELIKETHIS]
>
>* [広告ネットワークアカウントについて](../ad-network-account-about.md)
>* [&#x200B; マーチャント センターのアカウントの管理](/help/search-social-commerce/set-up/manager-account-manage.md)
>* [&#x200B; アカウント  [!DNL Google Ads] のs_kwcid トラッキングコードを更新します](/help/search-social-commerce/legacy-ui/campaign-management/accounts/update-amo-id-google.md)
