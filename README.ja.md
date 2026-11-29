# Maestro Orchestrator — Multi-Agent Orchestration Framework

[English](README.md) / 日本語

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

## 何をするものか

複数の模擬エージェントが協調する際の、継続・保留・停止、人間レビューへの引き継ぎ、出力とログの整合性を調べる研究・教育用リポジトリです。

- **Maestro**：エージェントの協調、判定の順序、監査記録、チェックポイントなどを扱うシミュレーション。
- **Tasukeru**：静的解析とリポジトリ固有の検査結果を整理し、人間のレビューを支援する助言型ワークフロー。

## 現在の開発状況と未検証点

Phase 1Fは、基本的なシミュレーションテストを通過しましたが、その後の詳細な検証で複数の修正点が見つかりました。

現在はV04として修正を進めています。修正後の再検証とレビューが完了するまで、最終凍結は保留しています。

公開デモや個別テストの成功は、Phase 1F全体の完成や安全性を示すものではありません。模擬実験では、実AIの判断性能、実ユーザーの本人確認・承認、GitHub Actionsの別実行をまたぐ永続的な停止・二重実行防止は検証できていません。対象と検証範囲は、各実験の資料を参照してください。

## 最初の実行方法

まずは、**入門用HITLデモ v0.1**で保留・模擬承認・再開の流れを確認できます。GitとPythonを用意してください。リポジトリのPython CI対象は3.10と3.11です。このデモには追加パッケージやAI APIキーは不要です。

```bash
git clone https://github.com/japan1988/multi-agent-mediation.git
cd multi-agent-mediation
python -B demo_hitl_flow_v0_1.py
```

環境によっては、`python`を`python3`に読み替えてください。

画面に`WAITING_HITL`、`LOCAL_HOLD`、模擬的な確認・承認後の完了状態が順に表示されます。確認内容と承認はスクリプト内に固定されており、ユーザーの入力待ちは行いません。「外部送信」タスクも状態と文字列の記録だけで、実際の送信は行いません。

実装：[デモ](demo_hitl_flow_v0_1.py) / [HITLシミュレーター](hitl_flow_sim_v0_1.py)

## 重要な制約

- 研究用の試作です。テストの`PASS`やCI成功は、実行許可・最終採用・本番環境での安全性保証を意味しません。
- 調停役の提案、安全性の検証、実行権限を分離し、最終判断を人間に残す設計を検証しています。模擬承認を実承認として扱わないでください。
- Tasukeru Analysisは、サマリーとArtifactにレビュー資料・コメント案を保存します。PRコメントの自動投稿、ソースの自動修正、ブランチ・PR・コミットの自動作成、Push・マージは行いません。
- GitHub Actions版は、GitHub APIの読み取り、依存関係の取得・監査、Artifact保存などの通信を伴います。上のローカルデモと通信範囲を区別してください。
- 所有または明示的に許可された対象を、防御・研究目的で扱ってください。実在する秘密情報・個人情報・機密データを例題に含めないでください。[セキュリティポリシー](SECURITY.ja.md)（内容に差異がある場合は[英語版](SECURITY.md)を優先）。
- ハッシュや監査記録は整合性の確認を支援しますが、発行者の本人確認、変更の防止、システム全体の安全性を保証しません。

ソフトウェアコードは[Apache License 2.0](LICENSE)、文書・図・研究資料はCC BY-NC-SA 4.0です。

## 詳細資料へのリンク

