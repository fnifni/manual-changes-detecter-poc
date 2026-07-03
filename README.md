# manual-changes-detecter-poc
# 概要
- AWS環境の設定変更を通知するConfig通知(Config Stream)から、CloudTrail Eventを引き当てることで、変更を行ったユーザーを特定する概念実証コードです
- 引き当てた情報をSlackに通知する機能を有しています
- 信頼するarnを登録することで、特定arnが行った変更について、通知を除外する機能を有しています

## Slack通知概要
![slack-nortify2.png](/docs/pixs/slack-nortify2.png)

タイトル
- s3にバックアップしたConfig Stream本文へのハイパーリンク
- アクセスするためには、事前にAWS環境へのログインが必要です

Action
- 引き当てたCloudTrail Eventに記載されているAPI名

ResourceName
- 引き当てたCloudTrail Eventに記載されているResource名

arn
- 引き当てたCloudTrail Eventに記載されているUser Identifyに含まれるarn

EventID
- 引き当てたCloudTrail Eventへのハイパーリンク
- リンク先から、Config Timelineへのアクセスが可能
- アクセスするためには、事前にAWS環境へのログインが必要です

## 利用上の注意
- 本番ワークロードで利用する際は、状況に応じた改修やチューニングを必要とします
- 単一AWSアカウント、単一リージョンでの利用を前提としています

# 運用手順

## 設定ファイルの管理

本システムでは、通知フィルタリングに関する設定をリポジトリ上の 2 つのファイルで管理します。
ファイルを編集して対象ブランチに push するだけで、**次回の Lambda 実行から**設定が反映されます（デプロイ不要）。

| ファイル | 役割 |
|---|---|
| `config/trust_arns.txt` | 変更しても通知しない IAM ARN のリスト |
| `config/exclude_resource_types.txt` | 通知対象外とするリソースタイプのリスト |

---

## config/trust_arns.txt

### 編集するタイミング

| 状況 | 対応 |
|---|---|
| Terraform / CloudFormation / CDK などの IaC ロールによる変更が通知される | そのロールの ARN（プレフィックス）を追加 |
| CI/CD パイプライン（GitHub Actions、CodePipeline など）による変更が通知される | パイプラインが使用するロールの ARN を追加 |
| 特定の運用ロール・ユーザーによる定期作業を通知から除外したい | 対象 ARN を追加 |
| 退職・ロール廃止などで除外が不要になった | 対象行を削除 |

### ファイル仕様

```
# 1行1エントリ。# で始まる行はコメントとして無視されます。
# 空行も無視されます。
arn:aws:sts::123456789012:assumed-role/TerraformExecutionRole/
arn:aws:sts::123456789012:assumed-role/GitHubActionsRole/
```

### マッチング仕様

CloudTrail イベントから取得した実行者 ARN（`evt_arn`）に対して、
リストの各エントリが**部分一致（`entry in evt_arn`）**で評価されます。

```
# 前方一致の例:
# セッション名が変わっても同じロールであればスキップ
arn:aws:sts::123456789012:assumed-role/TerraformRole/

# 完全一致の例:
# 特定のセッションのみスキップ
arn:aws:sts::123456789012:assumed-role/TerraformRole/my-session

# ロール名のみで部分一致させる例（複数アカウントにまたがる場合など）:
assumed-role/TerraformRole/
```

> **注意**: 短すぎるエントリは意図しない ARN にマッチする可能性があります。
> アカウント ID を含む形式（`arn:aws:sts::123456789012:...`）での指定を推奨します。

---

## config/exclude_resource_types.txt

### 編集するタイミング

| 状況 | 対応 |
|---|---|
| SSM インベントリや Systems Manager による自動変更が大量通知される | 該当リソースタイプを追加 |
| AWS サービスが内部的に更新するリソース（NetworkInterface など）の変更が通知される | 該当リソースタイプを追加 |
| 意図せず除外していたリソースタイプを通知対象に戻したい | 対象行を削除 |

### ファイル仕様

```
# 1行1エントリ。# で始まる行はコメントとして無視されます。
# 空行も無視されます。
AWS::SSM::ManagedInstanceInventory
AWS::EC2::NetworkInterface
```

### マッチング仕様

Config Stream のリソースタイプ（`resource_type`）に対して、
リストの各エントリが**部分一致（`entry in resource_type`）**で評価されます。

判定式: `any(entry in resource_type for entry in exclude_resource_types)`

