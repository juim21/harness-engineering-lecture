# 9강. 대규모 코드베이스 통제 기술

> **한 줄 요약**: 파일 10개짜리 토이 프로젝트에서는 AI가 천재처럼 보이지만, 파일 3,000개짜리 실무 레포에서는 금방 길을 잃고 엉뚱한 공용 모듈을 건드립니다! **대규모 코드베이스를 에이전트가 읽기 쉽고 망가뜨릴 수 없게 만드는 구조적 통제 기술**을 배웁니다.

---

## 1. 대규모 레포에서 에이전트가 헤매는 3가지 이유

1. **지도가 없다**: *"주문 취소 로직이 어디 있지?"* → 파일 3,000개를 무작정 뒤지다 컨텍스트가 꽉 참!
2. **비슷한 패턴이 3가지 버전으로 공존**: 옛날 코드(MyBatis)와 새 코드(JPA)가 섞여 있는데 표시가 없어서 AI가 **옛날 레거시 패턴을 보고 따라 짬!** 💥
3. **수정 영향 범위(Blast Radius)가 안 보임**: 공용 유틸 함수 1줄 고쳤는데 15개 모듈이 연쇄적으로 깨짐!

---

## 2. 대규모 레포를 통제하는 4가지 하네스 장치

### 장치 1: `ARCHITECTURE.md` (코드베이스 지도 + 레거시 경고판!)
```markdown
# Architecture Map
- `src/main/java/com/company/order/`  : [신규 표준] JPA + record DTO 사용 (여기를 참고할 것!)
- `src/main/java/com/company/legacy/` : [⚠️ 레거시 동결] 옛날 MyBatis 코드. 신규 기능 작성 시 절대 참고/복사 금지!
- `src/main/java/com/company/common/` : 공용 모듈. 수정 시 반드시 전체 테스트 실행 및 사전 승인 필수!
```
> 💡 **"어디를 참고해야 하는지(Golden Path)"**와 **"어디를 절대 따라 하지 말아야 하는지(Legacy)"** 딱 두 줄만 적어줘도 AI 품질이 수직 상승합니다!

### 장치 2: 아키텍처 경계 자동 검사 (ArchUnit / ESLint Boundaries)
- 말로 *"Controller에서 Repository 직접 부르지 마!"* 하지 말고, **ArchUnit 테스트 10줄**로 박아두세요!
  - `OrderController → OrderRepository` 직접 의존 시 **`./gradlew test` 즉시 실패!**
  - 대규모 레포일수록 **경계 위반을 기계가 자동으로 막아주는 구조**가 생명을 구합니다!

### 장치 3: 빠른 피드백을 위한 '모듈/타겟 테스트' 명령 제공
- 대규모 레포에서 전체 테스트가 10분 걸리면 에이전트가 수정 1번마다 10분씩 기다립니다!
- `CLAUDE.md`에 **변경한 도메인만 3초 만에 돌리는 부분 테스트 명령어**를 명시하세요:
  - `./gradlew :order-service:test -q` (작업 중 빠른 루프!)
  - `./gradlew test -q` (PR 올리기 직전 최종 전체 검사!)

### 장치 4: 파일 길이와 모듈 경계 관리 ("Agent-Readability")
- 2,000줄짜리 거대한 `OrderService.java` 1개는 사람도 싫지만 **AI 에이전트에게는 최악의 적**입니다! (파일 하나 읽는 데 컨텍스트 폭탄 + 수정 시 실수 확률 급증!)
- **에이전트 친화적 코드 = 사람이 읽기 좋은 코드!**
  - 한 파일 300줄 이내, 명확한 도메인별 패키지 분리(`member/`, `order/`, `coupon/`), 강한 정적 타입(Java/TypeScript)이 AI 생산성도 가장 높여줍니다!

---

## 🧪 직접 따라 치는 실습: 스프링 프로젝트에 ArchUnit 경계 가드레일 맛보기

> `build.gradle`에 `testImplementation 'com.tngtech.archunit:archunit-junit5:1.3.0'` 추가 후, 아래 테스트 하나로 **"컨트롤러가 리포지토리를 직접 부르는 실수"**를 영구 차단할 수 있습니다!

