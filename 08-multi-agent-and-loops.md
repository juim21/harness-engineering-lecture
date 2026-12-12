# 8강. 멀티에이전트 분업 & 장기 자율 루프(Loop) 엔지니어링

> **한 줄 요약**: 에이전트 1명이 기획·탐색·구현·리뷰를 다 하면 컨텍스트가 금방 터집니다! **역할별 멀티에이전트 분업 + `git worktree` 병렬 작업 + 스스로 멈추는 안전한 장기 자율 루프(Loop)** 설계 원리를 배웁니다.

---

## 1. 멀티에이전트(Multi-Agent)는 언제 써야 진짜 효과가 있을까?

무작정 에이전트 5명을 띄운다고 5배 빨라지지 않습니다! 오히려 서로 같은 파일을 수정하다 **Git 충돌 지옥**이 터집니다.
**멀티에이전트가 압도적으로 강력한 딱 3가지 패턴**:

```mermaid
flowchart TB
    COORD["지휘자 (Coordinator / 메인 에이전트)<br/>작업 분배 & 최종 통합"]
    COORD --> R["탐색가 (Researcher)<br/>읽기 전용 · 코드베이스 조사"]
    COORD --> W1["작업자 1 (Worktree A)<br/>회원 API 구현"]
    COORD --> W2["작업자 2 (Worktree B)<br/>쿠폰 API 구현"]
    W1 --> REV["검증/리뷰어 (Reviewer)<br/>독립 컨텍스트 · diff 보안/버그 점검"]
    W2 --> REV
```

1. **탐색 격리 (Fan-out Research)**: 백엔드·프론트엔드·DB 스키마를 3명의 읽기 전용 서브에이전트가 동시에 조사해 요약만 보고!
2. **독립 기능 병렬 구현 (`git worktree` 활용 ⭐)**:
   - 에이전트 A와 B가 같은 폴더에서 파일을 고치면 서로 덮어씁니다!
   - **`git worktree`**로 브랜치별 독립 폴더를 하나씩 내어주면, 작업자 1은 `member/`를, 작업자 2는 `coupon/`을 **서로 간섭 0%로 동시에 개발하고 빌드·테스트**할 수 있습니다!
3. **작성자 ↔ 검증자 분리 (Generator-Evaluator)**: 구현 에이전트가 코드를 짜고, 별도 리뷰어 에이전트가 깨뜨릴 엣지 케이스만 공격적으로 찾아 다시 고치게 함!

---

## 2. 장기 자율 루프(Long-Running Loop) 설계의 3대 안전장치

밤새 테스트 50개를 고치거나 대규모 마이그레이션을 자율적으로 돌릴 때, **안전장치 없는 무한 루프는 밤새 API 요금 \$100를 태우고 코드를 망가뜨립니다!**

### 반드시 걸어야 할 3가지 제어 장치
1. **명확한 완료 판정 (Objective Exit Criteria)**: *"기분이 좋으면 끝"* ❌ → *"`./gradlew test` 종료 코드 `0` && `lint` 에러 `0`이면 즉시 종료!"* ✅
2. **예산 & 반복 상한 (Max Iterations / Budget Cap)**: 예) 최대 15회 반복 또는 최대 \$5 도달 시 강제 정지!
3. **무한 삽질 탐지 (Doom Loop Breaker)**: 같은 테스트가 **3번 연속 똑같은 에러로 실패**하면 혼자 계속 돌지 말고 즉시 멈추고 사람에게 보고(Escalation)!

---

## 🧪 직접 따라 치는 실습: `git worktree`로 병렬 작업 공간 만들고 정리하기

터미널에서 내 Git 레포에 독립된 병렬 작업 폴더를 만드는 명령어는 단 2줄입니다!

