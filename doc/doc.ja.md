# php-session-fallback - ドキュメント

最終更新：2026-12-26

> [README](./README.ja.md) に戻る

## 前提条件

- PHP 8.0 以上
- Composer
- Redis を使う場合：PHP の `redis` 拡張（`redis` セッション save handler を提供）と、パスワードを設定した Redis サーバー
- `isConnected()` を持つ Redis クライアントオブジェクト。例：[`pardnchiu/redis-cli`](https://github.com/pardnio/php-redis-cli) の `pardnchiu\RDB`
- ファイルを使う場合：`$_SERVER["DOCUMENT_ROOT"]/storage/sessions` を作成でき、書き込めること。Web アクセスは禁止します

## インストール

### Composer を使う

```bash
composer require pardnchiu/session
composer require pardnchiu/redis-cli
```

### ソースから取得する

```bash
git clone https://github.com/pardnio/php-session-fallback.git
cd php-session-fallback
composer install
```

Composer は両方のパッケージを abandoned と表示しますが、インストールは完了します。

パッケージは PSR-4 で `PD\` を `src/` に対応付けます。

## 設定

### 環境変数（Redis を使う場合）

| 変数 | 必須 | 説明 |
|----------|----------|-------------|
| `REDIS_HOST` | はい | Redis のホスト |
| `REDIS_PORT` | はい | Redis のポート |
| `REDIS_PASSWORD` | はい | Redis のパスワード。英字と数字だけを使います。パスワードのない Redis サーバーは拒否します |

save path は `tcp://<host>:<port>?auth=<password>&database=0&persistent=1` の形式で組み立てられます。

値は `$_ENV` から読み取られます。PHP に付属する `php.ini` ではこの変数が空のため、`variables_order = "EGPCS"` を設定するか、phpdotenv などのライブラリで `.env` ファイルを読み込んでください。変数が欠けると警告が出力され、その出力のためにセッションを開始できなくなります。

### コンストラクターが適用する ini 設定

| 設定 | 値 |
|---------|-------|
| `session.cookie_lifetime` | `604800`（7 日） |
| `session.gc_maxlifetime` | `604800`（7 日） |
| `display_errors` / `display_startup_errors` | `1` |
| `error_reporting` | `E_ALL` |
| `session.save_handler` | `redis` または `files` |
| `session.save_path` | Redis の URI または `DOCUMENT_ROOT/storage/sessions` |

本番環境でエラーを出力しない場合は、作成後に `display_errors` を上書きしてください。

### セッションファイルへの Web アクセスを禁止する

ファイルを使う場合、セッションはドキュメントルートの中に保存されます。Web サーバーでこのパスへのアクセスを禁止してください。nginx の例：

```nginx
location ^~ /storage/ {
    deny all;
}
```

## 使い方

### 基本

コンストラクターが `session_start()` を呼ぶため、何かを出力する前に作成してください。

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use PD\Session;
use pardnchiu\RDB;

$session = new Session(new RDB());

$session->set("user_id", 123);
$userId = $session->get("user_id");

$session->delete("user_id");
```

### 応用：ログイン、期限、ログアウト

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use PD\Session;
use pardnchiu\RDB;

$session = new Session(new RDB());
ini_set("display_errors", "0");

if (session_status() !== PHP_SESSION_ACTIVE) {
    http_response_code(503);
    error_log('[Unavailable] session: storage/sessions not writable');
    exit;
}

function login(Session $session, int $userId): void
{
    $session->regenerateId();
    $session->delete("created_time");
    $session->getCreatedTime();
    $session->set("user_id", $userId);
}

function logout(Session $session): void
{
    $session->destroy();
    $_SESSION = [];

    $params = session_get_cookie_params();
    setcookie(session_name(), "", [
        "expires" => time() - 3600,
        "path" => $params["path"],
        "domain" => $params["domain"],
        "secure" => $params["secure"],
        "httponly" => $params["httponly"],
        "samesite" => $params["samesite"],
    ]);
}

if (time() - $session->getCreatedTime() > 86400) {
    logout($session);
    header("Location: /login");
    exit;
}
```

ファイルを使う場合、ディレクトリを利用できないとコンストラクターはセッションを開始せずに戻ります。`session_status()` で確認してください。`destroy()` を呼んでも `$_SESSION` とブラウザーの Cookie は残るため、`logout()` で両方を消去します。

## API リファレンス

### Session

| メソッド | シグネチャ | 説明 |
|--------|-----------|-------------|
| コンストラクター | `__construct($REDIS_CLIENT = null)` | `$REDIS_CLIENT->isConnected()` の結果で Redis かファイルを選び、セッションを開始します。オブジェクトを必ず渡します |
| `set` | `set(string $key, mixed $value): void` | `$_SESSION[$key]` に書き込みます |
| `get` | `get(string $key): mixed` | `$_SESSION[$key]` を読み取ります。ない場合は `null` を返します |
| `delete` | `delete(string $key): void` | キーを 1 つ削除します |
| `destroy` | `destroy(): void` | `session_destroy()` を呼びます |
| `regenerateId` | `regenerateId(): void` | `session_regenerate_id(true)` を呼び、古いセッションを削除します |
| `getId` | `getId(): string` | 現在のセッション ID を返します |
| `getCreatedTime` | `getCreatedTime(): int` | `$_SESSION["created_time"]` を返します。最初の呼び出しで `time()` の値を保存します |

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