| エントリ | マッチする `resource_type` の例 | マッチしない例 |
|---|---|---|
| `AWS::SSM::ManagedInstanceInventory` | `AWS::SSM::ManagedInstanceInventory` | `AWS::SSM::Association` |
| `AWS::SSM::` | `AWS::SSM::ManagedInstanceInventory`<br>`AWS::SSM::Association`<br>`AWS::SSM::PatchCompliance` | `AWS::EC2::Instance` |
| `NetworkInterface` | `AWS::EC2::NetworkInterface` | `AWS::EC2::Instance` |

```
# 完全一致: 特定のリソースタイプ1種類のみを除外する
AWS::SSM::ManagedInstanceInventory

# サービスプレフィックスで除外: SSM 配下の全リソースタイプを除外する
AWS::SSM::

# 名前の一部で除外: サービスをまたいで名前に共通部分を持つタイプを除外する
NetworkInterface
```

> **注意**: `AWS::SSM::` のように短いプレフィックスを指定すると、
> 同じサービスの全リソースタイプが除外されます。意図した範囲かを確認してください。

---

## 設定の反映タイミング

Lambda は**呼び出しごとに**設定ファイルを GitHub から fetch します。

| 状況 | 動作 |
|---|---|
| fetch 成功・内容に変更あり | キャッシュを更新し、新しい設定で処理（INFO ログに更新件数を出力） |
| fetch 成功・内容に変更なし | キャッシュをそのまま使用 |
| fetch 失敗（GitHub 障害・ネットワーク断など） | 前回 fetch 成功時のキャッシュを使用（WARNING ログを出力） |

> **初回コールドスタートで fetch が失敗した場合**、キャッシュが存在しないため空リストで動作します。
> この場合、trust_arns.txt が空として扱われ、すべての変更が通知対象になります。

---

# ユースケース
- 安定稼働している環境に対しての、人為的な変更作業を検出できるようにしたい
- CloudFormationやTerraformなどのツールで利用しているIAM{ユーザー|ロール}以外での構成変更を検出できるようにしたい

# 構成するには
- CloudFormation を使用したデプロイ手順は、[デプロイ手順書](/docs/deploy.md)を参照してください
- 手動構成の各パラメータは、[こちら](/docs/infra.md)を参照してください

# ざっくり構成
![configuration-diagram.png](/docs/pixs/configuration-diagram.png)
## 処理の概要
1. Config Streamが変更情報をSNSに通知
1. SNSがトピックをSQS(Dispache_SQS)にキューイング
1. Cloudwatch Events(Time-Based)が一分間隔でLambda(Dispacher, Lookupper, SendSlack)を呼び出し
1. Lambda(Dispacher)が、SQS(Dispache_SQS)からメッセージを読み出し
1. Lambda(Dispacher)が、読みだしたメッセージをs3に保存
1. Lambda(Dispacher)が、処理対象の情報が含まれているメッセージを、SQS(Lookup_SQS)にキューイング
1. Lambda(Dispacher)が、読み込んだメッセージを削除
1. Lambda(Lookupper)が、SQS(Lookup_SQS)からメッセージを読み出して、タイムスタンプとリソースタイプをキーにCloudTrailをLookupする
1. Lookupの結果が取得できた場合、Lambda(Lookupper)が、処理対象の情報を選別し、通知に用いる情報を抽出/整形して、SQS(SendSlack_SQS)にキューイング
1. Lookupの結果が空の場合、Lambda(Lookupper)が、SQS(Lookup_SQS_DL)にメッセージをキューイング
1. Lambda(Lookupper)が、読み込んだメッセージを削除
1. Lambda(SendSlack)が、SQS(SendSlack_SQS)からメッセージを読み出し
1. Lambda(SendSlack)が、SlackのIncomming Webhookに投稿
1. Slackのレスポンスが正常なら、Lambda(SendSlack)が、読み込んだメッセージを削除

### Lookup_SQS_DLの処理
15. Lambda(Lookupper)が、SQS(Lookup_SQS_DL)からメッセージを読み出して、タイムスタンプとリソースタイプをキーにCloudTrailをLookupする。
16. Lookupの結果が取得できた場合、Lambda(Lookupper)が、処理対象の情報を選別し、通知に用いる情報を抽出/整形して、SQS(SendSlack_SQS)にキューイング
17. Lookupの結果が空の場合、Lambda(Lookupper)が、ログに警告を書き出してメッセージを削除する
18. Lambda(Lookupper)が、読み込んだメッセージを削除