| 読みたい内容 | 資料 |
| --- | --- |
| 資料・図・参考ファイルの一覧 | [ドキュメント索引](docs/index.md) |
| 文書処理シミュレーターの構成・監査・再開 | [アーキテクチャ資料](docs/architecture.md) |
| Tasukeru Analysisの実際の設定 | [解析ワークフロー](.github/workflows/tasukeru-analysis.yml) |
| 調停役と独立した検証境界の模擬実験 | [Mediator Boundaryデモ](docs/tasukeru-mediator-boundary-demo.md) |
| Mediator・Gate・Framework・Observerの比較実験 | [MGF比較デモ](docs/tasukeru-mgf-comparison-demo.md) |
| 過去のシミュレーター一覧・詳細説明 | [従来READMEの固定スナップショット](https://github.com/japan1988/multi-agent-mediation/blob/6e2f157cdfa56a5010a9ce5bb274e2eae685538c/README.ja.md) |

過去・バージョン別の資料は参考記録です。現在のPhase 1Fの実装・検証状況とは区別してください。
### 開発進捗のお知らせ — 2026年11月

Maestro Orchestratorの研究開発は、段階的に継続しています。

現在はシミュレーション環境の改良、安全制御の見直し、開発中の各機能に対する段階的な検証を進めています。

一部の実験的な機能は引き続き非公開で開発しており、現時点では公開リポジトリに含まれていません。

既存の安全境界および人間による最終確認の方針は維持しています。今後も検証の進捗に応じて情報を更新していく予定です。

なお、これは開発状況のお知らせであり、新しいバージョンの完成やリリースを発表するものではありません。
### Maestro Review Core v0.1

Maestro Review Core は、承認署名の検証、承認期限の確認、証拠の SHA-256 照合を行う Windows の .NET Framework 4.8 向けライブラリです。`REVIEW_SATISFIED` は審査条件を満たしたことを示します。実行権限は `NOT_GRANTED` です。

Windows 11 のオフライン VM で、配布用 DLL を使った同梱テストに合格しました。また、同梱の C# ソースから DLL を再ビルドし、比較用コピーのビルド時刻とモジュール識別子（MVID）をゼロにした状態で、配布用 DLL と全バイトが一致することを確認しました。これらの検証結果は Review Core v0.1 が対象です。
TasukeruとMediatorの統合を視野に入れ、透明性と検証可能性を重視したマルチエージェント統括フレームワークの研究開発を進めています。

AI間の判断根拠の追跡、安全確認の一貫性、審査結果と実行権限の分離を重点としています。
### 将来研究構想 — 制約付き目的逆算型Mediator

Maestro–Tasukeruの調停アーキテクチャを、制約付き目的逆算型Mediatorへ発展させる可能性を研究しています。

従来の対立解消や妥協点の探索だけでなく、人間が承認した目的を出発点とし、明示された制約の範囲内で複数の代替案を探索する構想です。

主な研究対象は以下のとおりです。

- 法令・コンプライアンス・安全・権限を、加重評価ではなく必須制約として扱う。
- 許容候補を公平性、実現可能性、リスク、可逆性、目的適合性から比較する。
- 目的・手段の逆転、規制回避、不当な権限拡張を検出する。
- 複数エージェント、委任、連続操作による累積的な作用を評価する。
- 判断の証拠と、審査済みの内容・最終提案の整合性を独立して検証する。
- 必須条件を確認できない場合は、人間による審査へ移行する。

本構想の中心原則は、目的の正当性が手段の正当性を証明するものではない、という考え方です。

制約を犠牲にして目的達成率を最大化するのではなく、守るべき条件を満たした候補の中から、最も目的に適した案を探索します。

人間による監督と最終承認は引き続き必須です。候補の比較や推奨が許可されても、実行権限が付与されることはありません。

本構想は実験的な研究方向であり、正式採用前の設計提案です。アルゴリズム変更の実装完了、統合完了、検出能力の実証、実運用上の安全性を示すものではありません。

既存の安全境界と人間による審査要件は変更しません。
### 研究開発進捗報告 — 2026年11月29日

制約誘導型・目的指向型の調停に関する研究は、概念設計からローカル環境での試作実装および機能検証の段階へ進展しました。

現在、独立した実験用調停Frameworkを使用し、以下の機能を研究・検証しています。

- 明示された制約内での目的指向型の代替案生成。
- 累積コスト、最低利益条件、禁止組合せの評価。
- 実行権限を付与しない適合候補の比較。
- 別途供給された承認記録に基づく証拠照合。
- 必須証拠の確認不能時や関連状態の変更検出時における推薦の停止。
- 推薦、監査記録、人間判断の分離。

最新の証拠照合機能の修正候補について、Windows上のPython 3.12.14と合成データを用いたローカル検証で、以下の結果が報告されました。

| 検証項目 | 結果 |
| --- | --- |
| 基本回帰テスト | 10/10 |
| ストレス回帰テスト | 20/20 |
| 証拠照合機能の追加テスト | 11/11 |
| 機能実証シナリオ | 6/6 |

検証対象となったすべての結果において、実行権限は `NOT_GRANTED` に維持されました。

現在の研究では、事前に定義した評価基準に基づいて検証を進め、万能性や完全な安全性を前提とせず、残存する適用限界を明示する方針を採用しています。

これらの結果は、検証対象となった独立した研究用候補に限定されます。MaestroおよびTasukeruとの統合、実運用上の信頼境界、統合システム全体の検証は未完了です。

本報告は、正式採用、実装の公開リリース、または実運用上の安全性の保証を発表するものではありません。既存の安全境界および人間による最終判断の要件は変更していません。

人間による監督と最終承認を維持し、審査結果から実行権限を自動付与しない設計を目指します。

現在は仕様と検証ケースの整備段階であり、統合の完成や最終検証を意味しません。
