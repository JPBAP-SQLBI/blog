---
title: Power BI および Microsoft Fabric における ODBC から ADBC ドライバーへの移行について
date: 2026-12-07 00:00:00
tags:
  - Power BI
  - Microsoft Fabric
  - Power Query
  - ADBC
  - ODBC
  - アナウンス
---

こんにちは、Power BI サポート チームの亀田です。

Power BI および Microsoft Fabric では、対象コネクタの組み込み ODBC ドライバーから、Apache Arrow Database Connectivity (以下 ADBC) ドライバーへの移行が進められています。[Power BI および Fabric での ODBC から ADBC ドライバーへの移行](https://learn.microsoft.com/ja-jp/power-query/transition-to-adbc) で案内されておりますとおり、2026 年 7 月よりテナント設定のロールアウトが開始されました。2026 年 10 月以降には既定値の段階的な有効化、さらに 2027 年第 1 四半期初めにはサービスからの ODBC ドライバー削除の開始が予定されています。

今回は、ODBC ドライバーから ADBC ドライバーへの移行の概要、影響を受けるコネクタと今後のスケジュール、および事前に確認・実施いただきたい移行方法や注意事項についてご案内いたします。

<!-- more -->

> [!IMPORTANT]
> 本記事は弊社公式ドキュメントの公開情報を元に構成しておりますが、
> 本記事編集時点と実際の機能に相違がある場合がございます。
> 最新情報につきましては、参考情報として記載しておりますドキュメントをご確認ください。

## 目次

* [概要](#概要)
* [対象となるコネクタと影響範囲](#対象となるコネクタと影響範囲)
* [移行スケジュール](#移行スケジュール)
* [ドライバーの選択ルールと移行方法](#ドライバーの選択ルールと移行方法)
  * [1. 接続ごとのオプトイン](#1-接続ごとのオプトイン)
  * [2. テナント設定](#2-テナント設定)
  * [3. ワークスペースのオーバーライド](#3-ワークスペースのオーバーライド)
* [推奨される移行の進め方と棚卸しツール](#推奨される移行の進め方と棚卸しツール)
  * [pq-adbc-advisor を使用したワークスペースの監査](#pq-adbc-advisor-を使用したワークスペースの監査)
* [移行時の注意事項](#移行時の注意事項)
  * [オンプレミス データ ゲートウェイ経由の動作](#オンプレミス-データ-ゲートウェイ経由の動作)
  * [バージョンおよび動作環境の要件](#バージョンおよび動作環境の要件)
  * [主要コネクタ固有の考慮事項](#主要コネクタ固有の考慮事項)
* [おわりに](#おわりに)

## 概要

Power BI および Microsoft Fabric では、これまで製品に組み込まれていたレガシ ODBC ドライバーから [Apache Arrow Database Connectivity (ADBC)](https://arrow.apache.org/docs/format/ADBC.html) ドライバーへの移行が始まっています。Snowflake、Databricks、Google BigQuery などのサポート対象コネクタが移行の対象となります。

ADBC は、列指向のデータ形式である Apache Arrow データを操作するための標準インターフェイス群を提供する仕組みです。シリアル化やデータのコピーを伴わずに最小限のオーバーヘッドで処理できるため、大規模なデータを取得する場合に特に効率的となります。また、ADBC ドライバーにはメモリ安全性やガベージ コレクションなどのセキュリティ強化も組み込まれています。

なお、今回の移行の対象は、Power BI や Microsoft Fabric に付属している組み込み ODBC ドライバーを使用する一部のコネクタに限られます。汎用的な ODBC コネクタを使用して、別途ご自身でインストールされた ODBC ドライバーへ接続する動作は変更されませんのでご留意ください。

> [!NOTE]
> 参考# [Power BI および Fabric での ODBC から ADBC ドライバーへの移行 - Power Query | Microsoft Learn](https://learn.microsoft.com/ja-jp/power-query/transition-to-adbc)

## 対象となるコネクタと影響範囲

組み込み ODBC ドライバーから代替ドライバーへ移行するコネクタの一覧は以下のとおりです。ほとんどのコネクタでは ADBC ドライバーへ置き換わりますが、Hive コネクタのみ廃止となる点にご注意ください。

| コネクタ | 従来のドライバー | 移行後のドライバー |
| --- | --- | --- |
| Databricks | Simba Spark ODBC | Databricks ADBC |
| Azure Databricks | Simba Spark ODBC | Databricks ADBC |
| Dremio | Simba Drill ODBC | FlightSQL ADBC |
| Google BigQuery / Google BigQuery (Microsoft Entra ID) | Simba Google BigQuery ODBC | BigQuery ADBC |
| Hive (Hive LLAP) | Simba Hive ODBC | 廃止 |
| Impala | Simba Impala ODBC | HiveServer2 ADBC |
| Snowflake | Simba Snowflake ODBC | Snowflake ADBC |
| Spark | Simba Spark ODBC | HiveServer2 ADBC |

特に、上記の対象コネクタを利用しており、次のいずれかに該当する環境では影響を受けます。

- クエリの接続定義で Implementation パラメーターを明示的に指定していない
- 組織全体で、対象コネクタの既定ドライバーを ADBC と ODBC のどちらにするかを一元的に管理したい

既定値の切り替えは、セマンティック モデル、データフロー Gen2、ページ分割されたレポートなど、Power BI や Microsoft Fabric 上で接続を作成するあらゆる箇所に適用されます。

一方で、テナント設定およびワークスペースのオーバーライド設定はデータフロー Gen1 には影響しません。データフロー Gen1 で ADBC ドライバーを使用したい場合には、個別の M クエリに対して Implementation パラメーターに ”2.0” を明示的に追加する必要がありますのでご注意ください。

また、Hive (Hive LLAP) コネクタについては 2026 年 4 月から廃止プロセスが開始されており、非推奨となった後は Hive LLAP 経由の接続がサポートされなくなります。ご利用中の場合には、代替の接続方法への移行をご検討ください。

> [!NOTE]
> 参考# [Power BI および Fabric での ODBC から ADBC ドライバーへの移行 - コネクタとドライバーの変更](https://learn.microsoft.com/ja-jp/power-query/transition-to-adbc#connectors-and-driver-changes)
> 参考# [Hive LLAP - Power Query | Microsoft Learn](https://learn.microsoft.com/ja-jp/power-query/connectors/hive-llap)

## 移行スケジュール

公式ドキュメントで案内されている主な日程は以下のとおりです。これらのスケジュールはいずれも計画時点のものであり、ロールアウトの準備状況によって変更される場合がございます。

**2026 年 7 月**: テナント設定の広範なロールアウトが開始されます。ワークスペースの動作はこのテナント設定を継承し、サポート対象のワークスペース管理者がオーバーライドすることができます。

**2026 年 10 月**: ロールアウトの準備状況に応じて、テナント設定の既定値が段階的に有効化され始めます。

**2027 年第 1 四半期初め (予定)**: ロールアウトの準備状況に応じて、サービス側からの組み込み ODBC ドライバーの削除が開始されます。これ以降も ODBC を維持する必要がある場合 (Implementation パラメーターに ”1.0” を指定している場合や、ワークスペース設定が ”オフ” の場合) は、オンプレミス データ ゲートウェイ経由でクエリを実行し続ける必要があります。

**2027 年春 (予定)**: 対象となる組み込み ODBC ドライバーが、Power BI Desktop およびオンプレミス データ ゲートウェイに同梱されなくなる予定です。

各マイルストーンの適用前には、検証や移行作業を完了できるよう事前通知が提供される予定となっております。なお、ADBC への移行を完全にオプトアウトすることはできません。サービス側での削除後にオンプレミス データ ゲートウェイ経由で ODBC を使い続ける運用はあくまで一時的な延期であり、将来のゲートウェイからは ODBC ドライバー自体が削除される予定ですので、お早めの検証と移行をご計画ください。

> [!NOTE]
> 参考# [Power BI および Fabric での ODBC から ADBC ドライバーへの移行 - 主な日付](https://learn.microsoft.com/ja-jp/power-query/transition-to-adbc#key-dates)

## ドライバーの選択ルールと移行方法

対象コネクタの実行時に ADBC と ODBC のどちらのドライバーが使用されるかは、M クエリ内の Implementation パラメーターと、テナントおよびワークスペースの設定の組み合わせによって決まります。

M クエリ内で Implementation パラメーターを明示的に指定した場合、その指定は常にテナント設定やワークスペース設定の既定値よりも優先されます。具体的な判定ルールは以下のとおりです。

| クエリおよび設定の状態 | 使用されるドライバー |
| --- | --- |
| Implementation に ”2.0” を指定している | ADBC |
| Implementation の指定がなく、ワークスペース設定が ”オン” である | ADBC |
| Implementation に ”1.0” を指定している | ODBC |
| Implementation の指定がなく、ワークスペース設定が ”オフ” である | ODBC |

なお、テナント設定やワークスペース設定を変更しても、既存の M クエリ式そのものが書き換えられることはありません。ホスト名、ポート、各種オプションなどの接続パラメーターはそのまま保持され、実行時に選択されるドライバーのみが切り替わります。

ここからは、組織の要件や検証フェーズに応じて選択できる 3 つの移行方法をご紹介します。

### 1. 接続ごとのオプトイン

個別の接続ごとにご自身のペースで ADBC を検証したい場合には、M クエリのソース ステップに Implementation パラメーターとして ”2.0” を追加します。

Power BI Desktop で既存のクエリを ADBC に切り替える手順は以下のとおりです。検証時は、事前に .pbix ファイルを複製し、切り替え前の行数や列のデータ型、更新時間を記録しておくことをおすすめします。

1. 最新の 64 ビット版 Power BI Desktop で対象のレポートを開き、[ホーム] タブから [データの変換] を選択します。
   <div align="center">
   <img src="pbi_odbc_to_adbc_01.png">
   </div>

2. Power Query エディターで対象のクエリを選択し、[ホーム] > [詳細エディター] を選択します。
   <div align="center">
   <img src="pbi_odbc_to_adbc_02.png">
   </div>

3. ソース ステップのオプション レコードに Implementation パラメーターを追加、または ”1.0” から ”2.0” へ変更します。
   <div align="center">
   <img src="pbi_odbc_to_adbc_03.png">
   </div>

4. [完了] を選択し、各適用済みステップでエラーが発生しないことを確認します。

5. 同じデータ ソースを参照している他のクエリにも同様の変更を行い、[閉じて適用] を選択してデータを更新します。

例えば、 Snowflake コネクタにおける M クエリの指定例は以下のとおりです。

```powerquery
Source = Snowflake.Databases("<サーバー名>.snowflakecomputing.com", "CONTOSO_WH", [Implementation="2.0"])
```

Power BI Desktop には、既存のクエリに対して ADBC を一括で切り替えるファイル単位のオプションはありませんので、詳細エディターで M クエリを編集いただく必要があります。

なお、検証時に問題が発生した場合には、ODBC ドライバーが廃止されるまでの間であれば、Implementation の値を ”1.0” に戻すか指定を削除することで ODBC に切り戻すことができます。ただし、Snowflake コネクタでキー ペア認証を使用している場合には、この設定にかかわらず常に ADBC ドライバーが使用されますのでご注意ください。

### 2. テナント設定

組織全体の既定ドライバーを一元的に制御したい場合には、管理ポータルのテナント設定を使用します。

管理ポータルへは、管理者アカウントで Power BI Service または Microsoft Fabric にサインインし、画面右上の [設定] > [管理ポータル] からアクセスします。[テナント設定] の [統合設定] 配下に、以下の設定項目が用意されています。

- [ユーザーは、Apache Arrow データベース接続 (ADBC) を使用してデータ ソースに接続できます]
  <div align="center">
  <img src="pbi_odbc_to_adbc_04.png">
  </div>

設定の選択肢による動作の違いは以下のとおりです。

- **無効** (既定値): 従来の ODBC ドライバーが既定のオプションとして選択されます。
- **有効**: 新しい ADBC ドライバーが既定のオプションとして選択されます。

また、このテナント設定は、テナント内の各接続タイプにおける接続テストの動作も制御します。なお、本テナント設定およびワークスペース コントロールは段階的に有効化されているため、一部のテナントではまだ表示されない場合がございます。

### 3. ワークスペースのオーバーライド

テナント設定はワークスペース単位へ委任することができます。ワークスペース管理者が個別の M クエリを書き換えることなく既定値をオーバーライドできるため、1 つのワークスペースを ADBC の検証用とし、別のワークスペースを ODBC のまま維持して動作を比較することが可能です。

ワークスペース単位でオーバーライドする場合には、ワークスペースの設定 > Delegated Settings から [ユーザーは、Apache Arrow データベース接続 (ADBC) を使用してデータ ソースに接続できます] の設定を変更します。

<div align="center">
<img src="pbi_odbc_to_adbc_05.png">
</div>

全社展開の前にパイロット ワークスペースで ADBC を有効化し、主要なセマンティック モデルやデータフロー Gen2 の更新動作を検証しておくことで、本番環境への影響を最小限に抑えることができます。

> [!NOTE]
> 参考# [Power BI および Fabric での ODBC から ADBC ドライバーへの移行 - ワークスペースのオーバーライド](https://learn.microsoft.com/ja-jp/power-query/transition-to-adbc#workspace-override)

## 推奨される移行の進め方と棚卸しツール

公式ドキュメントでは、以下の手順に沿って段階的に移行を進めることが推奨されています。

1. pq-adbc-advisor を使用してワークスペースを監査し、従来の ODBC ドライバーに固定されている接続の棚卸しとリスク分類を行います。
2. パイロット ワークスペースを選定し、ワークスペースのオーバーライドで ADBC を有効化して、クラウド接続経由で主要なアイテムの更新を検証します。
3. 最新の Power BI Desktop をインストールし、既存クエリを ADBC に切り替えたうえで、ODBC 実行時と行数・列のデータ型・更新時間を比較します。
4. 早期に検証したい重要な接続については、Implementation パラメーターに ”2.0” を指定して接続単位でオプトインします。
5. 検証が完了したら、テナント レベルで既定値を ADBC へ切り替えるタイミングを決定します。

### pq-adbc-advisor を使用したワークスペースの監査

移行作業を始める前に、どのアイテムが従来の ODBC ドライバーに依存しているかを把握することが重要です。Microsoft が提供する pq-adbc-advisor は、読み取り専用の Microsoft Fabric ノートブックとして動作し、ワークスペース内のセマンティック モデル、データフロー Gen2、データ パイプラインをスキャンして影響レポートを出力します。

影響レポートでは、検出された各アイテムが以下の 3 つのリスク区分に分類されます。

| リスク区分 | 意味 | 推奨される対応 |
| --- | --- | --- |
| 失敗します (Will fail) | M クエリが Implementation に ”1.0” を固定指定しており、ゲートウェイにもバインドされていないため、サービス側の切り替え時に更新が停止します。 | ソース ステップから Implementation の ”1.0” 指定を削除するか、切り替え前にゲートウェイへバインドします。 |
| レビューが必要 (Needs review) | ODBC に固定されているがゲートウェイにバインドされている場合、または ADBC でそのまま解釈できない生の DSN 文字列を M 式で組み立てている場合に該当します。 | アイテムの複製を作成して ADBC パスでの動作を検証します。標準コネクタで対応できない DSN 文字列のケースについては、アクセラレータの案内をご確認ください。 |
| 準備完了 (Ready) | すでに ADBC (”2.0”) を指定しているか、バージョン固定がなくテナント設定の切り替えでそのまま移行できる状態です。 | 対応は不要です。切り替え後に再スキャンして結果を確認します。 |

pq-adbc-advisor は、[Microsoft Fabric Toolbox (pq-adbc-advisor)](https://github.com/microsoft/fabric-toolbox/tree/main/accelerators/pq-adbc-advisor) で公開されているスターター ノートブックから簡単に実行できます。手順は以下のとおりです。

1. リポジトリからスターター ノートブック (pq-adbc-advisor-starter.ipynb) をダウンロードし、対象の Fabric ワークスペースにインポートします。
2. 監査対象のワークスペースにノートブックをアタッチします。
3. ノートブックのセルを上から順に実行します。セッションに pq-adbc-advisor がインストールされ、ワークスペースのスキャン結果が影響レポートとして画面に表示されます。既定のレイクハウスをアタッチしている場合には、レポートの HTML コピーも保存されます。
   <div align="center">
   <img src="pbi_odbc_to_adbc_06.png">
   </div>
4. レポートの内容をもとに、該当するアイテムの M クエリや構成を修正します。
5. 修正後にノートブックを再実行します。初回のスキャン結果を基準とした解消数の差分が表示されるため、対応の進捗を確認できます。

なお、管理者権限をお持ちの場合には、Fabric 管理者 Scanner API を用いてテナント内のすべてのワークスペースを一括スキャンする方法もアクセラレータ内で案内されています。中規模のテナントでは、テナント全体のスキャンに通常 15 分から 30 分程度かかります。

このツールは読み取り専用であり、M クエリを自動で書き換えたり、自動でデータ更新を実行したりすることはありません。また、M コード、アイテム名、エンドポイント URL、資格情報、エラー メッセージ本文がワークスペースの外部に送信されることはありません。ただし、導入状況の把握のため、SHA-256 でハッシュ化された識別子を用いた匿名カウントのテレメトリのみ送信されます。テレメトリはアクセラレータの手順に従って無効化することも可能です。

この影響レポートは最終監査ではなく、対応対象を把握するための出発点となる診断ツールとして位置づけられています。重要度の高い本番レポートについては、本番環境を切り替える前に必ずアイテムの複製上で ADBC の動作をご検証ください。

> [!NOTE]
> 参考# [Power BI および Fabric での ODBC から ADBC ドライバーへの移行 - pq-adbc-advisor を使用してワークスペースを監査する](https://learn.microsoft.com/ja-jp/power-query/transition-to-adbc#audit-your-workspace-with-pq-adbc-advisor)

## 移行時の注意事項

実際に ADBC への検証や移行を進める際には、以下の点にご注意ください。

### オンプレミス データ ゲートウェイ経由の動作

テナント設定およびワークスペースのオーバーライド設定は、クラウド サービス上で実行される更新パスにのみ適用されます。オンプレミス データ ゲートウェイ経由でルーティングされるクエリでは、ゲートウェイに同梱されているドライバー (現時点では対象コネクタの ODBC ドライバー) が引き続き使用されます。

したがって、テナント設定やワークスペース設定を有効にしても、ゲートウェイ経由の更新は自動的には ADBC に切り替わりません。ADBC の動作をエンドツーエンドで検証する場合には、ゲートウェイ経由ではなくクラウド接続を使用してテストを行ってください。

また、オンプレミス データ ゲートウェイ経由で ODBC を使い続けることは永続的な回避策ではありません。2027 年春にはゲートウェイからも対象 ODBC ドライバーが同梱されなくなる予定であり、旧バージョンに固定したゲートウェイもやがてサポート対象外となります。ゲートウェイのアップグレード計画と合わせて ADBC の検証を進めてください。

### バージョンおよび動作環境の要件

ADBC 実装を利用する場合には、Power BI Desktop およびオンプレミス データ ゲートウェイのバージョン要件を満たす必要があります。

- Power BI Desktop の ADBC 実装 (Snowflake、Google BigQuery 等) は 64 ビット版のみサポートされており、32 ビット版では動作しません。
- オンプレミス データ ゲートウェイを使用する場合、コネクタごとに最小サポート バージョンが定められています。Snowflake 実装 2.0 は 2025 年 1 月リリース以降、Google BigQuery は 2025 年 5 月リリース以降、Google BigQuery (Microsoft Entra ID) は 2025 年 7 月リリース以降が必要です。
- Azure Databricks の ADBC ドライバーを使用する場合、Power BI Desktop は 2.145.1105.0 以降が必要です。また、Databricks コネクタ (AWS) の ADBC ドライバーは 2026 年 10 月 15 日時点で一般提供されています。

最新の不具合修正や機能改善を取り込むため、Power BI Desktop およびオンプレミス データ ゲートウェイは最新版へ更新したうえで検証することをおすすめします。

### 主要コネクタ固有の考慮事項

コネクタごとに、ODBC から ADBC へ切り替える際の固有の仕様や注意点があります。ご利用中のコネクタについては、必ず個別の公式ドキュメントも併せてご確認ください。

- Snowflake: 
  - NUMBER(38,0) のデータ型精度は UseHighPrecision オプションで制御できます。また、1677 年より前または 2262 年より後のタイムスタンプを扱う場合には、DateTimePrecision オプションで ”microseconds” の指定をご検討ください。
  - プロキシ設定は環境変数を使用します。
  - 2026 年 11 月時点で count distinct を含むクエリやメモリ使用量の増加に関する既知の問題がドキュメントに記載されているため、移行前に最新状況をご確認ください。
- Azure Databricks / Databricks:
  - 1 つのセマンティック モデル内では使用するドライバーの種類を ADBC または ODBC のいずれか 1 つに統一する必要があります。
  - ワークスペースのストレージ アカウントでファイアウォールが有効な場合には注意が必要です。
  - CloudFetch を維持するには仮想ネットワーク データ ゲートウェイまたはオンプレミス データ ゲートウェイを構成してください。あるいは、EnableQueryResultDownload=0 で CloudFetch を無効化することも可能です。
- Google BigQuery / Google BigQuery (Microsoft Entra ID): 
  - ADBC では ODBC とは異なる BigQuery API を使用するため、環境によっては追加のアクセス許可が必要となる場合があります。
  - 現時点の既知の制限としてリレーションシップはサポートされていません。

> [!NOTE]
> 参考# [Snowflake - Power Query | Microsoft Learn](https://learn.microsoft.com/ja-jp/power-query/connectors/snowflake)
> 参考# [Azure Databricks - Power Query | Microsoft Learn](https://learn.microsoft.com/ja-jp/power-query/connectors/databricks-azure)
> 参考# [Databricks - Power Query | Microsoft Learn](https://learn.microsoft.com/ja-jp/power-query/connectors/databricks)
> 参考# [Power BI 用に ADBC または ODBC ドライバーを構成する - Azure Databricks | Microsoft Learn](https://learn.microsoft.com/ja-jp/azure/databricks/partners/bi/power-bi/adbc)
> 参考# [Google BigQuery - Power Query | Microsoft Learn](https://learn.microsoft.com/ja-jp/power-query/connectors/google-bigquery)
> 参考# [Google BigQuery (Microsoft Entra ID) - Power Query | Microsoft Learn](https://learn.microsoft.com/ja-jp/power-query/connectors/google-bigquery-aad)
> 参考# [Impala データベース - Power Query | Microsoft Learn](https://learn.microsoft.com/ja-jp/power-query/connectors/impala-database)

## おわりに

今回は Power BI および Microsoft Fabric における ODBC ドライバーから ADBC ドライバーへの移行についてご案内いたしました。2027 年第 1 四半期初めからのサービス側での ODBC ドライバー削除、および 2027 年春の Power BI Desktop やゲートウェイからの同梱終了に向けて、段階的な切り替えが進められています。

pq-adbc-advisor を用いた対象アイテムの棚卸しや、パイロット ワークスペース・接続単位でのオプトインを活用し、ぜひお早めに ADBC での動作検証と移行をご検討いただけますと幸いです。最新のスケジュールや各コネクタの既知の問題につきましては、参考情報として記載した公式ドキュメントをあわせてご確認ください。

以上、本ブログが少しでも皆さまのお役に立てますと幸いでございます。
