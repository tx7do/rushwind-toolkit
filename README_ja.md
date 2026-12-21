<div align="center">

<img src="assets/logo/rushwind-icon.svg" alt="RushWind Toolkit" width="128">

# RushWind Toolkit

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Rust](https://img.shields.io/badge/Rust-1.81+-DEA584?logo=rust)](https://www.rust-lang.org/)
[![last commit](https://img.shields.io/github/last-commit/tx7do/rushwind-toolkit?label=last%20commit&color=8A8A2E)](https://github.com/tx7do/rushwind-toolkit/commits)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-2EA043)](https://github.com/tx7do/rushwind-toolkit/pulls)
[![CI](https://github.com/tx7do/rushwind-toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/tx7do/rushwind-toolkit/actions/workflows/ci.yml)

[中文](./README.md) | [English](./README_en.md) | **日本語**

**RushWind エコシステムのツールキット——`rush` CLI + `rush-gen` コアライブラリ + `rush-ui` デスクトップシェル。**

</div>

---

[RushWind](https://github.com/tx7do/rushwind)（Rust 製マイクロサービス
フレームワーク）と
[rushwind-admin](https://github.com/tx7do/rushwind-admin)（契約駆動の管理
画面スキャフォールド）の開発チェーンには、実際に存在し、かつ RushWind 側に
対になるものがないギャップがあります。本リポジトリはその部分だけを埋め、
万能箱にはしません：

- **フレームワーク側の生成は繰り返さない**：契約とルートの生成はすでに
  `build.rs` の rushwind-gen-http が担っています（proto を入力すると、ルート
  テーブル・エラーマッピング・サービストレイトが出力される。手書きルートはゼロ）；
- **cargo エコシステムは繰り返さない**：watch とクロスコンパイルは既存ツールに任せます。

本リポジトリが埋めるギャップ：

- **エンティティのバックエンド全チェーン生成**——
  [`rush gen entity`](./docs/rush-gen-entity.md)（中国語）：proto 二面 + SeaORM
  エンティティ + repo + service 実装 + 登録点 + マニフェスト再構築。一コマンドで
  コンパイル可能な骨格を手に入れます；
- **フロントエンド CRUD ページ群生成**——
  [`rush gen pages`](./docs/rush-gen-pages.md)（中国語）：React / Vben / Element
  の三スタック。テンプレートは各スタックの実在ページチェーンを基準にします；
- **周辺の一式**：下流接管（[adopt](./docs/rush-adopt.md)（中国語））、契約
  マニフェスト（[manifest](./docs/rush-manifest.md)（中国語））、データベース
  内省（[db-pull](./docs/rush-db-pull.md)（中国語））、プロジェクト
  スキャフォールド（[new](./docs/rush-new.md)（中国語））、差分テストベッド
  （[testbed](./docs/rush-testbed.md)（中国語））、環境チェック
  （[doctor](./docs/rush-doctor.md)（中国語））。

## インストール

```shell
cargo install --git https://github.com/tx7do/rushwind-toolkit rush-cli
```

## クイックスタート

**一分でスキャフォールドを体験**（memory 変体、外部依存ゼロ）：

```shell
rush new my-server && cd my-server && cargo run
# プロンプトに従って curl /health、/wired、/items
```

**rushwind-admin 下流リポジトリで一エンティティの全チェーン生成**
（バックエンド + フロントエンド + メニュー）：

```shell
rush gen entity widget --field code:string --field label:string --code-field code
rush gen pages widget
```

各コマンドの意味論・生成物一覧・注意事項は[コマンド文書](#コマンド)（中国語）へ。

## コマンド

| コマンド | 説明 |
|:---|:---|
| [`rush adopt`](./docs/rush-adopt.md) | rushwind-admin スナップショットを「上流ミラー」から下流自有リポジトリへ接管（双 MANIFEST 再構築 + CI 同期ゲートの剥離） |
| [`rush manifest`](./docs/rush-manifest.md) | proto と react の二同期面の sha256 マニフェストを検証 / 再構築 / watch |
| [`rush db-pull`](./docs/rush-db-pull.md) | 配備 DB に繋いでスキーマを内省し、`.rush/*.json` エンティティ仕様を逆引き |
| [`rush gen entity`](./docs/rush-gen-entity.md) | ドメインエンティティのバックエンド全チェーン生成（proto 二面 + エンティティ + repo + service + 登録） |
| [`rush gen pages`](./docs/rush-gen-pages.md) | フロントエンド CRUD ページ群生成（React / Vben / Element 三スタック） |
| [`rush gen undo`](./docs/rush-gen-undo.md) | 仕様ファイルに沿って一エンティティの全生成物をロールバック（DB テーブルは触らない） |
| [`rush new`](./docs/rush-new.md) | 新プロジェクト・スキャフォールド（memory / sqlite / postgres 三変体 + 外部テンプレートの全ツリーコピー） |
| [`rush testbed`](./docs/rush-testbed.md) | 差分テストベッドのオーケストレーションと JSONL レポート要約（docker は決して代起動しない） |
| [`rush doctor`](./docs/rush-doctor.md) | 環境チェック：ツールキット全チェーンの外部依存を一発で探明 |

グローバル `--json`：全レポートを JSON で出力、機械可読。

## リポジトリ構成

```
rushwind-toolkit/
├── crates/
│   ├── rush-cli/     # `rush` 実行可能エントリ（clap コマンド面）
│   └── rush-gen/     # コアライブラリ：adopt + マニフェスト双アルゴリズム + エンティティ/ページ生成 + スキャフォールド + テストベッド
├── apps/
│   └── rush-ui/      # デスクトップシェル（Tauri 2、同プロセスで rush-gen を直呼び；workspace exclude）
└── docs/             # コマンド別詳細文書（上表のリンク、中国語）
```

コアライブラリと CLI は分離：`rush-ui` デスクトップシェルは CLI を経由せず
`rush-gen` を直接再利用します。

## 関連リポジトリ

- [rushwind](https://github.com/tx7do/rushwind) — Rust マイクロサービスフレームワーク本体
- [rushwind-admin](https://github.com/tx7do/rushwind-admin) — 契約駆動の管理画面スキャフォールド

## ライセンス

[MIT](./LICENSE)

<div align="center">

**其疾如風。**——『孫子兵法』軍争篇

</div>
