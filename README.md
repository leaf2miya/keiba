# keiba

馬券信頼度スコアを算出するシステム。

## 概要

過去のレース結果および予想馬券データをベースに、新規レースの情報および馬券をインプットとして、過去情報に照らし合わせてスコアを算出する。

## 過去データ

- JRA の公式レース結果
- 指数情報

## インプット

- JRA の公式レース前情報
- 指数情報

## 技術スタック

### バックエンド

CSV（生過去データ） → Athena → Iceberg（Parquet） → Athena（SQL）

ストレージは S3（LakeFormation / LF タグ制御）を使用。

### フロントエンド

S3（ホスティング） + CloudFront + Cognito + Bedrock（or SageMaker AI）

### データ収集

- JRA
- 指数サイト

#### データ収集フロー

CSV → S3 アップロード → EventBridge → Lambda（品質チェック）

## 全体フロー

Input データ入力 → Lambda（過去データ探査 → Bedrock API コール） → 結果返却

## 課題

- AI へのデータ繋ぎ込み
- データ収集
