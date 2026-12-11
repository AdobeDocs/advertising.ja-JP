---
title: Merchant Center アカウントの管理
description: Google Merchant CenterおよびMicrosoft Merchant Center アカウントのアカウント詳細を作成および管理する方法について説明します。
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: 76ac9ff6-5d89-5acb-bc0b-875761bb3320
    internal-label: Search Campaign Management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 88213dbad1b6f889b39a9e2bcdd5aa7b839df4e3
workflow-type: tm+mt
source-wordcount: '705'
ht-degree: 0%
---
# Merchant Center アカウントの管理

Search, Social, &amp; Commerceは、広告主の[!DNL Google Merchant Center]および[!DNL Microsoft Merchant Center]のアカウントの商品データを毎日ダウンロードして表示できます。 Search、Social、およびCommerceで商品データを直接操作するには、アカウントのアクセス資格情報を含み、アクセスが有効になっている対応するアカウントレコードを作成します。

加盟店センターのアカウントを表示するには、[!UICONTROL View Products]権限が必要です。 アカウントを作成、編集、または再認証するには、[!UICONTROL Edit Products]権限が必要です。

## 「[!UICONTROL Accounts]」タブについて {#account-view-about}

[!UICONTROL Library] > [!UICONTROL Products]では、[!UICONTROL Accounts] タブにマーチャント センターのアカウントが一覧表示されます。 このタブでは、アカウントの詳細を作成および編集できます。 「[!UICONTROL Products]」タブには、製品データが一覧表示されます。

### 使用可能なアクション