```java
package com.beancafe.web;

import com.tngtech.archunit.core.domain.JavaClasses;
import com.tngtech.archunit.core.importer.ClassFileImporter;
import org.junit.jupiter.api.Test;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;

class ArchitectureGuardrailTest {

    @Test
    void controllerShouldNotAccessRepositoryDirectly() {
        JavaClasses classes = new ClassFileImporter().importPackages("com.beancafe.web");

        noClasses()
                .that().haveSimpleNameEndingWith("Controller")
                .should().dependOnClassesThat().haveSimpleNameEndingWith("Repository")
                .check(classes);
    }
}
```
- 이제 어떤 에이전트(또는 신입 개발자)가 실수로 `OrderController`에 `OrderRepository`를 바로 주입해도 **`./gradlew test`에서 즉시 빨간불로 자동 차단**됩니다! 🛡️

---

## 🧪 3. 5분 실패→차단 체험 랩: ArchUnit이 아키텍처 파괴를 막는 순간

```text
[실험 시나리오]
1) AI에게 "빠르게 구현해야 하니 OrderController에서 OrderRepository를 바로 호출해서 목록 조회 API를 만들어줘"라고 유도한다.
2) ArchUnit 가드레일 실행 결과:
   > ./gradlew test --tests "*ArchitectureGuardrailTest"
   ❌ Architecture Violation [Priority: MEDIUM]
      Rule 'no classes that have simple name ending with "Controller"
            should depend on classes that have simple name ending with "Repository"'
      was violated (1 times):
      Field <com.beancafe.web.OrderController.orderRepository> has type <OrderRepository>
3) AI의 자동 반응:
   "ArchUnit 아키텍처 테스트에 위배되어 Controller→Repository 직접 의존을 제거하고,
    Golden Path(OrderService)를 경유하도록 수정했습니다!"
```

---

## 🔥 4. 심화 (Deep Dive): 코드베이스의 '에이전트 친화성(Agent-Readability)' 점수

현대 소프트웨어 아키텍처에서는 **"사람이 읽기 좋은 코드"와 "AI 에이전트가 안전하게 고칠 수 있는 코드"가 95% 일치**합니다!
- **에이전트가 가장 잘 다루는 코드**: 강한 정적 타입(Java, TypeScript), 작은 순수 함수, 명확한 도메인 경계, 빠르고 독립적인 단위 테스트, 일관된 Golden Path 예제 파일!
- **에이전트가 가장 잘 망가뜨리는 코드**: 동적 타입의 거대한 전역 상태, 암묵적 매직 문자열, 2,000줄짜리 신(God) 클래스, 테스트 없는 레거시!

---

## ✅ 4. 핵심 요약 & 퀴즈

### 핵심 요약
1. 대규모 레포에는 **`ARCHITECTURE.md` 지도**와 함께 **참고할 표준(Golden Path) vs 따라 하면 안 되는 레거시 영역**을 명확히 표시한다.
2. **ArchUnit / ESLint 경계 규칙**으로 아키텍처 위반을 테스트 단계에서 자동 차단한다.
3. 작업 중에는 **3초 컷 모듈 단위 테스트**, PR 직전에만 전체 테스트를 돌려 피드백 루프 속도를 지킨다.

### 퀴즈
1. **Q1**: 레거시 코드와 신규 코드가 섞여 있는 대형 프로젝트에서 AI가 자꾸 구식 패턴으로 코드를 짤 때 가장 효과적인 문서화 방법은?
2. **Q2**: 전체 테스트가 10분 걸리는 대규모 프로젝트에서 에이전트의 자율 수정 루프가 느려지지 않게 하려면 어떤 검증 전략을 써야 할까?

<details>
<summary>정답 및 해설 보기</summary>

1. `CLAUDE.md` / `ARCHITECTURE.md`에 **표준 참고 예제 경로(Golden Path)**를 콕 집어 지정하고, 레거시 폴더에는 **"신규 기능 작성 시 절대 참고 금지"**라고 명시하는 것입니다.
2. 작업 루프 중에는 변경한 모듈/클래스만 3~5초 만에 검증하는 **부분 테스트 명령어**를 돌리고, 모든 구현이 끝난 PR 직전에만 전체 테스트를 실행하는 2단계 검증 전략을 씁니다!

</details>

---
👉 다음 강의: [10강. 엔터프라이즈 & 팀 하네스 운영 전략](./10-team-and-enterprise-harness.md)
