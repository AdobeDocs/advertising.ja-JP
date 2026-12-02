---
title: '[!DNL ChatGPT Ads] キャンペーン設定'
description: '[!DNL ChatGPT Ads] キャンペーンの設定を参照します。'
feature: Search Campaign Management
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
feature_v2:
  - id: aed5e38a-3e62-42fa-8d16-cd080729b2a0
    internal-label: Search, Social, & Commerce
subfeature_v2:
  - id: f3d33161-c519-436e-bbbd-730ba428736b
    internal-label: Campaign management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 260819c710e974348b01d83e22f8031bf0f5f27a
workflow-type: tm+mt
source-wordcount: '543'
ht-degree: 0%
---
# [!DNL ChatGPT Ads] キャンペーン設定

[!DNL ChatGPT]の&#x200B;*広告は、[!DNL OpenAI]*&#x200B;による試験的な機能です

## [!UICONTROL Basic Settings] タブ

*新しいキャンペーンのみ*

**[!UICONTROL Network]:**&#x200B;広告ネットワーク。

**[!UICONTROL Account]:**&#x200B;広告ネットワークアカウント。

**[!UICONTROL Campaign Type]:**&#x200B;広告を配置する場所：広告を[!DNL ChatGPT]に表示するオプションは&#x200B;*[!UICONTROL Standard]*&#x200B;のみです。

## [!UICONTROL Campaign Details] タブ

**[!UICONTROL Campaign Name]:** アカウント内で一意のキャンペーン名。

**[!UICONTROL Status]:** キャンペーンの表示ステータス：*アクティブ*&#x200B;または&#x200B;*一時停止*。 新規広告キャンペーンのデフォルトは&#x200B;*アクティブ*&#x200B;です。

**[!UICONTROL Objective]:** キャンペーン目標：*[!UICONTROL Reach]*、*[!UICONTROL Clicks]*、または&#x200B;*[!UICONTROL Conversions]*。 目標は、使用可能な[広告グループ入札オプション &#x200B;](/help/search-social-commerce/manage/ad-groups/ad-group-settings-chatgpt.md)を決定します。ターゲット CPC入札はクリックに対してサポートされ、ターゲット CPA入札はコンバージョンに対してサポートされます。 ターゲット CPCおよびターゲット CPA入札は、リーチキャンペーンでは使用できません。 キャンペーンを保存した後で目的を変更することはできません。

**[!UICONTROL Billing Event]:** （目標を持つキャンペーン [!UICONTROL Conversions]）請求の基準が&#x200B;*[!UICONTROL Impressions (CPM)]*&#x200B;か&#x200B;*[!UICONTROL Clicks (CPC)]*&#x200B;かのどちらかです。 新規キャンペーンのデフォルトは&#x200B;*[!UICONTROL Impressions (CPM)]*&#x200B;です。 目標によってキャンペーンの最適化対象が決まり、請求イベントによって請求方法が決まります。

**[!UICONTROL Conversion events]:** キャンペーンに関連付けるアカウントの既存のコンバージョンイベント：

* 目的&#x200B;*[!UICONTROL Conversions]*&#x200B;を持つ新しいキャンペーンの場合は、イベントを1つだけ選択します。 キャンペーンを保存した後でイベントを変更することはできません。

* 目的が&#x200B;*[!UICONTROL Clicks]*&#x200B;または&#x200B;*[!UICONTROL Reach]*&#x200B;のキャンペーンの場合は、オプションで複数のイベントを選択できます。

