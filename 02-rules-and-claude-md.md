# 2강. 에이전트가 진짜 지키는 규칙 (`CLAUDE.md` / `AGENTS.md`)

> **한 줄 요약**: `CLAUDE.md`에 규칙을 500줄씩 백과사전처럼 적어두면 에이전트는 반도 안 지킵니다! **짧고, 명령형이고, 검증 명령어가 포함된 80줄 이내의 '살아있는 규칙'**을 설계하고, 지킬 수밖에 없게 만드는 비결을 배웁니다.

---

## 1. 왜 `CLAUDE.md`를 정성껏 썼는데 에이전트가 자꾸 어길까?

### ❌ 실패하는 규칙 파일의 3가지 패턴
1. **백과사전형 (500줄 이상)**: 모든 도메인 설명과 역사를 다 적어둠 → 컨텍스트만 잡아먹고 핵심 금지사항이 묻힘!
2. **추상적 잔소리형**: *"깔끔한 코드를 작성하세요"*, *"성능을 고려하세요"* → AI에겐 아무 의미 없는 말!
3. **말로만 하는 스타일 규칙**: *"들여쓰기는 스페이스 4칸, 세미콜론 필수, import 정렬해"* → 이런 건 LLM에게 부탁하지 말고 **포매터/린터(Spotless, Prettier, Checkstyle)**가 자동으로 고치게 하세요!

---

## 2. ✅ 에이전트가 100% 지키는 `CLAUDE.md` 작성 5원칙

1. **길이는 60~120줄 이내로 압축** (길어지면 `docs/`로 빼고 링크만 남긴다!)
2. **가장 먼저 '검증 명령어'를 맨 위에 배치**: 빌드, 테스트, 린트 명령어를 복붙 가능하게 명시!
3. **구체적인 금지사항(`NEVER`)과 필수사항(`ALWAYS`) 구분**:
   - ❌ *"예외 처리를 잘하세요"*
   - ✅ *"커스텀 예외는 반드시 `RuntimeException`을 상속하고, 컨트롤러에서 JPA `@Entity`를 직접 반환하지 마라 (항상 `record` DTO 사용)."*
4. **계층적 규칙 배치 (Directory Scoping)**:
   - 루트 `CLAUDE.md`: 프로젝트 전체 공통 규칙
   - `frontend/CLAUDE.md`, `backend/CLAUDE.md`: 해당 폴더 작업을 할 때만 자동으로 로드!
5. **실수 기반 업데이트**: 에이전트가 실제로 실수한 것만 딱 1줄씩 추가! (추측으로 미리 100줄 쓰지 마라!)

---

## 🧪 직접 따라 치는 실습: 내 Spring Boot 프로젝트용 `CLAUDE.md` (또는 `AGENTS.md`) 작성하기

> 📁 파일 위치: 프로젝트 루트 `CLAUDE.md` (도구에 따라 `AGENTS.md`, `.gemini/GEMINI.md`로도 동일하게 활용!)

```markdown
# BeanCafe Backend Project Rules

## 1. Tech Stack
- Java 21, Spring Boot 3.x, Spring Data JPA, Gradle, H2/MySQL

## 2. Essential Commands (수정 후 반드시 실행!)
- Build & Test: `./gradlew test`
- Single Test: `./gradlew test --tests "com.beancafe.web.menu.MenuControllerTest"`

## 3. Architecture & Coding Rules
- ALWAYS use constructor injection (`private final` + `@RequiredArgsConstructor`). NEVER use field injection (`@Autowired` on fields).
- ALWAYS return Java `record` DTOs from `@RestController`. NEVER expose JPA `@Entity` directly.
- ALWAYS set `fetch = FetchType.LAZY` on `@ManyToOne` and `@OneToOne`.
- ALWAYS inherit custom business exceptions from `RuntimeException`.
- NEVER use `@Setter` on `@Entity`; expose intention-revealing domain methods (e.g., `usePoint()`, `cancel()`).

## 4. Safety & Workflow
- NEVER modify `application-prod.yml` or commit `.env` files.
- Before modifying more than 3 files, write a short plan and confirm assumptions.
- A task is NOT done until `./gradlew test` passes with 0 failures.

## 5. Detailed Docs (필요할 때만 읽을 것)
- API conventions: `docs/api-conventions.md`
- Domain ERD: `docs/erd.md`
```

