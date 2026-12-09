# praticeSecurity3 스프링부트 인증·인가 (35~52강)

- 수업: https://www.slog.gg/p/14181
- 참고 코드: [jhs512/p-14181-2](https://github.com/jhs512/p-14181-2)
- 시작점: [praticeSecurity2](https://github.com/smj0617/praticeSecurity2)의 `016` 커밋 상태 (18~34강 결과)

## 실행 방법

```powershell
./gradlew bootRun
```

- Swagger UI: http://localhost:8080/swagger-ui/index.html
- H2 콘솔: http://localhost:8080/h2-console (JDBC URL `jdbc:h2:./db_dev`, 사용자 `sa`, 비밀번호 없음)

## 진행 방식

강의 하나를 "커밋 하나 = 개념 하나"로 나눠 구현합니다. 커밋 메시지는 `002: …`처럼 번호를 이어서 매기고, 제목 끝에 강의 번호를 적습니다.
코드가 없는 강의는 커밋하지 않고 짧은 메모만 남깁니다.
커밋마다 무엇을 했는지와 결과 화면을 남깁니다. API가 바뀌면 Swagger UI 응답 화면, 동작이 그대로이면 커밋 변경점을 캡처합니다(`docs/images/`).

## 커밋 002: `Rq`에서 `@RequestScope` 제거, 싱글톤으로 (35강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `@RequestScope`와 그 import 삭제 |

### 왜 `@RequestScope`를 빼도 되나

31강에서는 `Rq`를 요청마다 새로 만들었습니다(`@RequestScope`). 그런데 지금 `Rq`의 필드는 `MemberService`와 `HttpServletRequest` 둘뿐이고, 요청별 값을 **자기 필드에 저장하지 않습니다.** `req`에서 헤더를 **읽기만** 합니다.

이때 `req` 필드에 들어 있는 것은 특정 요청 하나의 실물이 아니라, **지금 처리 중인 요청의 `HttpServletRequest`로 호출을 넘겨 주는 프록시**입니다. 32강의 `rq` 프록시와 같은 원리를 스프링이 `HttpServletRequest`에 이미 적용해 둔 것입니다. 그래서 `Rq`가 싱글톤(앱 전체에 하나)이어도 요청이 섞이지 않습니다.

**비유: 호텔 직원과 마법의 카드키**

- `HttpServletRequest`는 손님(요청)마다 한 장씩 발급되는 **카드키**, `Rq`는 **호텔 직원**입니다.
- 직원이 어떤 손님의 카드키 **실물**을 들고 있다면 손님마다 전담 직원이 필요합니다(`@RequestScope`).
- 그런데 스프링이 싱글톤 직원에게 쥐여 주는 것은 **마법의 카드키**(프록시)입니다. A 손님을 응대할 때는 A의 카드키처럼, B 손님을 응대할 때는 B의 카드키처럼 동작합니다. 그래서 직원은 한 명이면 됩니다.

```
요청 1 → Rq(싱글톤) → req(프록시) → 요청 1의 HttpServletRequest
요청 2 → Rq(싱글톤) → req(프록시) → 요청 2의 HttpServletRequest
```

| `Rq`가 하는 일 | 알맞은 스코프 |
|---|---|
| `req`를 읽기만 함 (지금) | 싱글톤으로 충분. 요청마다 `Rq`를 만들지 않아도 되어 오히려 이득 |
| 요청별 값(`loginMember` 등)을 **`Rq` 필드에 저장**함 | `@RequestScope`. 싱글톤이면 동시에 들어온 요청끼리 값이 섞임 |

### 코드 상세 설명

> 줄 번호는 002 커밋 시점의 파일 기준입니다.

```java
10  @Component
11  @RequiredArgsConstructor
12  public class Rq {
13      private final MemberService memberService;
14      private final HttpServletRequest req;
15
16      public Member getActor() {
17          String headerAuthorization = req.getHeader("Authorization");
```

- **[10]** `@Component`만 남았으므로 `Rq`는 이제 다른 서비스처럼 **싱글톤**입니다. 앱이 뜰 때 한 번 만들어집니다.
- **[13]** `MemberService`도 싱글톤이라 문제없습니다.
- **[14]** 생성자로 한 번 채워지는 이 `req`는 **프록시**입니다. 메서드를 호출할 때마다 지금 요청의 진짜 `HttpServletRequest`를 찾아 그쪽으로 넘깁니다.
- **[17]** 그래서 `req.getHeader(...)`는 언제나 **지금 요청**의 헤더를 읽습니다.
- 필드 두 개 모두 요청과 상관없는 값(싱글톤 서비스, 프록시)이고, `getActor()`는 찾은 회원을 필드에 담지 않고 **바로 돌려줍니다.** 그래서 싱글톤이어도 안전합니다.

**직접 확인** (커밋 전에 `getActor()` 첫 줄에 확인용 출력을 잠깐 넣고, `user1`로 `DELETE /api/v1/posts/9999`를 두 번 요청)

```java
System.out.println("rq : " + this + ", req 필드 클래스 : " + req.getClass().getName()
        + ", 실제 요청 : " + System.identityHashCode(RequestContextHolder... .getRequest()));
```

```
rq : com.back.global.rq.Rq@1c8ecee2, req 필드 클래스 : jdk.proxy2.$Proxy167, 실제 요청 : 536247341
rq : com.back.global.rq.Rq@1c8ecee2, req 필드 클래스 : jdk.proxy2.$Proxy167, 실제 요청 : 2068916768
```

- `rq`는 두 요청 모두 `@1c8ecee2`, **같은 객체**입니다(싱글톤). 31강에서는 요청마다 달랐습니다.
- `req` 필드의 클래스는 `HttpServletRequest` 구현체가 아니라 `$Proxy167`, 자바가 만든 **프록시**입니다.
- 프록시 뒤의 **실제 요청 객체**는 요청마다 다릅니다(`536247341`, `2068916768`).
- 두 요청 모두 인증을 통과한 뒤 글이 없어서 `404-1`로 끝났습니다. 확인용 출력은 커밋 전에 뺐습니다.

**테스트 결과**: `./gradlew test` 전체 통과

**결과 화면**: API 응답은 그대로이므로 **커밋 변경점**을 캡처했습니다.

![002 변경점](docs/images/002-diff.png)
