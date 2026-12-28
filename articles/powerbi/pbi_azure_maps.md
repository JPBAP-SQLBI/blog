---
title: Power BI の Azure Maps ビジュアルについて
date: 2026-12-28 00:00:00
tags:
  - Power BI
  - Azure Maps
  - Bing Maps
  - Power BI Desktop
  - Power BI サービス
  - セキュリティ
---

こんにちは、Power BI サポート チームの中川です。

Power BI で「マップ」や「塗り分け地図」（Bing マップを使用するビジュアル）を使用していると、「このビジュアルの種類は間もなく廃止されます」といった、Azure Maps ビジュアルへの移行を促すメッセージが表示されることがあります。
一方で、Azure Maps ビジュアルには関連するテナント設定が複数あるため、「どの設定を有効にすればよいのか」「有効にするとセキュリティ面でどのような影響があるのか」といったお問い合わせを多くいただいております。

本ブログでは、Azure Maps ビジュアルの概要、テナント設定、セキュリティへの影響、Bing マップ ビジュアルからの移行時の注意点についてご紹介し、最後によくあるご質問を Q&A 形式でまとめてご案内いたします。

<!-- more -->

> **重要**
> 本記事は弊社公式ドキュメントの公開情報を元に構成しておりますが、本記事編集時点と実際の機能に相違がある場合がございます。
> 最新情報につきましては、参考情報として記載しておりますドキュメントをご確認ください。

**目次**