* [加盟店アカウント詳細の作成](#create-merchant-account)

* [加盟店アカウントの詳細を編集](#edit-merchant-account)

* [加盟店アカウントの再認証](#reauthenticate)

* [加盟店アカウントへのアクセスを有効または無効にする](#enable-disable-merchant-account)

## 加盟店アカウント詳細の作成 {#create-merchant-account}

加盟店アカウントの商品データを取得するには、対応するアカウントレコードを作成し、アカウントへのアクセスを有効にします。

>[!NOTE]
>
>加盟店ネットワークで実際のアカウントを作成するには、ネットワークのweb サイトに移動します。

1. メインメニューで、**[!UICONTROL Library]>[!UICONTROL Products]**&#x200B;をクリックし、**[!UICONTROL Accounts]** タブをクリックします。

1. **[!UICONTROL Create Account]**&#x200B;または&#x200B;**[!UICONTROL +]**&#x200B;をクリックします。

   表示されるボタンは、ブラウザーの幅によって異なります。

1. Select **[!UICONTROL Google Merchant Center]**&#x200B;または&#x200B;**[!UICONTROL Bing Merchant Center]** （[!DNL Microsoft Merchant Center]の場合）を開き、**[!UICONTROL Next]**&#x200B;をクリックします。

1. [!UICONTROL Authenticate] タブで、広告主の資格情報を使用してポップアップウィンドウでサインインを完了し、要求されたアカウントへのアクセス権を付与します。

   セットアップ画面は自動的に更新され、認証が成功すると[!UICONTROL Authentication Successful]と表示されます。 ログインウィンドウを再度開く必要がある場合は、**[!UICONTROL Open login again]**&#x200B;をクリックします。 ブラウザーがウィンドウをブロックする場合は、ブラウザーの設定を編集して、サイトのポップアップを許可します。

1. **[!UICONTROL Next]**&#x200B;をクリックします。

1. 「[!UICONTROL Create Account]」タブで、アカウント名とストア IDを含む[加盟店アカウント設定](#merchant-account-settings)を指定します。 商品データを取得するには、**[!UICONTROL EF Account Type]**&#x200B;を&#x200B;**[!UICONTROL Enabled]**&#x200B;に設定したままにします。

1. **[!UICONTROL Save]**&#x200B;をクリックします。

   商品データは、次の日次シンクの後に利用できます。

## 加盟店アカウントの詳細を編集 {#edit-merchant-account}

アカウント名を変更したり、アクセスを有効または無効にしたり、接続を更新したりするには、アカウントの詳細を編集します。 一度に編集できる加盟店アカウントは1つだけです。

>[!NOTE]
>
>加盟店ネットワークで実際のアカウントを編集するには、ネットワークのweb サイトに移動します。

1. メインメニューで、**[!UICONTROL Library]>[!UICONTROL Products]**&#x200B;をクリックし、**[!UICONTROL Accounts]** タブをクリックします。

1. 次のいずれかの方法でアカウントをSelectします。

   * アカウント名の横にあるチェックボックスをSelectし、一括操作ツールバーの「**[!UICONTROL Edit]**」をクリックします。

   * アカウント名の上にカーソルを置き、**[!UICONTROL ...]**&#x200B;をクリックしてから、**[!UICONTROL Edit]**&#x200B;をクリックします。

1. 「[!UICONTROL Account Details]」タブで、[加盟店アカウント設定](#merchant-account-settings)を編集します。

   既存のアカウントの商品ソース、ストア ID、タイムゾーンを変更することはできません。

1. **[!UICONTROL Save]**&#x200B;をクリックします。

## 加盟店アカウントの再認証 {#reauthenticate}

接続を更新したり、権限を更新したりするには、アカウントを再認証します。

1. [編集用の加盟店アカウント設定を開きます](#edit-merchant-account)。

1. 「[!UICONTROL Account Details]」タブの「[!UICONTROL Account Authentication]」で、「**[!UICONTROL Re authenticate]**」をクリックします。

1. ポップアップウィンドウでログインを完了し、リクエストされたアカウントにアクセス権を付与します。

   認証が成功すると、新しい資格情報が保存されます。

1. アカウント名または有効ステータスも変更した場合は、**[!UICONTROL Save]**&#x200B;をクリックして変更を保存します。

## 加盟店アカウントへのアクセスを有効または無効にする {#enable-disable-merchant-account}

加盟店アカウントを無効にすると、Search, Social, &amp; Commerceはアカウントにログインしないため、更新された商品データを取得できません。 アカウントが有効になっている間に収集されたデータは引き続き保存され、製品データを使用して作成された既存の広告は、フィードテンプレートとフィードデータの設定に従って更新、一時停止、または削除されません。 後でアカウントを有効にして、製品データの取得を再開できます。

1. [編集用の加盟店アカウント設定を開きます](#edit-merchant-account)。

1. [!UICONTROL Account Details] タブの[!UICONTROL Account Synchronization and Management]で、**[!UICONTROL Account Enabled]**&#x200B;をオンまたはオフにします。

1. **[!UICONTROL Save]**&#x200B;をクリックします。

## 加盟店アカウント設定 {#merchant-account-settings}

### [!UICONTROL Create Account] タブ

*新規アカウントのみ*

**[!UICONTROL Account Name]:** （必須） Search, Social, &amp; Commerce内のアカウントに表示される名前。

**[!UICONTROL Store ID]:** （必須） マーチャント センターのアカウントまたはストアのID。

**[!UICONTROL EF Account Type]:** Search、Social、およびCommerceがアカウントにアクセスするかどうか：

* *[!UICONTROL Enabled]* （デフォルト）:Search、Social、およびCommerceは、アカウントにログインして商品データを取得できます。

* *[!UICONTROL Disabled]:* Search, Social, &amp; Commerceがアカウントにログインせず、更新された商品データを取得しません。

**[!UICONTROL Time Zone]:** アカウントのタイムゾーン。 広告主のタイムゾーンは、一致するタイムゾーンが使用可能な場合、デフォルトで選択されます。 既存のアカウントの値は変更できません。

### [!UICONTROL Account Details] タブ

*既存アカウントのみ*

**[!UICONTROL Account Name]:** Search, Social, &amp; Commerce内のアカウントに表示される名前。

**[!UICONTROL Store ID]:** （読み取り専用）マーチャント センターのアカウントまたはストアのID。

**[!UICONTROL Time Zone]:** （読み取り専用） アカウントのタイムゾーン。

**[!UICONTROL Account Enabled]:**&#x200B;検索、ソーシャル、およびCommerceが商品データを取得するためにアカウントにアクセスするかどうか。

**[!UICONTROL Re authenticate]:**&#x200B;接続の更新または権限の更新に使用します。

>[!MORELIKETHIS]
>
>* [広告ネットワークアカウントについて](/help/search-social-commerce/manage/accounts/ad-network-account-about.md)
>* [&#x200B; ショッピング キャンペーン  [!DNL Google Ads] を実装](/help/search-social-commerce/manage/special-workflows/google-shopping-campaigns.md)
>* [&#x200B; ショッピング キャンペーン  [!DNL Microsoft Advertising] を実装](/help/search-social-commerce/manage/special-workflows/microsoft-shopping-campaigns.md)
