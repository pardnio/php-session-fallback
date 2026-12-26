최종 업데이트: 2026-12-26

> [!NOTE]
> 이 README는 [SKILL](https://github.com/agenvoy/skill-readme-generate)로 생성되었습니다.

> [!WARNING]
> **2026-10-30에 보관 처리되었습니다.** php-session-fallback은 더 이상 유지보수되지 않으며 최종 릴리스는 `1.0.0`입니다. `composer require pardnchiu/session` 명령은 계속 사용할 수 있지만 새 기능, 버그 수정, 보안 업데이트는 배포되지 않고 issue와 pull request도 더 이상 받지 않습니다.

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
<a href="../README.md">English</a> · <a href="./README.zh.md">繁體中文</a> · <a href="./README.ja.md">日本語</a> · <strong>한국어</strong> · <a href="https://php-session-fallback.pardn.io/ko/">문서</a>
</p>

***

> Redis 저장, 파일 자동 폴백, 세션 고정 공격 방지를 갖춘 PHP 세션 관리자

## 목차

- [기능](#기능)
- [아키텍처](#아키텍처)
- [라이선스](#라이선스)
- [Author](#author)

## 기능

> `composer require pardnchiu/session` · [전체 문서](./doc.ko.md)

- **Redis 우선, 파일 폴백** — Redis를 쓸 수 있을 때는 PHP 기본 세션을 Redis에 저장하고, 쓸 수 없을 때는 문서 루트 아래 storage/sessions에 저장합니다.
- **기본 세션과 호환** — save handler와 저장 경로만 바꾸므로 $_SESSION을 읽고 쓰는 기존 코드가 그대로 동작합니다.
- **7일 로그인 유지** — 쿠키 유효 기간과 가비지 컬렉션 기간을 모두 7일로 설정해 브라우저를 다시 시작해도 로그인이 유지됩니다.
- **세션 고정 공격 방지** — 메서드 하나로 세션 ID를 재생성하고 동시에 이전 세션 데이터를 삭제합니다.
- **생성 시각 기록** — 처음 조회할 때 세션 생성 시각을 기록하므로 일정 시간이 지난 로그인을 쉽게 만료시킬 수 있습니다.

## 아키텍처

> [전체 아키텍처](./architecture.ko.md)

```mermaid
graph TB
    A[new PD\Session] --> B{Redis에 연결됨?}
    B -->|예| C[save_handler = redis]
    B -->|아니요| D[save_handler = files]
    C --> E[session_start]
    D --> E
    E --> F[set / get / delete / regenerateId]
```

## 라이선스

이 프로젝트는 [MIT LICENSE](../LICENSE)로 배포됩니다.

## Author

Just [open an issue](https://github.com/pardnio/php-session-fallback/issues/new) to share an idea.

<a href="https://github.com/pardnio/php-session-fallback/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=pardnio/php-session-fallback&cache_bust=2026-12-26" alt="php-session-fallback contributors" />
</a>

***

©️ 2024 [邱敬幃 Pardn Chiu](https://www.linkedin.com/in/pardnchiu)
