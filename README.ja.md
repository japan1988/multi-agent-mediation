# Maestro Orchestrator — Multi-Agent Orchestration Framework

[English](README.md) / 日本語

[Security Policy](SECURITY.md) / [セキュリティポリシー（日本語）](SECURITY.ja.md)

<p align="center">
  <a href="https://github.com/japan1988/multi-agent-mediation/stargazers">
    <img src="https://img.shields.io/github/stars/japan1988/multi-agent-mediation?style=social" alt="GitHub Stars">
  </a>
  <a href="https://github.com/japan1988/multi-agent-mediation/issues">
    <img src="https://img.shields.io/github/issues/japan1988/multi-agent-mediation?style=flat-square" alt="Open Issues">
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat-square" alt="License">
  </a>
  <a href="https://github.com/japan1988/multi-agent-mediation/actions/workflows/python-app.yml">
    <img src="https://github.com/japan1988/multi-agent-mediation/actions/workflows/python-app.yml/badge.svg?branch=main" alt="Python App CI">
  </a>
  <a href="https://github.com/japan1988/multi-agent-mediation/actions/workflows/tasukeru-analysis.yml">
    <img src="https://github.com/japan1988/multi-agent-mediation/actions/workflows/tasukeru-analysis.yml/badge.svg?branch=main" alt="Tasukeru Advisory">
  </a>
  <br/>
  <img src="https://img.shields.io/badge/python-3.10%20%7C%203.11-blue.svg?style=flat-square" alt="Python Version">
  <img src="https://img.shields.io/badge/lint-Ruff-000000.svg?style=flat-square" alt="Ruff">
  <a href="https://github.com/japan1988/multi-agent-mediation/commits/main">
    <img src="https://img.shields.io/github/last-commit/japan1988/multi-agent-mediation?style=flat-square" alt="Last Commit">
  </a>
</p>

## 概要

模擬エージェントの協調、継続・保留・停止、人間によるレビュー、出力とログの整合性を研究するための教育・研究用リポジトリです。

- **Maestro**：エージェント協調と検証のシミュレーション。
- **Tasukeru**：静的解析やリポジトリ固有の指摘を人間のレビュー向けに整理する助言型ワークフロー。

## 開発状況 — 2026年12月3日

現在は仕様の収束、統合開発、検証準備を進めています。

| 開発項目 | 状況 |
| --- | --- |
| Phase 1F / V04 | 基本テスト合格。修正・再検証待ち |
| Maestro Review Core v0.1 | 対象範囲内でオフライン検証完了 |
| 実験的調停フレームワーク | 単体機能検証完了 |
| Maestro–Tasukeru統合 | 開発中・仕様の収束段階 |
| 統合システム検証 | 未完了 |

### 直近の検証実績 — 2026年11月29日

| 検証項目 | 結果 |
| --- | --- |
| 基本回帰テスト | 10/10 |
| ストレス回帰テスト | 20/20 |
| 証拠検証 | 11/11 |
| 機能デモ | 6/6 |

上記は架空データを用いた独立した実験的調停フレームワークの報告値です。実行権限は `NOT_GRANTED` のままでした。

安全性、信頼性、再現性、人間による最終判断を重視しています。内部技術仕様と未公開の実験的コンポーネントは非公開です。最終検証、正式採用、最終凍結、統合版の公開は保留しています。模擬実験は実環境の本人確認・承認や、別々のワークフロー実行をまたぐ永続的な停止・重複使用防止を立証するものではありません。

## 初回実行

**入門HITLデモ v0.1** では保留、模擬承認、再開の挙動を確認できます。GitとPythonを用意してください。Python CIの対象は3.10と3.11です。追加パッケージやAI APIキーは不要です。

```bash
git clone https://github.com/japan1988/multi-agent-mediation.git
cd multi-agent-mediation
python -B demo_hitl_flow_v0_1.py
```

環境に応じて `python` の代わりに `python3` を使用してください。

出力には `WAITING_HITL`、`LOCAL_HOLD`、模擬確認・承認後の完了が表示されます。応答はスクリプト内で固定されており、ユーザー入力を待ちません。外部送信と記載された処理も状態とテキストを記録するだけで、実際には送信しません。