[&#x200B; コンバージョンイベント &#x200B;](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)を[!UICONTROL Goals] > [!UICONTROL Conversions] > [!UICONTROL ChatGPT Ads]から作成できます。 パフォーマンスを表示するには、[&#x200B; コンバージョン指標をキャンペーンビュー](/help/search-social-commerce/common-tasks/data-views/ad-hoc-settings/column-set-edit-sort-icon.md)に追加します。

**[!UICONTROL Location Targets]:** ターゲットとして含めるか、キャンペーンから除外するユーザーの地理的な場所をサポートしています。 デフォルトでは、サポートされているすべての場所がターゲットになっています。

* すべての場所をターゲットにするには、場所を選択しないでください。

* 場所とその子の場所を含めるには、隣接する円を1回クリックします。

* 場所とその子の場所を除外するには、隣接する円を2回クリックします。

* 場所をサブコンポーネント（地域、地域、都市など）に展開するには、場所名をクリックします。

* 場所を検索するには、入力フィールドに場所の最初の3文字を入力または貼り付けます。

**[!UICONTROL Platform Targets]:** （オプション）広告を実行できるデバイス プラットフォーム：*[!UICONTROL Android app]*、*[!UICONTROL Android web]*、*[!UICONTROL Desktop web]*、*[!UICONTROL iOS app]*、および&#x200B;*[!UICONTROL iOS web]*。 デフォルトでは、すべてのプラットフォームが選択されています。 ターゲティングを絞り込むには、ターゲットにしないプラットフォームを削除します。 少なくとも1つのプラットフォームをターゲットにする必要があります。

**[!UICONTROL Landing Page Suffix]:** （オプション）情報を追跡するためにランディングページ URLの末尾に追加するパラメーター。 例：`param1=value1&param2=value2`。

**[!UICONTROL Include audience]:** （オプション） ユーザーがキャンペーンで広告を表示する資格があるアカウントの既存の[&#x200B; カスタムオーディエンス &#x200B;](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create)。 準備が整い、少なくとも25,000人のユーザーが一致するオーディエンスのみが選択可能です。 オーディエンスサイズは、正確なカウントではなく範囲として表示されます。

**[!UICONTROL Exclude audience]:** （オプション）ユーザーがキャンペーンで広告を表示しないアカウントの既存の[&#x200B; カスタムオーディエンス &#x200B;](/help/search-social-commerce/targeting/audiences/audience-manage.md#audience-chatgpt-create)です。 準備ができているオーディエンスのみが選択可能です。 マッチングされたユーザーが25,000人未満の「準備完了」オーディエンスは、含めることができませんが除外できます。

処理中のオーディエンス、一致したユーザーがいないオーディエンス、処理に失敗したオーディエンスは、含めたり除外したりできません。

**[!UICONTROL Budget type]:** キャンペーン予算の種類：*[!UICONTROL Daily budget]*&#x200B;または&#x200B;*[!UICONTROL Campaign total budget]*。 キャンペーンを保存した後で予算タイプを変更することはできません。

**[!UICONTROL Budget]:** アカウントの通貨で、指定された予算タイプの予算。 1日当たりの予算は25件、キャンペーン総予算は100件までです。

<!-- **[!UICONTROL Start Date]:** -->

{{$include /help/_includes/start-date.md}}

<!-- **[!UICONTROL End Date]:** -->

{{$include /help/_includes/end-date.md}}

## [!UICONTROL Campaign Tracking] タブ

**[!UICONTROL Enable Tracking]:** キャンペーンの[!UICONTROL Search, Social, & Commerce Tracking]からランディングページ サフィックスベースのトラッキングを有効にするかどうかを指定します。 新しいキャンペーンでは、まずアカウントのトラッキング設定を使用します。 個々のキャンペーンの設定を変更できます。

キャンペーンデータを[!DNL Adobe Analytics]に送信するには、アカウント設定[&#128279;](/help/search-social-commerce/manage/accounts/api-accounts/api-account-manage.md#adobe-analytics)の「[!UICONTROL Set up Adobe Analytics]」タブでレポートスイートも選択します。

>[!MORELIKETHIS]
>
>* [&#x200B; キャンペーンの管理](campaign-manage.md)
>* [&#x200B; ピクセル  [!DNL ChatGPT Ads] を作成](/help/search-social-commerce/goals/conversions/conversion-pixel-chatgpt-create.md)
>* [&#x200B; コンバージョンイベントを作成 [!DNL ChatGPT Ads] します](/help/search-social-commerce/goals/conversions/conversion-event-chatgpt-create.md)