```bash
# 1. 메인 폴더는 그대로 두고, 옆에 coupon 기능 전용 독립 작업 폴더(worktree) 생성!
git worktree add ../beancafe-coupon -b feat/coupon

# 2. (이제 에이전트 A는 기존 폴더, 에이전트 B는 ../beancafe-coupon에서 충돌 없이 동시 작업!)

# 3. 작업 완료 & 머지 후 깔끔하게 worktree 삭제!
git worktree remove ../beancafe-coupon
```

---

## 🧪 3. 실전 Before vs After: Doom Loop(무한 삽질) 차단 로그

```text
[❌ Before — Stop Rule·예산 상한 없이 자율 루프 실행]
Iteration 1: ./gradlew test → Connection refused (로컬 DB 안 켜짐) → AI가 코드 수정 시도
Iteration 2: ./gradlew test → Connection refused → AI가 설정 파일 엉뚱하게 수정
...
Iteration 19: 여전히 Connection refused → API 비용 $18 소진 + 멀쩡한 코드 12개 망가짐!

[✅ After — 동일 에러 3회 중단(Circuit Breaker) + 예산 상한 적용]
Iteration 1: Connection refused (1/3)
Iteration 2: Connection refused (2/3)
Iteration 3: Connection refused (3/3) → 🛑 루프 즉시 강제 정지!
AI 보고: "동일한 DB 연결 오류가 3회 반복되어 중단했습니다.
          코드 버그가 아니라 로컬 PostgreSQL(5432) 미실행으로 추정됩니다. 확인 부탁드립니다."
```

---

## 🔥 4. 심화 (Deep Dive): Ralph Loop(외부 루프 패턴)과 상태 파일 핸드오프

- **문제**: 한 세션 안에서 루프를 30번 돌리면 20번째부터 컨텍스트가 꽉 차서 멍청해집니다(Context Rot).
- **해법 (외부 자율 루프 / Fresh-Context Loop)**:
  1. 진행 상태를 파일(`TASKS.md` + Git 커밋)에 저장합니다.
  2. 작업 1개 끝날 때마다 **에이전트 세션을 아예 종료하고, 완전히 깨끗한 새 세션으로 다시 시작**해 `TASKS.md`의 다음 미완료 체크박스를 집어 처리합니다!
  3. 이렇게 하면 10시간 동안 50개 작업을 돌려도 **항상 1턴째처럼 맑고 깨끗한 컨텍스트**로 최고 품질을 유지합니다!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. 멀티에이전트는 **독립된 탐색**, **`git worktree` 병렬 구현**, **작성자-리뷰어 분리**에 가장 강력하다.
2. 장기 자율 루프에는 반드시 **객관적 완료 조건 · 최대 반복/예산 상한 · 동일 에러 3회 중단(Escalation)** 3중 안전장치를 건다.
3. 아주 긴 작업은 한 대화창에서 계속 돌리지 말고 **파일(`TASKS.md`)에 상태를 남기고 새 깨끗한 세션으로 이어 달리는 외부 루프**가 훨씬 안정적이다.

### 퀴즈
1. **Q1**: 두 명의 코딩 에이전트가 서로 다른 기능을 동시에 구현할 때, 같은 폴더가 아니라 `git worktree`를 써야 하는 이유는?
2. **Q2**: 장기 자율 루프에서 "같은 에러가 3번 연속 발생하면 멈추고 사람에게 보고"하는 규칙이 왜 필수인가?

<details>
<summary>정답 및 해설 보기</summary>

1. 같은 작업 디렉토리를 공유하면 빌드 산출물, Git 브랜치, 파일 수정 내용이 서로 뒤섞이고 덮어씌워져 테스트가 깨지기 때문입니다. `git worktree`는 각 에이전트에게 독립된 브랜치와 폴더를 제공합니다.
2. LLM이 해결할 수 없는 환경 문제(예: DB 권한 없음, 요구사항 모순)에 걸렸을 때 **무한정 같은 시도를 반복하며 토큰 비용만 폭탄처럼 낭비하는 것(Doom Loop)**을 막기 위해서입니다!

</details>

---
👉 다음 강의: [9강. 대규모 코드베이스 통제 기술](./09-large-codebase-control.md)
