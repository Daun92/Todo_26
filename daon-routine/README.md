# daon-routine

Claude.ai 대화 아카이빙 + 주기적 리텐션·리추얼을 통한 userMemories 편향 교정 시스템.

상세 규격은 [daon-routine-setup.md](./daon-routine-setup.md) 참조.

## 이 디렉토리의 역할

**템플릿 레퍼런스**. 실제 운영 인스턴스는 `~/daon-routine/`.
템플릿 구조를 수정할 때 이 경로에서 편집, 운영 기록은 `~/daon-routine/`에 누적.

## 디렉토리

- `archive/YYYY-MM/` — 원본 대화 보존 (수시)
- `retention/signals.md` — 추출된 신호 누적 (주간)
- `retention/capability-evidence.md` — 작동 확인된 역량 (주간)
- `ritual/weekly-log.md` — 주간 판별 결과 (주간)
- `ritual/monthly-log.md` — 월간 판별 결과 (월간)
- `memory/current.md` — userMemories 수동 미러 (월간)
- `memory/graduation-log.md` — 졸업 패턴 보존 (월간)

## 현 단계

Phase 0 — 1주차. `archive/` 수동 운영으로 시작.

중간 목표: 3주차 말 `retention/signals.md`에 유효 판별된 신호 5개 이상 축적.
