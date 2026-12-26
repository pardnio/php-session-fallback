# php-session-fallback - アーキテクチャ

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 全体像

```mermaid
graph TB
    A[呼び出し元] --> B[PD\Session コンストラクター]
    R[Redis クライアント 例: pardnchiu\RDB] --> B
    ENV[REDIS_HOST / PORT / PASSWORD] --> B
    B --> C{isConnected?}
    C -->|はい| D[PHP の redis save handler]
    C -->|いいえ| E[DOCUMENT_ROOT/storage/sessions]
    D --> F[session_start]
    E --> F
    F --> G[$_SESSION の読み書き]
```

## モジュール：Session

`PD\Session` は作成時に保存先を選んでセッションを開始します。他のメソッドは `$_SESSION` と PHP 標準のセッション関数を薄くラップしたものです。

```mermaid
graph TB
    subgraph Session
        INI[ini を適用: 7 日間の有効期間 / エラー表示] --> SW{isConnected?}
        SW -->|はい| RU[tcp:// URI を組み立て save_handler=redis を設定]
        SW -->|いいえ| DIR{ディレクトリを作成して書き込める?}
        DIR -->|いいえ| RET[セッションを開始せずに戻る]
        DIR -->|はい| FU[save_handler=files を設定]
        RU --> ST[session_start]
        FU --> ST
        ST --> API[set / get / delete]
        ST --> SEC[regenerateId / destroy]
        ST --> META[getId / getCreatedTime]
    end
```

## 状態遷移

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Active: コンストラクターの session_start
    Inactive --> Inactive: ディレクトリを利用できない
    Active --> Active: regenerateId（新しい ID、古いデータは削除）
    Active --> Destroyed: destroy
    Destroyed --> [*]
```

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