- [Azure Maps ビジュアルの概要](#azure-maps-overview)
- [Azure Maps ビジュアルのテナント設定](#tenant-settings)
- [セキュリティへの影響（送信されるデータと処理される場所）](#security-considerations)
- [Bing マップ ビジュアルから Azure Maps ビジュアルへの移行](#migration)
- [よくあるご質問](#faq)
- [おわりに](#conclusion)

---

<a id="azure-maps-overview"></a>

## Azure Maps ビジュアルの概要

### Azure Maps ビジュアルとは（Bing マップ ビジュアルとの関係）

Azure Maps ビジュアルは、地理データを地図上に表示する Power BI のビジュアルです。
Azure 上でホストされている Azure Maps のクラウド サービスに接続し、地図の画像（マップ タイル）や、住所などの場所の情報から変換した座標（緯度・経度）を取得して地図を描画します。

Power BI には、Azure Maps ビジュアルのほかに、「マップ」と「塗り分け地図」という、Bing マップを使用する従来のビジュアルもあります。
本記事では、この 2 種類をまとめて「Bing マップ ビジュアル」と呼びます。

Bing マップ ビジュアルは非推奨となる予定で、Azure Maps ビジュアルはその移行先として位置付けられています。
組織で Azure Maps ビジュアルが有効な場合、Bing マップ ビジュアルを含むレポートを開くと、アップグレードを促すメッセージが表示されます。
なお、Bing マップ ビジュアルの廃止時期は、現時点では決定されていません。

<div align="center">
<img src="azure-maps-deprecation-banner.png" alt="Bing マップ ビジュアルに表示される廃止予定のメッセージと「マップのアップグレード」ボタン">
</div>

> [!NOTE]
> 参考情報：[Power BI で塗り分け地図を作成して使用する | Microsoft Learn](https://learn.microsoft.com/ja-jp/power-bi/visuals/power-bi-visualization-filled-maps-choropleths)

### 利用に必要なライセンスと Power BI Desktop のバージョン

**ライセンス**

Power BI サービスでレポートを発行・共有・閲覧する際には、通常のライセンス要件が適用されます。
一方、Azure Maps ビジュアル自体に Power BI Pro または Premium ライセンスは必要ありません。


**Power BI Desktop のバージョン**

Azure Maps ビジュアルを使用するには、2025 年 5 月以降のバージョンが必要です。
それより前のバージョンでは、設定を有効にしていても「テナント スイッチが有効になっていません」と表示される場合があります。
その場合は、Power BI Desktop を最新バージョンに更新してください。

なお、Power BI Desktop は最新バージョンのみがサポート対象のため、通常は最新バージョンをご利用ください。

> [!NOTE]
> 参考情報：[Power BI Desktop の入手方法とサポート対象 | Microsoft Learn](https://learn.microsoft.com/ja-jp/power-bi/fundamentals/desktop-get-the-desktop)

### 利用できる環境と主な制限

サービスやアプリケーションごとの Azure Maps ビジュアルの利用可否は、次のとおりです。

| サービス／アプリケーション | 利用可否 |
| --- | :---: |
| Power BI Desktop | 〇 |
| Power BI サービス | 〇 |
| Power BI モバイル アプリ | 〇 |
| Web に公開 | 〇 |
| Power BI Embedded | 〇（※） |
| Power BI サービスの埋め込み | 〇 |
| エクスポート | × |
| サブスクリプション | × |

※ 顧客向けの埋め込み（Embed for your customers）で、レポート作成用の埋め込みトークン（Generate Embed Token for Create Report）を使用してレポートを作成するシナリオはサポートされていません。

> [!NOTE]
> 参考情報：[Azure Maps Power BI ビジュアルの注意点と制限事項 | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-get-started#considerations-and-limitations)

---

<a id="tenant-settings"></a>

## Azure Maps ビジュアルのテナント設定

Azure Maps ビジュアルを使用するには、[テナント設定] の [統合の設定] にて対象の設定項目の利用が許可されている必要があります。

<div align="center">
<img src="azure-maps-tenant-settings.png" alt="「統合の設定」に表示される Azure Maps ビジュアルの 3 つのテナント設定">
</div>

> [!NOTE]
> 参考情報：[テナント設定について | Microsoft Learn](https://learn.microsoft.com/ja-jp/fabric/admin/about-tenant-settings)

<a id="azure-maps-tenant-settings"></a>

### 設定項目とその役割

| No. | 設定名（管理ポータルの表示） | 有効にした場合の動作 |
| :---: | --- | --- |
| ① | ユーザーは Azure Maps 視覚エフェクトを使用できます | 組織内のユーザーが、Azure Maps ビジュアルを使用するレポートを作成・表示できます。 |
| ② | Azure Maps に送信されたデータを、テナントの地理的リージョン、コンプライアンス境界、または国内クラウド インスタンスの外部で処理することが可能 | Azure Maps に送信されたデータを、テナントの地理的リージョンなどの外部で処理できます。Azure Maps のサービスがテナントの地域で提供されていない場合に必要な設定です。 |
| ③ | Azure Maps に送信されたデータは、Microsoft Online Services のサブプロセッサーで処理されます | 選択ツールなど、Microsoft Online Services のサブプロセッサー（Microsoft がサービスの提供を委託している事業者）が提供するマッピング機能を使用できます。 |

> [!NOTE]
> 参考情報：[統合管理者の設定（Azure Maps ビジュアル） | Microsoft Learn](https://learn.microsoft.com/ja-jp/fabric/admin/service-admin-portal-integration#users-can-use-the-azure-maps-visual)

<a id="required-tenant-settings"></a>

### 必要な設定の組み合わせ（どのような場合に何を有効にするか）

必要なテナント設定は、Power BI テナントの所在地と、選択ツールを使用するかどうかによって異なります。

| 利用したい内容 | ① | ② | ③ |
| --- | :---: | :---: | :---: |
| Azure Maps ビジュアルで地図を表示する（米国または EU のテナント） | 必要 | 不要 | 不要 |
| Azure Maps ビジュアルで地図を表示する（日本のテナント） | 必要 | **必要** | 不要 |
| Azure Maps ビジュアルで選択ツールを使用する | 必要 | 必要 | 必要 |

テナントの地域に Azure Maps ビジュアル用の処理先がない場合は、地域外での処理を許可する ② が必要です。
日本のテナントでは、ビジュアルの利用を許可する ① と、地域外での処理を許可する ② の両方を有効にしてください。

③ は選択ツールなどの一部の機能に必要です。③ を有効にするには ② も必要です。

> [!NOTE]
> 参考情報：[リージョンまたは境界外のデータを処理する | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-manage-access#process-data-outside-your-region-or-boundary)
>
> 参考情報：[Microsoft サブプロセッサーによるデータの処理を許可する | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-manage-access#allow-microsoft-subprocessors-to-process-data)

**テナントの所在地の確認方法**

Power BI サービスで [?]（ヘルプ）メニューを開き、[Power BI について] を選択します。
表示されるダイアログに、データが格納されている場所としてテナントの所在地が表示されます。

> [!NOTE]
> 参考情報：[テナントの場所の確認方法 | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-data-residency#tenant-location)

<a id="desktop-message-examples"></a>

### Power BI Desktop に表示されるメッセージの例

以下は、Power BI Desktop での表示例です。
テナント設定に関する例は、日本テナントの環境で確認した例となります。

#### サインインしていない場合

地図は表示されません。

> Azure Maps ビジュアルを表示するには、サインインしてください。

<div align="center">
<img src="azure-maps-desktop-signed-out.png" alt="未サインインのため、Azure Maps ビジュアルにサインインを求めるメッセージが表示された画面">
</div>

#### ① が無効の場合

①〜③ をすべて無効にした例では、地図は表示されません。

> お客様の組織では、Azure Maps の視覚エフェクトが有効になっていません。これを解決するには、テナント管理者にお問い合わせください。

<div align="center">
<img src="azure-maps-desktop-all-settings-disabled.png" alt="①〜③がすべて無効で、組織で Azure Maps ビジュアルが有効になっていないことを示す画面">
</div>

#### ① が有効で、② が無効の場合

日本のテナントでは地図は表示されず、地域外でのデータ処理を許可する設定（②）を有効にするよう案内されます。

> お客様のリージョンでAzure Mapsビジュアルを使用するには、管理者に連絡してテナント スイッチを有効にしてください: "Azure Mapsに送信されたデータは、テナントの地理的地域、コンプライアンス境界、または国内クラウド インスタンスの外部で処理できます。"

<div align="center">
<img src="azure-maps-desktop-cross-region-disabled.png" alt="①が有効で②が無効のとき、②を有効にするよう案内が表示された画面">
</div>

#### ③ が無効の場合（選択ツール）

[マップの設定] > [コントロール] の [選択項目] がグレーアウトします。

> Azure Mapsビジュアルの選択コントロールが非アクティブ化されました。 管理者に問い合わせて、管理ポータルで "Azure Mapsに送信されたデータを Microsoft Online Services サブプロセッサが処理できる" テナント スイッチを有効にしてください。

<div align="center">
<img src="azure-maps-desktop-selection-disabled.png" alt="③が無効で「選択項目」がグレーアウトし、③を有効にするよう案内が表示された画面">
</div>

### 名前の似ているテナント設定との違い

管理ポータルのテナント設定で「Azure Maps」を検索すると、下の画像にある [Azure Maps サービス] も表示されます。
名前は似ていますが、こちらは Fabric のマップ アイテムなどで使う設定です。
Power BI レポートで Azure Maps ビジュアルを使う場合は、[統合の設定] をご確認ください。

<div align="center">
<img src="fabric-azure-maps-service-settings.png" alt="Fabric の「Azure Maps サービス」セクションに表示されるテナント設定">
</div>

> [!NOTE]
> 参考情報：[Azure Maps サービスの設定 | Microsoft Learn](https://learn.microsoft.com/ja-jp/fabric/admin/map-settings)

---

<a id="security-considerations"></a>

## セキュリティへの影響（送信されるデータと処理される場所）

本章では、Azure Maps ビジュアルを利用するときに送信されるデータと、その処理場所や取り扱いを整理します。
有効にするかどうかは、各組織のセキュリティ ポリシーや社内規程に照らしてご判断ください。

<a id="setting-effects"></a>

### データの処理先

Azure Maps ビジュアルからの要求の送信先は、Power BI テナントの所在地をもとに決まります。Power BI Premium 容量や Microsoft Fabric 容量のリージョンは、この判定には使用されません。

テナントの所在地が日本の場合、地域外での処理を許可する ② を有効にすると、要求は米国または EU の Azure Maps エンドポイントに送信されます。

> [!NOTE]
> 参考情報：[リージョンまたは境界外のデータを処理する | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-manage-access#process-data-outside-your-region-or-boundary)
>
> 参考情報：[Azure Maps Power BI ビジュアルのデータ所在地 | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-data-residency)

<a id="data-sent-to-azure-maps"></a>

### Azure Maps に送信されるデータ

ビジュアルが送信するデータと、収集される場合があるテレメトリは次のとおりです。

- **地図が表示されている範囲の情報**：地図の描画に必要な画像（マップ タイル）を取得するために送信されます。
- **[場所] に設定したデータ**：住所や地名などを地図上の座標に変換する（ジオコーディング）ために送信される場合があります。
- **テレメトリ データ**：Power BI のテレメトリ オプションが有効な場合、ビジュアルの正常性に関するデータ（クラッシュ レポートなど）が収集される場合があります。

上記の用途を除き、背景地図の上に表示するレポートのデータは Azure Maps のサーバーに送信されません。このデータはクライアント側で描画されます。

> [!NOTE]
> 参考情報：[Azure に送信される内容 | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-get-started#what-is-sent-to-azure)

**[場所] に設定するデータと個人情報**

Azure Maps とサブプロセッサーは個人を特定できる情報 (PII) を処理せず、送信されるデータにユーザー ID やレポート閲覧者の情報は含まれません。

ただし、[場所] に設定した住所や地名は、ジオコーディングのために Azure Maps に送信される場合があります。個人の住所など、外部への送信が制限されている値は、[場所] に設定する前に社内規程に照らして送信の可否をご確認ください。

[緯度] と [経度] だけで通常のマーカーを表示する場合、各地点の座標値は Azure Maps に送信されません。ただし、背景地図の画像（マップ タイル）を取得するため、地図の表示範囲の情報は送信されます。

<div align="center">
<img src="azure-maps-pii-note.png" alt="Microsoft Learn に掲載されている Azure Maps とサブプロセッサーの PII に関する注記">
</div>

> [!NOTE]
> 参考情報：[Microsoft サブプロセッサーによるデータの処理を許可する（PII に関する注記） | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-manage-access#allow-microsoft-subprocessors-to-process-data)
>
> 参考情報：[Azure Maps Power BI ビジュアルを始めよう（冒頭の PII と診断ログに関する注記） | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-get-started)

### データの一時保存と委託先での取り扱い

Microsoft は、住所や地名を緯度・経度に変換するなどの機能を提供するため、必要なデータを一時的に保存・処理します。

サブプロセッサーと共有するのは、Azure Maps サービスの提供に必要なデータだけです。
サブプロセッサーは、Microsoft から委託されたサービスを提供する目的でのみ、そのデータにアクセスでき、それ以外の目的での使用は禁止されています。

> [!NOTE]
> 参考情報：[組織内で Azure Maps Power BI のビジュアルを管理する | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-manage-access)
>
> 参考情報：[Microsoft のデータ アクセス管理](https://www.microsoft.com/ja-jp/trust-center/privacy/data-access)
>
> 参考情報：[Microsoft Azure の法的情報（データの取り扱いに関する契約上の条件）](https://azure.microsoft.com/ja-jp/support/legal/)

<a id="maps-subprocessors"></a>

### 選択ツールとサブプロセッサーによる処理

選択ツールは、Azure Maps ビジュアルの [ビジュアルの書式設定] > [マップの設定] > [コントロール] で [選択項目] を有効にすると地図上に追加されるボタンです。
円、四角形、多角形（なげなわ）、移動時間（距離）などの範囲を指定して、地図上のデータを選択できます。

<div align="center">
<img src="azure-maps-selection-tool.png" alt="「選択項目」の設定と、Azure Maps の地図上に表示された選択ツール">
</div>

選択ツールは TomTom のデータを利用し、ユーザー データが利用者の地理的境界内にとどまるとは限りません。
そのため、利用する場合は、地域外での処理が社内規程に沿うかを確認したうえで、[テナント設定](#required-tenant-settings) で地域外での処理（②）とサブプロセッサーによる処理（③）を許可する必要があります。

③ の対象機能でサブプロセッサーと共有されるデータは、米国や、Microsoft またはそのサブプロセッサーが事業を行う他の国で保存・処理される場合があります。

<div align="center">
<img src="azure-maps-tomtom-note.png" alt="Microsoft Learn の「重要」欄に記載された、選択ツールと TomTom に関する注記">
</div>

> [!NOTE]
> 参考情報：[Azure に送信される内容（選択ツールに関する「重要」） | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-get-started#what-is-sent-to-azure)
>
> 参考情報：[Microsoft サブプロセッサーによるデータの処理を許可する | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-manage-access#allow-microsoft-subprocessors-to-process-data)

---

<a id="migration"></a>

## Bing マップ ビジュアルから Azure Maps ビジュアルへの移行

Bing マップ ビジュアルを含むレポートを開くと、「このビジュアルの種類は間もなく廃止されます」といったメッセージや、「Bing マップ ビジュアルは廃止されます」というダイアログが表示されることがあります。

Bing マップ ビジュアルは非推奨となる予定です。今後の廃止に備え、Azure Maps ビジュアルを利用できる環境では、早めの移行をご検討ください。
廃止時期は未定で、既存のレポートに含まれる Bing マップ ビジュアルは引き続き使用できます。

移行の案内が表示されても、Azure Maps ビジュアルの利用に必要な設定がすべて有効とは限らないため、移行前に、[必要なテナント設定](#required-tenant-settings) が有効かどうかを管理者にご確認ください。
テナントの所在地が日本の場合は、① と ② の両方が必要です。

> [!NOTE]
> 参考情報：[マップ ビジュアルと塗りつぶしマップ ビジュアルを Azure Maps ビジュアルに変換する | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-conversion)

<div align="center">
<img src="azure-maps-upgrade-dialog.png" alt="Power BI Desktop に表示された「Bing マップ ビジュアルは廃止されます」ダイアログと「Azure Maps にアップグレード」ボタン">
</div>

---

<a id="faq"></a>

## よくあるご質問

### 廃止時期・費用などに関するご質問

#### <font color="HotPink">Q1. Bing マップ ビジュアルはいつ廃止されますか？</font>

A. Power BI の Bing マップ ビジュアルは非推奨となる予定ですが、廃止のタイムラインは現時点で決定されていません。

なお、Power BI の Bing マップ ビジュアルの廃止日として案内されたものではありませんが、開発者向けの地図サービスである Bing Maps for Enterprise は、Enterprise アカウントのお客様向けに 2028 年 6 月 30 日まで提供されると案内されています。
Power BI のページ分割されたレポートのマップは、この発表を受けて、すでに Bing マップから Azure Maps に移行されています。

廃止時期の決定を待たずに、早めに Azure Maps ビジュアルへの移行をご検討ください。

> [!NOTE]
> 参考情報：[Bing マップ ビジュアルの非推奨予定と Azure Maps への移行 | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-conversion)
>
> 参考情報：[Bing Maps REST Services（Enterprise アカウントの提供期限、英語） | Microsoft Learn](https://learn.microsoft.com/en-us/bingmaps/rest-services/)
>
> 参考情報：[Power BI のページ分割されたレポートのマップ | Microsoft Learn](https://learn.microsoft.com/ja-jp/power-bi/paginated-reports/report-builder/maps-report-builder)

#### <font color="HotPink">Q2. 移行しない場合、既存のレポートはどうなりますか？</font>

A. 現時点では、レポートに既に含まれている Bing マップ ビジュアルは引き続き使用できます。
一方、今後のリリースでは、従来のマップ ビジュアルを非推奨とし、既存のレポートを Azure Maps に移行する計画が案内されています。具体的な時期や適用条件は示されていませんが、早めに [必要なテナント設定](#required-tenant-settings) を確認し、移行をご検討ください。

> [!NOTE]
> 参考情報：[マップ ビジュアルと塗りつぶしマップ ビジュアルを Azure Maps ビジュアルに変換する | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-conversion)
>
> 参考情報：[統合管理者の設定（マップと塗りつぶされたマップビジュアル） | Microsoft Learn](https://learn.microsoft.com/ja-jp/fabric/admin/service-admin-portal-integration#map-and-filled-map-visuals)

#### <font color="HotPink">Q3. Azure Maps ビジュアルの利用に費用はかかりますか？</font>

A. 一般的な Power BI のライセンス等の費用とは別に、Azure Maps ビジュアルの利用に追加の利用料がかかることはありません。


#### <font color="HotPink">Q4. Azure Maps ビジュアルを有効にできない場合、ほかに使える地図ビジュアルはありますか？</font>

A. 用途によっては、図形マップ（Shape Map）ビジュアルをご検討ください。
図形マップは、TopoJSON 形式または GeoJSON 形式の地図ファイルをもとに、地域ごとに色分けして表示するビジュアルです。
組み込みの地図には日本が含まれていないため、日本の地域を表示する場合は、独自の地図ファイルをアップロードするか、URL で指定します。

> [!NOTE]
> 参考情報：[Power BI で図形マップの視覚エフェクトを作成する | Microsoft Learn](https://learn.microsoft.com/ja-jp/power-bi/visuals/power-bi-shape-map)

また、Esri 社が提供する ArcGIS for Power BI もございます。
利用するには、テナント設定「ArcGIS Maps for Power BI を使用する」を有効にします。Esri 社の使用条件とプライバシー ポリシーが適用されます。

データの取り扱いはビジュアルごとに異なりますので、各ビジュアルの公開情報をご確認ください。

> [!NOTE]
> 参考情報：[Power BI に ArcGIS Maps を使用する | Microsoft Learn](https://learn.microsoft.com/ja-jp/fabric/admin/service-admin-portal-integration#use-arcgis-maps-for-power-bi)
>
> 参考情報：[Power BI で ArcGIS マップを作成する（ユーザーの同意） | Microsoft Learn](https://learn.microsoft.com/ja-jp/power-bi/visuals/power-bi-visualizations-arcgis#user-consent)

#### <font color="HotPink">Q5. 組織内の Azure Maps ビジュアルの利用状況を確認できますか？</font>

A. 地図ビジュアルの種類ごとに、どのレポートやユーザーが使用しているかを一覧で確認する機能は、用意されておりません。
レポートの閲覧などの操作はアクティビティ ログで確認できますが、レポート内でどのビジュアルが使用されたかまでは記録されません。

なお、テナント設定の変更履歴は、アクティビティ ログ（操作名「UpdatedAdminFeatureSwitch」）で確認でき、次の `ItemName` で記録されます。

| 設定 | `ItemName` |
| --- | --- |
| ① Azure Maps ビジュアルの利用 | `AzureMaps` |
| ② 地域外でのデータ処理の許可 | `AzureMapsCrossRegionDataProcessing` |
| ③ サブプロセッサーによる処理の許可 | `AzureMapsThirdPartyDataProcessing` |

複数の設定を一括で変更した場合は、`ItemName` と `SwitchState`（有効・無効）が、それぞれセミコロン（`;`）区切りで同じ順序で記録される場合があります。設定ごとに履歴を確認する際は、`ItemName` をセミコロンで分割してから、表の値と照合してください。

> [!NOTE]
> 参考情報：[アクティビティ ログの操作一覧 | Microsoft Learn](https://learn.microsoft.com/ja-jp/fabric/admin/operation-list)

### 地図の表示に関するご質問

<a id="map-display-troubleshooting"></a>

#### <font color="HotPink">Q6. Azure Maps ビジュアルに地図が表示されません</font>

A. 次の順にご確認ください。
Power BI Desktop をご利用の場合は、[メッセージの表示例](#desktop-message-examples) もご参照ください。

1. **テナント設定**：[統合の設定] で [必要な設定](#required-tenant-settings) が有効になっているかをご確認ください。
   日本のテナントでは ① と ② が必要です。[Azure Maps サービス] の設定だけでは使用できません。
2. **設定の反映**：テナント設定の変更がすべてのユーザーに反映されるまで、最大で 15 分かかる場合があります。
   Power BI Desktop をご利用の場合は、反映を待ってから再起動してください。
3. **Power BI Desktop のバージョン**：2025 年 5 月以降のバージョンかをご確認ください。
4. **ネットワーク**：[Azure Maps にアクセスできないときの確認方法](#maps-access-error) をもとに、ファイアウォールやプロキシによる通信制限をご確認ください。
5. **一部の地点だけが表示されない、または位置がずれる場合**：[住所・地名の指定方法](#address-geocoding) や、[データ ポイント数の上限](#map-data-point-limit) をご確認ください。
6. **地図が急に表示されなくなった場合**：[サービスの状態](#maps-service-health) をご確認ください。

> [!NOTE]
> 参考情報：[テナント設定について（設定の反映にかかる時間） | Microsoft Learn](https://learn.microsoft.com/ja-jp/fabric/admin/about-tenant-settings)

地図は表示されるものの、選択ツールだけが使用できない場合は、③ と、その前提となる ② が有効かをご確認ください。

<a id="maps-access-error"></a>

#### <font color="HotPink">Q7. 「必要なリソースの読み込み不可。Azure Maps にアクセスできません。」と表示されます</font>

A. このメッセージは、Azure Maps にアクセスできない場合に表示されます。
メッセージ内でも、インターネット接続の問題、ネットワーク ファイアウォールの設定、Azure Maps を利用できない国や地域にいることが、原因の例として挙げられます。
次の点をご確認ください。

- ファイアウォールやプロキシで、Azure Maps ビジュアルの通信先へのアクセスが許可されているか
- Azure Maps を利用できない地域（中国など）からアクセスしていないか
- [サービス側で一時的な問題](#maps-service-health) が発生していないか

> [!NOTE]
> 参考情報：[Azure Maps ビジュアルの通信先（「Azure に送信される内容」のヒント欄） | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-get-started#what-is-sent-to-azure)
>
> 参考情報：[Power BI ビジュアルの許可リスト | Microsoft Learn](https://learn.microsoft.com/ja-jp/fabric/security/power-bi-allow-list-urls#power-bi-visuals)

<a id="maps-service-health"></a>

#### <font color="HotPink">Q8. 急に地図が表示されなくなりました。障害でしょうか？</font>

A. サービス側で問題が発生している場合は、Microsoft Fabric のサポート ページの [Service Health]（サービスの状態）に情報が掲載されることがございます。
Power BI を含む Microsoft Fabric の既知の問題は、[Known Issues]（既知の問題）で確認できます。

> [!NOTE]
> 参考情報：[Microsoft Fabric のサポート ページ](https://support.fabric.microsoft.com/)
>
> 参考情報：[Microsoft Fabric の既知の問題](https://support.fabric.microsoft.com/known-issues/)

情報が掲載されていない場合や、事象が続く場合は、[地図が表示されないときの確認手順](#map-display-troubleshooting) をお試しのうえ、サポートへお問い合わせください。

<a id="address-geocoding"></a>

#### <font color="HotPink">Q9. 住所が実際とは異なる場所に表示されます</font>

A. 住所などの [場所] のデータを座標に変換する（ジオコーディング）精度は、国や地域によって異なります。
日本での対象は「市区町村レベル」と「注目ポイント」で、番地などの詳細な住所は正確に変換されない場合がございます。

> [!NOTE]
> 参考情報：[Azure Maps でのジオコーディングの対象範囲 | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/geocoding-coverage)

正確な位置に表示したい場合は、次の方法をご検討ください。

- **緯度・経度を使用する**：緯度・経度のデータを用意して [緯度] と [経度] に設定します。
- **ジオコーディング カルチャを [JA] にする**：[書式] ペインの [マップの設定] > [コントロール] にある [ジオコーディング カルチャ] を [JA] に設定すると、日本の住所体系（都道府県などの大きな単位から順に記載する形式）が参照されます。
- **[場所] に設定するフィールドの名前とデータ カテゴリを確認する**：日本語のフィールド名が「Address」（住所）として扱われ、値が完全な住所でない場合は、次の回避策をご検討ください。
  - フィールド名を「住所」に相当する名前以外に変更し、データ カテゴリは [分類しない] のままにする
  - フィールド名を維持する場合は完全な住所を使用し、データ カテゴリを [住所] または [分類しない] に設定する

> [!NOTE]
> 参考情報：[Azure Maps Power BI ビジュアルのジオコーディング | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-geocode)

<a id="map-data-point-limit"></a>

#### <font color="HotPink">Q10. 表示できるデータ ポイント数に上限はありますか？</font>

A. Azure Maps ビジュアルでは、最大 30,000 のデータ ポイントがサポートされています。

> [!NOTE]
> 参考情報：[データ ポイント数に関する FAQ | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/azure-maps/power-bi-visual-get-started#considerations-and-limitations)


---

<a id="conclusion"></a>

## おわりに

この記事では、Azure Maps ビジュアルの概要、テナント設定、セキュリティへの影響、Bing マップ ビジュアルからの移行時の注意点と、よくあるご質問についてご説明しました。
Bing マップ ビジュアルの廃止時期は現時点で未定ですが、Azure Maps ビジュアルを利用するには、テナント設定の変更や社内での確認が必要になる場合がございます。
本記事を参考に、早めにご準備いただけますと幸いです。

以上、本ブログが少しでも皆様のお役に立てますと幸いでございます。

**アンケートご協力のお願い**

Japan CSS Support Power BI Blog では、作成する記事やブログの品質向上を目的に、匿名回答でのアンケートを実施しております。
ユーザー様のご意見・ご要望を参考に今後もお役に立てるブログを目指してまいりますので、ぜひご協力いただけますと幸いでございます。
※ 所要時間は 1 分程度となります。

[【ご協力のお願い】Microsoft Japan CSS Power BI Blog ご利用に関するアンケート](https://jpbap-sqlbi.github.io/blog/powerbi/pbi_blogsurvey2022/)

*※本情報の内容（添付文書、リンク先などを含む）は、作成日時点でのものであり、予告なく変更される場合があります。*
