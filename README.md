
# Terraform Remote Backend

## 概要

* セキュアなリモートバックエンドを、高い再利用性で実現
* ユーザは、tfvarsを調整するだけでapply
* `terraform-aws-modules/s3-bucket` を利用

## バケットのセキュリティ既定値

* Versioning 有効
* 暗号化: 既定 AES256（必要に応じて KMS へ切替可）
* Public Access Block 全面有効
* Object Ownership: `BucketOwnerEnforced`（ACL 無効）
* バケットポリシー: 最新 TLS 強制 / 平文アップロード拒否 / HTTP 拒否
* ライフサイクル: 旧バージョンを `lifecycle_days` で削除（既定 180 日）

## 事前条件

* Terraform **1.11 以上**（S3 ネイティブ・ロック使用時）
* AWS 認証情報（環境変数やプロファイルなど）

## モジュール入力

| 変数                   | 型           |      既定 | 説明                                |
| -------------------- | ----------- | ------: | --------------------------------- |
| `env`                | string      |         | 環境名（`dev`/`stg`/`prod`/`sandbox`） |
| `app_name`           | string      |         | アプリ名（バケット名に使用）                    |
| `region`             | string      |         | バケットリージョン                         |
| `tags`               | map(string) |    `{}` | provider の `default_tags` に上乗せ    |
| `versioning_enabled` | bool        |  `true` | バージョニング有効化                        |
| `use_kms`            | bool        | `false` | KMS で暗号化する場合は `true`              |
| `kms_master_key_id`  | string      |  `null` | KMS キー ID/ARN/alias               |
| `force_destroy`      | bool        |  `true` | バケット空でなくても削除可                     |
| `lifecycle_days`     | number      |   `180` | 旧バージョンの保持日数                       |

## 出力

* `tfstate_bucket_name` / `tfstate_bucket_arn`
