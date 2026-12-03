---
title: '[!DNL Google Ads]と[!DNL Microsoft Advertising]のオーディエンス除外の管理'
description: Google広告の除外を削除する方法など、Google AdsとMicrosoft Advertisingのオーディエンスの除外について説明します。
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
source-wordcount: '456'
ht-degree: 0%
---
# [!DNL Google Ads]と[!DNL Microsoft Advertising]のオーディエンス除外の管理

*[!DNL Google Ads]および[!DNL Microsoft Advertising] アカウントのみ*

>[!NOTE]
>
>このページの手順は[!DNL ChatGPT Ads]には適用されません。 [!DNL ChatGPT Ads] キャンペーンからカスタムオーディエンスを除外するには、[!UICONTROL Exclusions] ビューではなく、[&#x200B; キャンペーン設定](/help/search-social-commerce/manage/campaigns/campaign-settings-chatgpt.md)の「[!UICONTROL Exclude audience]」設定でカスタムオーディエンスを選択します。

オーディエンスの除外は、キャンペーンまたは広告グループ内の広告が、特定の[&#x200B; オーディエンス &#x200B;](audience-manage.md)のユーザーに表示されるのを防ぎます。

このビューでは、既存のオーディエンス除外を編集することはできません。

[!DNL Google Ads] アカウントの場合、任意のオーディエンスタイプを除外できます。 [!DNL Microsoft Advertising] アカウントの場合、動的リマーケティングオーディエンスのみを除外できます。

>[!NOTE]
>
>除外は常に[&#x200B; オーディエンスターゲット &#x200B;](audience-targets-manage.md)を上書きします。

## [!UICONTROL Exclusions] ビューについて {#audience-exclusions-view-about}

[!UICONTROL Targeting] > [!UICONTROL Audiences] > [!UICONTROL Exclusions] ビューには、選択した広告主のフィルタリングされたビューのオーディエンス除外が一覧表示されます。

データを表示するには、[!UICONTROL View Audiences]権限が必要です。 除外の作成、行の選択、サポートされている除外の削除を行うには、[!UICONTROL Edit Audience Exclusions]権限が必要です。

### 使用可能なアクション

* [オーディエンス除外の設定](#audience-exclusions-create)

* [オーディエンス除外の削除](#audience-exclusions-delete)

* [選択した行のすべてのデータをクリップボードにコピー](#copy-to-clipboard)

## オーディエンス除外の設定 {#audience-exclusions-create}

除外を作成するには、[!UICONTROL Edit Audience Exclusions]権限が必要です。

1. メインメニューで、**[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;をクリックし、**[!UICONTROL Exclusions]** タブをクリックします。

1. **[!UICONTROL Create Exclusion]**&#x200B;をクリックします。

1. **[!UICONTROL Basic Settings]**&#x200B;で、広告ネットワークとアカウントを選択します。

1. アカウントから1人以上のオーディエンスをSelectします。 リストを検索できます。

   [!DNL Google Ads]人の顧客マッチオーディエンスは、検索およびショッピングキャンペーンでのみ使用できます。

1. オーディエンスを除外するキャンペーンまたは広告グループを少なくとも1つSelectします。

   * キャンペーンを選択するには、**[!UICONTROL Campaigns]**&#x200B;列の横にある選択円をクリックします。

   * 個々の広告グループを選択するには、キャンペーンの横にある矢印をクリックして&#x200B;**[!UICONTROL Adgroups]**&#x200B;列を表示し、該当する各広告グループの横にある選択円をクリックします。

   * 特定のキャンペーンまたは広告グループを検索するには、該当する列見出しのフィルターアイコンをクリックし、検索テキストを入力します。

   選択内容は、**[!UICONTROL Selection]**&#x200B;領域の&#x200B;**[!UICONTROL Excluded]**&#x200B;の下に表示されます。 キャンペーンとその広告グループを個別に選択できます。

1. **[!UICONTROL Review and Save]**&#x200B;をクリックします。

1. 選択内容を確認します。 変更を加えるには、該当するセクションの&#x200B;**[!UICONTROL Edit]**&#x200B;をクリックします。

1. **[!UICONTROL Create]**&#x200B;をクリックします。

## オーディエンス除外の削除 {#audience-exclusions-delete}

*[!DNL Google Ads]件の除外のみ*

1つ以上の[!DNL Google Ads]個のオーディエンス除外を削除できます。 このビューでは、[!DNL Microsoft Advertising]件の除外の削除はサポートされていません。

1. メインメニューで、**[!UICONTROL Targeting]>[!UICONTROL Audiences]**&#x200B;をクリックし、**[!UICONTROL Exclusions]** タブをクリックします。

1. （オプション）特定のオーディエンス除外を含めるようにリストをフィルタリングします。

1. 削除する各[!DNL Google Ads]除外項目の横にあるチェックボックスをSelectします。 選択範囲に別の広告ネットワークからの除外を含めないでください。

   複数行を選択する際のヒントについては、「[Select複数行](/help/search-social-commerce/common-tasks/navigation-editing-selection/multiple-rows-select.md)」を参照してください。

1. 一括操作ツールバーで、**[!UICONTROL Delete]**&#x200B;をクリックします。

1. 確認メッセージで、**[!UICONTROL Confirm]**&#x200B;をクリックします。

## 選択した行のすべてのデータをクリップボードにコピー {#copy-to-clipboard}

ビューに表示されるフィルターと列に従って、選択した行に表示される情報をコピーします。 情報はタブ区切り値（TSV）として保存されます。

1. データをコピーする各行の横にあるチェックボックスをSelectします。

1. 一括操作ツールバーで、**[!UICONTROL Copy]**&#x200B;をクリックします。

>[!MORELIKETHIS]
>
>* [&#x200B; オーディエンスの管理](audience-manage.md)
>* [および [!DNL Microsoft Advertising]](audience-targets-manage.md)のオーディエンスターゲットを管理 [!DNL Google Ads] 
