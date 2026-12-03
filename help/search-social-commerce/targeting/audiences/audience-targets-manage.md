---
title: '[!DNL Google Ads]と[!DNL Microsoft Advertising]のオーディエンス目標を管理'
description: Google AdsおよびMicrosoft Advertisingのオーディエンスのターゲットと入札調整を管理する方法について説明します。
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
source-git-commit: cab5e6126ed2f5a2a5a5e2c67a56f54f98363129
workflow-type: tm+mt
source-wordcount: '775'
ht-degree: 0%
---
# [!DNL Google Ads]と[!DNL Microsoft Advertising]のオーディエンス目標を管理

*[!DNL Google Ads]および[!DNL Microsoft Advertising] アカウントのみ*

>[!NOTE]
>
>このページの手順は[!DNL ChatGPT Ads]には適用されません。 [!DNL ChatGPT Ads] キャンペーンのカスタムオーディエンスをターゲットにするには、[!UICONTROL Targets] ビューではなく、[&#x200B; キャンペーン設定](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)の「[!UICONTROL Include audience]」設定で選択します。

[!DNL Google Ads]件のキャンペーンと広告グループ、および[!DNL Microsoft Advertising]件の広告グループは、同じ広告ネットワークから特定の[&#x200B; オーディエンス &#x200B;](audience-manage.md)をターゲットにできます。 広告ネットワークは、ターゲティングできるオーディエンスの規模を決定します。

オーディエンスターゲットは、既存のオーディエンスをキャンペーンまたは広告グループに関連付けます。 既存のターゲットの入札調整とステータスを編集できます。

>[!NOTE]
>
>[&#x200B; オーディエンスの除外](audience-exclusions.md)は、常にターゲットを上書きします。

## [!UICONTROL Targets] ビューについて {#audience-targets-view-about}

[!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Targets] ビューには、選択した広告主のフィルター処理されたビュー内のオーディエンスターゲットが一覧表示されます。

データを表示するには、[!UICONTROL View Audiences]権限が必要です。 ターゲットの作成、編集、ステータスの変更および削除には、[!UICONTROL Edit Audience Targets]権限が必要です。

### 使用可能なアクション

* [オーディエンスターゲティングの設定](#audience-targets-create)

* [オーディエンスターゲットの入札調整とステータスの編集](#audience-targets-edit)

* [オーディエンスターゲットのステータスの変更または削除](#audience-targets-status)

* [選択した行のすべてのデータをクリップボードにコピー](#copy-to-clipboard)

## オーディエンスターゲティングの設定 {#audience-targets-create}

ターゲットを作成するには、[!UICONTROL Edit Audience Targets]権限が必要です。

1. メインメニューで、**[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;をクリックし、**[!UICONTROL Targets]** タブをクリックします。

1. **[!UICONTROL Create Target]**&#x200B;をクリックします。

1. **[!UICONTROL Basic Settings]**&#x200B;で、広告ネットワークとアカウントを選択します。

1. アカウントから1人以上のオーディエンスをSelectします。 リストを検索できます。

   [!DNL Google Ads]人の顧客マッチオーディエンスは、検索およびショッピングキャンペーンでのみ使用できます。

1. ターゲットにする1つ以上のキャンペーンまたは広告グループをSelectします。

   * キャンペーンを選択するには、**[!UICONTROL Campaigns]**&#x200B;列の横にある選択円をクリックします。

   * 個々の広告グループを選択するには、キャンペーンの横にある矢印をクリックして&#x200B;**[!UICONTROL Adgroups]**&#x200B;列を表示し、該当する各広告グループの横にある選択円をクリックします。

   * 特定のキャンペーンまたは広告グループを検索するには、該当する列見出しのフィルターアイコンをクリックし、検索テキストを入力します。

   選択内容は、**[!UICONTROL Selection]**&#x200B;領域の&#x200B;**[!UICONTROL Included]**&#x200B;の下に表示されます。 キャンペーンとその広告グループを個別に選択できます。

1. **[!UICONTROL Review and Save]**&#x200B;をクリックします。

1. 選択内容を確認します。 変更を加えるには、該当するセクションの&#x200B;**[!UICONTROL Edit]**&#x200B;をクリックします。

1. **[!UICONTROL Create]**&#x200B;をクリックします。

ターゲットの作成後に入札調整をオプションで設定するには、[&#x200B; ターゲットを編集](#audience-targets-edit)します。

## オーディエンスターゲットの入札調整とステータスの編集 {#audience-targets-edit}

一度に1つ以上のオーディエンスターゲットを編集できます。 変更は、選択したすべてのターゲットに適用されます。

**[!UICONTROL Bid Adjustment]**&#x200B;列の値をクリックして、単一のターゲットの入札調整をデータテーブルで直接編集することもできます。

>[!NOTE]
>
>Search, Social, &amp; Commerceでは、親キャンペーンがCPC入札戦略を使用し、オーディエンスターゲットの入札調整値を自動最適化するように設定されたポートフォリオ内にある場合、入札修飾子が自動的に最適化されます。 [!DNL Microsoft Advertising]動的リマーケティングオーディエンスターゲットの入札修飾子が最適化されていません。

1. メインメニューで、**[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;をクリックし、**[!UICONTROL Targets]** タブをクリックします。

1. 編集する各ターゲットの横にあるチェックボックスをSelectします。

   複数行を選択する際のヒントについては、「[Select複数行](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)」を参照してください。

1. 一括操作ツールバーで、**[!UICONTROL Edit]**&#x200B;をクリックします。

1. [&#x200B; オーディエンスターゲット設定](#audience-targets-edit-settings)を編集します。

   既存の値を保持するには、フィールドを変更しないでください。

1. **[!UICONTROL Save]**&#x200B;をクリックします。

## オーディエンスターゲットのステータスの変更または削除 {#audience-targets-status}

アクティブなオーディエンスターゲットを一時停止して、そのターゲットの入札を無効にし、後でアクティブ化して入札を再開することができます。 アクティブまたは一時停止したターゲットを削除することもできます。

1. メインメニューで、**[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;をクリックし、**[!UICONTROL Targets]** タブをクリックします。

1. （オプション）特定のオーディエンスターゲットを含めるようにリストをフィルタリングします。

1. ステータスを変更する各ターゲットの横にあるチェックボックスをSelectします。

1. 一括操作ツールバーで、次のいずれかをクリックします。

   * 選択したターゲットをアクティブ化するには、**[!UICONTROL Activate]**&#x200B;してください。

   * 選択したターゲットを一時停止するには、**[!UICONTROL Pause]**&#x200B;してください。

   * 選択したターゲットを削除するには、**[!UICONTROL Delete]**&#x200B;してください。

1. 確認メッセージで、**[!UICONTROL Confirm]**&#x200B;をクリックします。

## 選択した行のすべてのデータをクリップボードにコピー {#copy-to-clipboard}

ビューに表示されるフィルターと列に従って、選択した行に表示される情報をコピーします。 情報はタブ区切り値（TSV）として保存されます。

1. データをコピーする各行の横にあるチェックボックスをSelectします。

1. 一括操作ツールバーで、**[!UICONTROL Copy]**&#x200B;をクリックします。

## オーディエンスターゲット設定 {#audience-targets-edit-settings}

*既存のオーディエンスターゲット*

**[!UICONTROL Bid Modifier]:** オーディエンス入札調整を変更する方法：

* *[!UICONTROL Set To]:*&#x200B;既存の入札調整を指定された割合に置き換えます。

* *[!UICONTROL Increase]:*&#x200B;既存の値を指定した割合だけ増やします。

* *[!UICONTROL Decrease]:*&#x200B;既存の値を指定した割合だけ減らします。

[!UICONTROL Increase]と[!UICONTROL Decrease]に対して、負でない値を入力します。

設定された値の場合、0%は入札を調整しません。 サポートされているその他の値の範囲は–90%から900%です。 例えば、キーワードレベルの入札が1 USDで、オーディエンスの入札調整が50%の場合、そのオーディエンスの入札は1.50 USDに増加します。

**[!UICONTROL Status]:** Select **[!UICONTROL Active]**&#x200B;を使用して入札を有効にするか、**[!UICONTROL Paused]**&#x200B;を使用してターゲットの入札を無効にします。

単一のターゲットを編集すると、現在のステータスが選択されます。 複数のターゲットを編集すると、最初にフィールドに&#x200B;**[!UICONTROL No change]**&#x200B;が表示されます。

**[!UICONTROL Project Name]:**&#x200B;編集ジョブのオプションの名前（**[!UICONTROL ADDITIONAL DETAILS]**&#x200B;で使用可能）。 名前は自動的に生成され、変更できます。

**[!UICONTROL Description]:**&#x200B;編集ジョブのオプションの説明（**[!UICONTROL ADDITIONAL DETAILS]**&#x200B;で使用可能）。

>[!MORELIKETHIS]
>
>* [&#x200B; オーディエンスの管理](audience-manage.md)
>* [および [!DNL Microsoft Advertising]](audience-exclusions.md)のオーディエンス除外の管理 [!DNL Google Ads] 