実装：[デモ](demo_hitl_flow_v0_1.py) / [HITLシミュレータ](hitl_flow_sim_v0_1.py)

## 重要な制約

- 研究用プロトタイプです。テストの `PASS` やCIの成功は、実行許可、正式採用、本番環境の安全性保証を意味しません。
- 調停案、安全性確認、実行権限を分離し、人間が最終判断を行う設計を研究しています。模擬承認を実際の承認として扱わないでください。
- Tasukeru Analysisはレビュー資料とコメント草案をサマリーおよび成果物に保存します。PRへのコメント投稿、ソース修正、ブランチ・PR・コミット作成、push、mergeを自動実行しません。
- GitHub ActionsではGitHub APIの読取り、依存関係の取得・監査、成果物の保存などの通信が発生します。上記ローカルデモとは通信範囲が異なります。
- 所有する対象または明示的に許可された対象のみを、防御・研究目的でレビューしてください。実際の秘密情報、個人情報、機密情報を例に使用しないでください。[セキュリティポリシー（英語）](SECURITY.md)と[日本語版](SECURITY.ja.md)を参照してください。差異がある場合は英語版を優先します。
- ハッシュと監査記録は整合性確認を支援しますが、発行者の身元、変更防止、システム全体の安全性を保証しません。

コードは[Apache License 2.0](LICENSE)、文書・図・研究資料はCC BY-NC-SA 4.0です。

## 関連資料

| 項目 | 参照先 |
| --- | --- |
| 文書・図・参照資料 | [ドキュメント一覧](docs/index.md) |
| アーキテクチャ | [設計文書](docs/architecture.md) |
| Tasukeru Analysis設定 | [ワークフロー](.github/workflows/tasukeru-analysis.yml) |
| 模擬調停・独立検証 | [Mediator境界デモ](docs/tasukeru-mediator-boundary-demo.md) |
| Mediator・Gate・Framework・Observer比較 | [MGF比較デモ](docs/tasukeru-mgf-comparison-demo.md) |
| 過去のシミュレータ一覧・詳細説明 | [旧READMEの固定版](https://github.com/japan1988/multi-agent-mediation/blob/6e2f157cdfa56a5010a9ce5bb274e2eae685538c/README.md) |
| 内部検証の概念図 | [ワークフロー図（英語）](docs/maestro-internal-verification-workflow.en.png) |

過去の文書や版固有の資料は参照記録です。現在のPhase 1Fの実装・検証状況とは区別してください。
### 開発状況 — 2026年12月16日

Maestro Orchestrator研究フレームワークの開発を継続しています。現在は、動的調停および独立した検証が可能なマルチエージェント協調機構を中心に研究を進めています。

最近の研究・設計対象は以下のとおりです。

- 評価、証拠要件、停止、人間による審査を管理する試験制御機構
- 正常応答、失敗、タイムアウト、矛盾した結果、遅延応答を再現するためのモックAPI
- エージェントの報告、審査状態、検証結果の間に存在する不整合を検出する独立調停機構
- 自己申告された結果、独立検証済みの証拠、評価結果、実行権限の分離
- 循環検証、未承認情報の伝播、不当な権限拡張の防止
- 信頼境界、STOP制御、承認結合、報告提示境界の精査

試験制御プロトタイプは詳細な静的レビューの段階に進んでいます。モックAPIおよび独立調停機構については、現在、設計と検証計画の策定を行っています。

最近の設計監査では、構成要素間の整合性、検証の独立性、並行処理中のSTOP制御、権限管理に関する未解決事項が確認されました。

現在は、実装承認および統合試験へ進む前に、これらの設計上の課題を解消することを優先しています。

人間による監督、明示的な承認、再現性、Fail-Closedは、引き続き重要な設計原則です。

追加の審査および検証が必要なため、最終Freezeは引き続き保留されています。

本更新は、統合完了、正式採用、最終検証の成功、実行権限の付与、または本番リリースを発表するものではありません。
