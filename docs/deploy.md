# デプロイ手順書

CloudFormation テンプレート（`cloudformation/template.yaml`）を使用したデプロイ手順です。

---

## 目次

1. [前提条件](#1-前提条件)
2. [事前準備](#2-事前準備)
   - [Slack Incoming Webhook URL の取得](#21-slack-incoming-webhook-url-の取得)
   - [Config バックアップ用 S3 バケット名の決定](#22-config-バックアップ用-s3-バケット名の決定)
   - [Trust ARN の確認](#23-trust-arn-の確認)
   - [除外リソースタイプの確認](#24-除外リソースタイプの確認)
3. [デプロイパラメーター一覧](#3-デプロイパラメーター一覧)
4. [デプロイ手順](#4-デプロイ手順)
   - [CLI でのデプロイ](#41-cli-でのデプロイ)
   - [マネジメントコンソールからのデプロイ](#42-マネジメントコンソールからのデプロイ)
5. [デプロイ後の設定](#5-デプロイ後の設定)
   - [AWS Config への SNS トピック登録](#51-aws-config-への-sns-トピック登録)
6. [動作確認](#6-動作確認)
7. [モニタリングダッシュボードの確認](#7-モニタリングダッシュボードの確認)
8. [削除手順](#8-削除手順)

---

## 1. 前提条件

以下がすべて満たされていることを確認してください。

| 項目 | 内容 |
|---|---|
| AWS CLI | インストール済み・デプロイ対象アカウントで認証済み |
| IAM 権限 | CloudFormation / S3 / SQS / SNS / Lambda / IAM / CloudWatch / Config の操作権限 |
| AWS CloudTrail | デプロイ対象リージョンで有効になっていること |
| AWS Config | デプロイ対象リージョンで有効になっていること（`CreateConfigResources=false` の場合） |
| Slack | 通知先ワークスペースの管理者権限（Webhook 設定用） |

> **注意**: 本システムは単一 AWS アカウント・単一リージョン構成です。マルチリージョンで利用する場合はアカウント・リージョンごとにデプロイしてください。

---

## 2. 事前準備

### 2.1 Slack Incoming Webhook URL の取得

1. [Slack API サイト](https://api.slack.com/apps) にアクセスし、**Create New App** をクリック
2. **From scratch** を選択し、アプリ名とワークスペースを設定
3. 左メニューの **Incoming Webhooks** を開き、**Activate Incoming Webhooks** を ON にする
4. **Add New Webhook to Workspace** をクリックし、通知先チャンネルを選択
5. 生成された Webhook URL（`https://hooks.slack.com/services/xxx/yyy/zzz`）を控える

### 2.2 Config バックアップ用 S3 バケット名の決定

Config ストリームの内容をバックアップするための S3 バケット名を決定します。

- S3 バケット名は **AWS 全体でグローバル一意** である必要があります
- 例: `{会社名}-{アカウントID}-config-stream-backup`
- バケット自体はデプロイ時に CloudFormation が自動作成します（事前作成不要）

### 2.3 リポジトリのフォークと設定ファイルの編集

本システムは Trust ARN と除外リソースタイプを GitHub リポジトリ上のファイルで管理します。

1. 本リポジトリを GitHub でフォークする
2. フォーク先リポジトリの以下のファイルを編集する

**`config/trust_arns.txt`** — 通知をスキップする IAM ARN（前方一致・部分一致）

```
# 1行1エントリ。ロール名プレフィックスで指定するとセッション名に依らずマッチします。
arn:aws:sts::123456789012:assumed-role/TerraformExecutionRole/
arn:aws:sts::123456789012:assumed-role/GitHubActionsRole/
```

> **注意**: `evt_arn` に対して各エントリが部分一致（`entry in arn`）で判定されます。
> セッション名まで含めた完全一致も、ロール名までの前方一致も指定できます。

**`config/exclude_resource_types.txt`** — 通知をスキップするリソースタイプ（部分一致）

```
# 1行1エントリ。デフォルトで以下が設定されています。
AWS::SSM::ManagedInstanceInventory
```

3. フォーク先リポジトリの GitHub raw base URL を控える
   - 例: `https://raw.githubusercontent.com/your-org/manual-changes-detecter-poc/main`
   - デプロイ時に `GitHubRawBaseUrl` パラメーターとして使用します

> **設定反映のタイミング**: Lambda はコールドスタート時にファイルを fetch します。
> ファイルを更新後に即時反映したい場合は、Lambda コンソールから関数を「テスト実行」して
> コンテナを再起動してください。

---

## 3. デプロイパラメーター一覧

### 必須パラメーター

| パラメーター名 | 説明 | 例 |
|---|---|---|
| `SlackWebhookUrl` | Slack Incoming Webhook URL（入力値は非表示） | `https://hooks.slack.com/services/T00/B00/xxx` |
| `CloudTrailRegion` | 参照する CloudTrail のリージョン | `ap-northeast-1` |
| `GitHubRawBaseUrl` | フォーク先リポジトリの GitHub raw base URL | `https://raw.githubusercontent.com/your-org/repo/main` |

### 任意パラメーター

| パラメーター名 | デフォルト値 | 説明 |
|---|---|---|
| `ConfigStreamBackupBucketName` | `config-stream-backup` | Config ストリームバックアップ先 S3 バケット名。**デフォルト値は既に使用中の可能性が高いため変更を推奨** |
| `SlackChannel` | `#general` | 通知先 Slack チャンネル名 |
| `CreateConfigResources` | `false` | `true` にすると Config レコーダー・配信チャンネルも同時作成 |
| `ConfigSnapshotBucketName` | `''`（空） | `CreateConfigResources=true` の場合のみ必須。既存の Config スナップショット用 S3 バケット名 |

---

## 4. デプロイ手順

### 4.1 CLI でのデプロイ

リポジトリのルートディレクトリで以下を実行します。

**基本構成（既存の Config を利用する場合）:**

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name manual-changes-detecter \
  --capabilities CAPABILITY_NAMED_IAM \
  --region ap-northeast-1 \
  --parameter-overrides \
    SlackWebhookUrl="https://hooks.slack.com/services/T00/B00/xxx" \
    CloudTrailRegion="ap-northeast-1" \
    GitHubRawBaseUrl="https://raw.githubusercontent.com/your-org/manual-changes-detecter-poc/main" \
    ConfigStreamBackupBucketName="mycompany-123456789012-config-stream-backup" \
    SlackChannel="#alerts"
```

**Config ごと新規作成する場合（`CreateConfigResources=true`）:**

```bash
aws cloudformation deploy \
  --template-file cloudformation/template.yaml \
  --stack-name manual-changes-detecter \
  --capabilities CAPABILITY_NAMED_IAM \
  --region ap-northeast-1 \
  --parameter-overrides \
    SlackWebhookUrl="https://hooks.slack.com/services/T00/B00/xxx" \
    CloudTrailRegion="ap-northeast-1" \
    GitHubRawBaseUrl="https://raw.githubusercontent.com/your-org/manual-changes-detecter-poc/main" \
    ConfigStreamBackupBucketName="mycompany-123456789012-config-stream-backup" \
    SlackChannel="#alerts" \
    CreateConfigResources="true" \
    ConfigSnapshotBucketName="mycompany-config-snapshot-bucket"
```

> **注意**: `CAPABILITY_NAMED_IAM` は IAM ロール名を明示的に指定しているため必須です。

デプロイ完了後、Outputs を確認します:

```bash
aws cloudformation describe-stacks \
  --stack-name manual-changes-detecter \
  --query "Stacks[0].Outputs" \
  --output table
```

### 4.2 マネジメントコンソールからのデプロイ

1. AWS マネジメントコンソールにログインし、**CloudFormation** を開く
2. **スタックの作成** → **新しいリソースを使用（標準）** をクリック
3. **テンプレートファイルのアップロード** を選択し、`cloudformation/template.yaml` をアップロード → **次へ**
4. スタック名（例: `manual-changes-detecter`）を入力し、各パラメーターを入力 → **次へ**
5. **IAM リソースの作成を承認します** にチェックを入れる → **送信**
6. スタックのステータスが `CREATE_COMPLETE` になるまで待機（約 3〜5 分）

---

## 5. デプロイ後の設定

### 5.1 AWS Config への SNS トピック登録

`CreateConfigResources=false`（デフォルト）でデプロイした場合、既存の AWS Config に作成された SNS トピックを手動で登録する必要があります。

**① SNS トピック ARN の確認:**

```bash
aws cloudformation describe-stacks \
  --stack-name manual-changes-detecter \
  --query "Stacks[0].Outputs[?OutputKey=='ConfigTopicArn'].OutputValue" \
  --output text
```

**② AWS Config コンソールでの設定:**

1. AWS マネジメントコンソールで **AWS Config** を開く
2. 左メニューの **設定** をクリック
3. **Amazon SNS トピック** セクションの **編集** をクリック
4. **Stream configuration changes and notifications to an Amazon SNS topic** にチェックを入れる
5. **既存の SNS トピックを使用する** を選択し、① で確認した ARN を入力
6. **保存** をクリック

---

## 6. 動作確認

デプロイと Config 設定が完了したら、以下の手順で動作を確認します。

1. **AWS マネジメントコンソールで任意のリソースを手動変更する**
   - 例: EC2 セキュリティグループのタグを追加・変更する
   - Trust ARN に登録した IAM ロール以外のユーザーで操作すること

2. **SQS キューにメッセージが到達するか確認する**

   ```bash
   # Dispatch_SQS のメッセージ数を確認
   aws sqs get-queue-attributes \
     --queue-url $(aws sqs get-queue-url --queue-name Dispatch_SQS --query QueueUrl --output text) \
     --attribute-names ApproximateNumberOfMessages
   ```

3. **Lambda 関数のログを確認する**

   ```bash
   # ConfigStreamDispatcher のログを確認（直近5分）
   aws logs tail /aws/lambda/ConfigStreamDispatcher --since 5m

   # ConfigStream2slack のログを確認（直近5分）
   aws logs tail /aws/lambda/ConfigStream2slack --since 5m
   ```

4. **Slack チャンネルに通知が届くことを確認する**
   - 変更操作から通知まで、Config の検知遅延（最大数分）+ Lookup_SQS の配信遅延（15分）があります
   - 通知が届かない場合は手順 3 のログでエラーを確認してください

---

## 7. モニタリングダッシュボードの確認

デプロイ後、Outputs の `DashboardUrl` から CloudWatch ダッシュボードにアクセスできます。

```bash
aws cloudformation describe-stacks \
  --stack-name manual-changes-detecter \
  --query "Stacks[0].Outputs[?OutputKey=='DashboardUrl'].OutputValue" \
  --output text
```

ダッシュボードには以下の2つのウィジェットがあります。

| ウィジェット | 内容 |
|---|---|
| **ARN 別変更回数**（テーブル） | Slack 通知済みの変更を ARN × 操作名で集計 |
| **変更回数の推移**（時系列グラフ） | ARN ごとの変更回数を1時間単位で積み上げ表示 |

> データはメトリクスの蓄積に伴い表示されます。デプロイ直後は空白です。

---

## 8. 削除手順

> **注意**: S3 バケットにオブジェクトが存在する場合、スタック削除前に手動で空にする必要があります。

**① S3 バケットを空にする:**

```bash
BUCKET_NAME=$(aws cloudformation describe-stacks \
  --stack-name manual-changes-detecter \
  --query "Stacks[0].Outputs[?OutputKey=='ConfigStreamBackupBucketName'].OutputValue" \
  --output text)

aws s3 rm s3://${BUCKET_NAME} --recursive
```

**② スタックを削除する:**

```bash
aws cloudformation delete-stack --stack-name manual-changes-detecter

# 削除完了を待機
aws cloudformation wait stack-delete-complete --stack-name manual-changes-detecter
echo "削除完了"
```

**③ AWS Config の SNS 設定を元に戻す（`CreateConfigResources=false` でデプロイした場合）:**

AWS Config コンソールで SNS トピックの設定を削除または別のトピックに変更してください。
