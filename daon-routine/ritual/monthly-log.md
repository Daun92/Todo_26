# Monthly Log

월간 갱신 세션 결과 기록.

## 프로세스

1. 지난 4주 `weekly-log.md` 읽고 `memory/current.md`와 diff
2. 출력 3개:
   - current.md 추가·수정 후보
   - 졸업 후보 (`graduation-log.md` 이동 대상)
   - 원칙별 활성화 조건 점검 — 조건 없는 원칙 식별
3. 실제 갱신은 수동. diff만 제시
4. 갱신 후 2-step 동기화:
   1. `memory/current.md` 편집 + `graduation-log.md`로 졸업 패턴 이동
   2. claude.ai userMemories에 `memory_user_edits` 도구로 수동 반영

한 번에 하지 않으면 로컬과 claude.ai가 어긋남.

## 템플릿

```markdown
## YYYY-MM 월간 갱신

### current.md 추가·수정 후보
- {항목}

### 졸업 후보
- {항목} — 재발 없는 관찰 기간: {기간}

### 활성화 조건 점검
- {원칙} — 조건: {있음/없음, 내용}

### 실제 갱신 결과
- current.md 반영: {항목}
- graduation-log.md 이동: {항목}
- claude.ai userMemories 반영 완료: [ ]
```

---

<!-- 월간 엔트리 아래 누적 -->