---

## 🧪 3. 실전 Before vs After: `CLAUDE.md` 한 장의 차이 (실제 세션 로그)

```text
[❌ Before — CLAUDE.md 없이 요청]
나: 주문 서비스에 새 할인 정책 적용해줘.
AI: (OrderServiceImpl.java를 열고)
    @Autowired private RateDiscountPolicy discountPolicy;   // 필드 주입 + 구체 클래스 의존!
    "수정했습니다! 테스트는 생략했습니다."
→ DIP 위반 + 필드 주입 + 컴파일 확인도 안 됨.

[✅ After — 60줄 CLAUDE.md 적용 후 동일 요청]
나: 주문 서비스에 새 할인 정책 적용해줘.
AI: (CLAUDE.md 규칙 확인 → 생성자 주입 + 인터페이스 의존 + 테스트 필수!)
    private final DiscountPolicy discountPolicy;
    → ./gradlew test --tests "*OrderServiceTest" 실행 → BUILD SUCCESSFUL (4 tests passed)
    "수정 및 단위 테스트 4건 통과 확인 완료했습니다."
```

---

## 🔥 4. 심화 (Deep Dive): "말(Instruction)"을 "기계적 제약(Constraint)"으로 승격하라!

하네스 엔지니어링의 가장 중요한 철학입니다!
- **약한 하네스 (지시문 의존)**: `CLAUDE.md`에 *"필드 주입(`@Autowired`) 쓰지 마!"*라고 글로만 적음 → 10번 중 1번은 AI가 깜빡하고 어김!
- **강한 하네스 (제약 전환)**: ArchUnit 테스트나 Checkstyle 린트 규칙으로 **"필드 주입이 발견되면 `./gradlew test`가 빨간불 실패"**하도록 코드로 박아둠! → AI가 실수해도 테스트 실패 로그를 보고 **스스로 고칠 수밖에 없음 (준수율 100%)!**

> 💡 **규칙 승격 사다리**:
> 1단계: 채팅으로 말함 (이번 한 번만 기억)
> 2단계: `CLAUDE.md`에 적음 (매 세션 기억, ~90% 준수)
> 3단계: **린트 / ArchUnit / 테스트 / Hook으로 자동 검사** (100% 강제!)

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. `CLAUDE.md`는 백과사전이 아니라 **60~120줄의 핵심 네비게이션 + 검증 명령어 + 구체적 금지사항**이어야 한다.
2. 포매팅·린트 같은 기계적 규칙은 말로 적지 말고 자동화 도구에 넘겨라.
3. 반복되는 실수는 지시문에서 멈추지 말고 **테스트/린트/Hook 제약으로 승격**시켜 100% 강제한다.

### 퀴즈
1. **Q1**: `CLAUDE.md`에 프로젝트의 모든 API 명세서 500줄을 통째로 복사해 넣으면 왜 오히려 에이전트 성능이 떨어질까?
2. **Q2**: "들여쓰기 4칸" 같은 코드 포매팅 규칙은 `CLAUDE.md`에 길게 적는 것보다 어떻게 처리하는 것이 하네스 관점에서 더 좋은가?

<details>
<summary>정답 및 해설 보기</summary>

1. 모든 턴마다 500줄이 컨텍스트를 차지해 **토큰 비용이 급증하고, 정작 중요한 규칙이 파묻히는 Context Rot(컨텍스트 부패)**가 발생하기 때문입니다. 상세 문서는 `docs/`로 빼고 파일 경로만 링크하세요!
2. Prettier, Spotless, Checkstyle 같은 **자동 포매터/린터를 Hook이나 빌드 명령에 연결**해 기계적으로 강제하는 것이 100% 정확하고 토큰도 아낍니다!

</details>

---
👉 다음 강의: [3강. Skill · 서브에이전트 · MCP와 최소 권한 설계](./03-skills-mcp-permissions.md)
