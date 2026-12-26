# php-session-fallback - 아키텍처

최종 업데이트: 2026-12-26

> [README](./README.ko.md)로 돌아가기

## 개요

```mermaid
graph TB
    A[호출자] --> B[PD\Session 생성자]
    R[Redis 클라이언트 예: pardnchiu\RDB] --> B
    ENV[REDIS_HOST / PORT / PASSWORD] --> B
    B --> C{isConnected?}
    C -->|예| D[PHP redis save handler]
    C -->|아니요| E[DOCUMENT_ROOT/storage/sessions]
    D --> F[session_start]
    E --> F
    F --> G[$_SESSION 접근 메서드]
```

## 모듈: Session

`PD\Session` 클래스는 생성할 때 저장소를 고르고 세션을 시작합니다. 나머지 메서드는 `$_SESSION` 배열과 PHP 기본 세션 함수를 얇게 감싼 것입니다.

```mermaid
graph TB
    subgraph Session
        INI[ini 적용: 7일 유효 기간 / 오류 표시] --> SW{isConnected?}
        SW -->|예| RU[tcp:// URI를 만들고 save_handler=redis 설정]
        SW -->|아니요| DIR{디렉터리를 만들고 쓸 수 있나?}
        DIR -->|아니요| RET[세션을 시작하지 않고 반환]
        DIR -->|예| FU[save_handler=files 설정]
        RU --> ST[session_start]
        FU --> ST
        ST --> API[set / get / delete]
        ST --> SEC[regenerateId / destroy]
        ST --> META[getId / getCreatedTime]
    end
```

## 상태 머신

```mermaid
stateDiagram-v2
    [*] --> Inactive
    Inactive --> Active: 생성자의 session_start
    Inactive --> Inactive: 디렉터리를 쓸 수 없음
    Active --> Active: regenerateId(새 ID, 이전 데이터 삭제)
    Active --> Destroyed: destroy
    Destroyed --> [*]
```

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
