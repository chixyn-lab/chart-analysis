# chart-analysis

## Overview / 概要

Chart Analysis is a project aimed at building an analysis platform that studies historical stock chart patterns, finds similar market situations, and estimates the probability of future price movement.

Chart Analysis は、過去の株価チャートパターンを分析し、類似する市場状況を検索するとともに、将来の価格変動確率を推定するための分析基盤を目指すプロジェクトです。

## Project Summary / プロジェクト概要

This repository is being set up as the foundation for an analysis system that includes:

このリポジトリでは、以下を含む分析システムの土台を整えています。

- Collection and storage of historical chart data / 過去チャートの収集・保存
- Calculation of technical indicators / テクニカル指標の計算
- Feature extraction from chart patterns / チャートパターンの特徴抽出
- Similar chart search / 類似チャート検索
- Future movement estimation using AI / machine learning / AI / 機械学習を用いた将来変動の推定
- Visualization through a web application / Web アプリケーションによる可視化

> This project is intended for research and analysis purposes and does not guarantee investment decisions.
>
> 本プロジェクトは研究・分析用途を想定しており、投資判断を保証するものではありません。

## Directory Structure / 主要ディレクトリ

- ai/: Planned location for AI / ML implementation, training, and inference code. / AI / ML 関連の実装や学習・推論用コードを配置する予定です。
- backend/: Planned location for API server, business logic, and data processing implementations. / API サーバーやビジネスロジック、データ処理の実装を配置する予定です。
- frontend/: Planned location for Web UI implementation. / Web UI の実装を配置する予定です。
- docker/: Planned location for Docker-related configuration. / Docker 関連設定を配置する予定です。
- docs/: Design documents and specification notes. / 設計書や仕様メモを配置します。

## Development Stack / 開発方針

- Backend: Go / バックエンド: Go
- Frontend: React / Next.js / フロントエンド: React / Next.js
- AI / ML: Python / AI / ML: Python
- Database: PostgreSQL / データベース: PostgreSQL
- Containerization: Docker / コンテナ: Docker

## Current Status / 現在の状態

At this stage, the project structure and design documents are in place, while implementation work will be added in future steps.

現時点ではプロジェクト構成の雛形と設計ドキュメントが整っており、実装部分は今後追加予定です。

## Planned Work / 今後の実装予定

- Historical price data collection and storage / 株価データ取得と保存
- Technical indicator calculation / テクニカル指標の算出
- Similar pattern search / 類似パターン検索
- Training and inference integration for prediction models / 予測モデルの学習・推論連携
- API and UI integration / API と UI の統合

## Reference / 参考資料

- [docs/design.md](docs/design.md)

## License / ライセンス

This project follows the terms in [LICENSE](LICENSE).

このプロジェクトは [LICENSE](LICENSE) の内容に従います。
