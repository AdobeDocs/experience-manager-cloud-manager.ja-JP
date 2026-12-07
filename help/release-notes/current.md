---
title: Cloud Manager 2026.12.0のリリースノート
description: Adobe Managed ServicesのCloud Manager 2026.12.0のリリースについて説明します。
feature: Release Information
exl-id: cc1dc94b-129d-4de7-8e57-8fc5dcba7d9f
TQID: 'https://experienceleague.adobe.com/4zfTpSYuFwrJZ-oeL1SObT14v2Rd--Z1hKn5JllHAro'
product_v2:
  - id: c68cd75e-5bca-4bc3-a60e-9e183f816441
    internal-label: Experience Manager Cloud Manager
  - id: fd1f54a9-f50c-467d-8956-cebbaf4f3eb8
    internal-label: Experience Manager
feature_v2:
  - id: ed762d86-a04b-452b-a08f-86359bb8ff27
    internal-label: Configuration and operations
subfeature_v2:
  - id: c21ccc2b-e0c8-4853-bf41-f12259ed93f8
    internal-label: Release information
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: f8852a4adcf4193b69455834e9bcc8ffb518993a
workflow-type: tm+mt
source-wordcount: '299'
ht-degree: 11%
---

# Adobe Managed ServicesのCloud Manager 2026.12.0のリリースノート {#release-notes}

<!-- add "hold: true" to metadata above to be able to commit/merge to Main WITHOUT Publishig -->

<!-- RELEASE WIKI  https://wiki.corp.adobe.com/display/DMSArchitecture/Cloud+Manager+2025.04.0+Release -->

Adobe Managed Servicesの[!UICONTROL Cloud Manager] 2026.12.0のリリースについて説明します。

[Adobe Experience Manager as a Cloud Service の最新のリリースノート](https://experienceleague.adobe.com/ja/docs/experience-manager-cloud-service/content/release-notes/home)も参照してください。

## リリース日 {#release-date}

[!UICONTROL Cloud Manager] 2026.12.0のリリース日は2026年12月3日木曜日です。
<!-- There are no significant new features or bug fixes in the May Cloud Manager release. -->

次回のリリース予定は2027年1月21日木曜日です。

<!-- SAVE FOR FUTURE POSSIBLE USE There are no significant new features or bug fixes in the May Cloud Manager release. -->

## 新機能 {#new-features}

今月のCloud Manager リリースには新機能はありません。


## Beta プログラム {#beta-program}

現時点で利用可能なベータプログラムの機会はありません。

<!--
To get exclusive access to upcoming features before their general release, participate in Cloud Manager's beta programs.

>[!IMPORTANT]
>
>Beta releases contain issues and are provided without warranty of any kind. Adobe has no obligation to maintain, correct, update, change, modify or otherwise support (through Adobe Support Services or otherwise) the beta releases. Customers use beta releases at their own risk. Do not rely on the correct functioning or performance of beta releases, or on any accompanying documentation or materials. Features and APIs in beta are subject to change without notice. Any use of the beta releases is entirely at the customer's own risk.

The following beta program opportunity is currently available:
-->

## バグ修正 {#bug-fixes}

* スケジュールされた実稼動デプロイメントを停止すると、エラーが返されました。 「スケジュール」ステップでの実稼動デプロイメントのキャンセルは、HTTP 500 エラーで失敗しました。これは、キャンセル コマンドが内部で誤って解釈されたためです。 スケジュールされた実稼動デプロイメントの停止が正しく機能するようになりました。 （CMGR-82228）
* パイプライン実行の詳細は、結果の最初のページを超えて開かれませんでした。 現在のページにないパイプラインの実行の詳細を開くと、リダイレクトが正しくなく、読み込みに失敗しました。 選択したパイプラインが読み込まれ、プログラムに含まれるパイプラインの数に関係なく、実行の詳細が確実に開くようになりました。 （CMGR-82574）
* 1 MBを超えるGit プッシュがGit プロキシを通じて失敗しました。 HTTP ヘッダーが正しくアップストリームに転送されなかったため、パックが約1 MBを超えたGit プッシュが失敗しました。 Cloud Manager Git プロキシを介して大きなプッシュが正常に完了しました。 （CMGR-82704）
* トークンの作成または名前変更時に、アクセストークン名エラーが表示されませんでした。 リポジトリーアクセストークンを作成または名前変更する際に、既に使用されている名前や予約済みの名前などのエラーがUIに表示されず、ユーザーはフィードバックを得られませんでした。 これらの検証メッセージが正しく表示されるようになりました。 （CMGR-81582）


<!-- There are no significant bug fixes in the December 2027 Cloud Manager release. -->

<!-- ## Known issues {#known-issues} -->


