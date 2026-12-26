# php-session-fallback - 문서

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 사전 요구 사항

- PHP 8.0 이상
- Composer
- Redis 사용 시: PHP `redis` 확장(`redis` 세션 save handler 제공)과 비밀번호를 설정한 Redis 서버
- `isConnected()` 메서드가 있는 Redis 클라이언트 객체. 예: [`pardnchiu/redis-cli`](https://github.com/pardnio/php-redis-cli)의 `pardnchiu\RDB`
- 파일 사용 시: `$_SERVER["DOCUMENT_ROOT"]/storage/sessions` 폴더를 만들고 쓸 수 있어야 하며 웹 접근은 막아야 합니다

## 설치

### Composer 사용

```bash
composer require pardnchiu/session
composer require pardnchiu/redis-cli
```

### 소스에서 설치

```bash
git clone https://github.com/pardnio/php-session-fallback.git
cd php-session-fallback
composer install
```

Composer는 두 패키지를 abandoned로 표시하지만 설치는 완료됩니다.

패키지는 PSR-4로 `PD\` 네임스페이스를 `src/` 폴더에 연결합니다.

## 설정

### 환경 변수(Redis 사용 시)

| 변수 | 필수 | 설명 |
|----------|----------|-------------|
| `REDIS_HOST` | 예 | Redis 호스트 |
| `REDIS_PORT` | 예 | Redis 포트 |
| `REDIS_PASSWORD` | 예 | Redis 비밀번호. 영문자와 숫자만 사용합니다. 비밀번호가 없는 Redis 서버는 연결을 거부합니다 |

save path는 `tcp://<host>:<port>?auth=<password>&database=0&persistent=1` 형식으로 만들어집니다.

값은 `$_ENV` 배열에서 읽습니다. PHP에 포함된 `php.ini` 파일로는 이 배열이 비어 있으므로 `variables_order = "EGPCS"` 값을 설정하거나 phpdotenv 같은 라이브러리로 `.env` 파일을 읽으세요. 변수가 없으면 경고가 출력되고, 그 출력 때문에 세션을 시작할 수 없습니다.

### 생성자가 적용하는 ini 설정

| 설정 | 값 |
|---------|-------|
| `session.cookie_lifetime` | `604800`(7일) |
| `session.gc_maxlifetime` | `604800`(7일) |
| `display_errors` / `display_startup_errors` | `1` |
| `error_reporting` | `E_ALL` |
| `session.save_handler` | `redis` 또는 `files` |
| `session.save_path` | Redis URI 또는 `DOCUMENT_ROOT/storage/sessions` |

운영 환경에서 오류를 출력하지 않으려면 생성 후 `display_errors` 값을 덮어쓰세요.

### 세션 파일에 대한 웹 접근 차단

파일을 사용할 때 세션은 문서 루트 안에 저장됩니다. 웹 서버에서 이 경로에 대한 접근을 막으세요. nginx 예:

```nginx
location ^~ /storage/ {
    deny all;
}
```

## 사용법

### 기본

생성자가 `session_start()` 함수를 호출하므로 어떤 내용이든 출력하기 전에 만드세요.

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

### 고급: 로그인, 만료, 로그아웃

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

파일을 사용할 때 디렉터리를 쓸 수 없으면 생성자는 세션을 시작하지 않고 반환합니다. `session_status()` 함수로 확인하세요. `destroy()` 호출 후에도 `$_SESSION` 배열과 브라우저 쿠키는 남으므로 `logout()` 함수가 둘 다 지웁니다.

## API 레퍼런스

### Session

| 메서드 | 시그니처 | 설명 |
|--------|-----------|-------------|
| 생성자 | `__construct($REDIS_CLIENT = null)` | `$REDIS_CLIENT->isConnected()` 결과로 Redis 또는 파일을 고르고 세션을 시작합니다. 객체를 반드시 전달해야 합니다 |
| `set` | `set(string $key, mixed $value): void` | `$_SESSION[$key]` 값을 씁니다 |
| `get` | `get(string $key): mixed` | `$_SESSION[$key]` 값을 읽습니다. 없으면 `null` 값을 반환합니다 |
| `delete` | `delete(string $key): void` | 키 하나를 삭제합니다 |
| `destroy` | `destroy(): void` | `session_destroy()` 함수를 호출합니다 |
| `regenerateId` | `regenerateId(): void` | `session_regenerate_id(true)` 함수를 호출하고 이전 세션을 삭제합니다 |
| `getId` | `getId(): string` | 현재 세션 ID를 반환합니다 |
| `getCreatedTime` | `getCreatedTime(): int` | `$_SESSION["created_time"]` 값을 반환합니다. 첫 호출에서 `time()` 값을 저장합니다 |

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
