最終更新：2026-12-26

> [!NOTE]
> この README は [SKILL](https://github.com/agenvoy/skill-readme-generate) によって生成されました。

> [!WARNING]
> **2026-10-30 にアーカイブしました。** php-session-fallback の保守は終了しています。最終リリースは `1.0.0` です。`composer require pardnchiu/session` は引き続き利用できますが、新機能、バグ修正、セキュリティ更新は公開されず、issue と pull request も受け付けません。

***

<p align="center">
<strong>SESSIONS THAT SURVIVE A REDIS OUTAGE!</strong>
</p>

<p align="center">
<a href="https://packagist.org/packages/pardnchiu/session"><img src="https://img.shields.io/packagist/v/pardnchiu/session?include_prereleases&style=for-the-badge" alt="Packagist"></a>
<a href="https://packagist.org/packages/pardnchiu/session"><img src="https://img.shields.io/packagist/dt/pardnchiu/session?include_prereleases&style=for-the-badge" alt="Downloads"></a>
<a href="https://packagist.org/packages/pardnchiu/session"><img src="https://img.shields.io/packagist/l/pardnchiu/session?include_prereleases&style=for-the-badge" alt="License"></a>
</p>

<p align="center">
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <strong>日本語</strong> · <a href="./README.ko.md">한국어</a> · <a href="https://php-session-fallback.pardn.io/ja/">ドキュメント</a>
</p>

***

> Redis への保存、ファイルへの自動フォールバック、セッション固定攻撃への対策を備えた PHP セッションマネージャー

## 目次

- [機能](#機能)
- [アーキテクチャ](#アーキテクチャ)
- [ライセンス](#ライセンス)
- [Author](#author)

## 機能

> `composer require pardnchiu/session` · [ドキュメント](./doc.ja.md)

- **Redis を優先し、ファイルに切り替え** — Redis を利用できる間は PHP 標準のセッションを Redis に保存し、利用できないときはドキュメントルート配下の storage/sessions に保存します。
- **標準セッションと互換** — 変更するのは save handler と保存先だけなので、$_SESSION を読み書きする既存のコードはそのまま動作します。
- **7 日間のログイン維持** — Cookie の有効期間とガベージコレクションの期間をどちらも 7 日に設定し、ブラウザーを再起動してもログインを維持します。
- **セッション固定攻撃への対策** — 1 つのメソッドでセッション ID を再生成し、同時に古いセッションデータを削除します。
- **作成時刻の記録** — 最初の参照時にセッションの作成時刻を記録するため、一定期間が過ぎたログインを簡単に失効させられます。

## アーキテクチャ

> [アーキテクチャの詳細](./architecture.ja.md)

```mermaid
graph TB
    A[new PD\Session] --> B{Redis に接続済み?}
    B -->|はい| C[save_handler = redis]
    B -->|いいえ| D[save_handler = files]
    C --> E[session_start]
    D --> E
    E --> F[set / get / delete / regenerateId]
```

## ライセンス

このプロジェクトは [MIT LICENSE](../LICENSE) で公開しています。

## Author

Just [open an issue](https://github.com/pardnio/php-session-fallback/issues/new) to share an idea.

<a href="https://github.com/pardnio/php-session-fallback/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/php-session-fallback&cache_bust=2026-12-26" alt="php-session-fallback contributors" />
</a>

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
