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

## 커밋 003: 글·댓글 권한 체크를 컨트롤러에서 엔티티로 옮김 (36강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/post/post/entity/Post.java` | `checkActorCanModify`, `checkActorCanDelete` 추가 |
| `src/main/java/com/back/domain/post/postComment/entity/PostComment.java` | 같은 이름의 메서드 두 개 추가 |
| `src/main/java/com/back/domain/post/post/controller/ApiV1PostController.java` | 수정·삭제의 `if (...) throw` 두 줄을 엔티티 메서드 호출 한 줄로 바꿈, `ServiceException` import 삭제 |
| `src/main/java/com/back/domain/post/postComment/controller/ApiV1PostCommentController.java` | 위와 같음 |

**응답이 바뀐 곳**: 삭제 권한이 없을 때의 `resultCode`가 `403-1` → `403-2`로 바뀌었습니다. 이제 `403-1`은 수정, `403-2`는 삭제 권한 없음입니다.

### 인증과 인가, 그리고 규칙을 어디에 둘까

- **인증(Authentication)**: "너 누구야?" 요청한 사람이 누구인지 확인합니다. 신분증이 위조되지 않았는지도 봅니다. → `rq.getActor()`가 맡음(401)
- **인가(Authorization)**: "너 이거 해도 돼?" 그 사람이 이 작업을 할 권한이 있는지 확인합니다. → 이번에 엔티티로 옮긴 부분(403)

"글은 작성자만 수정·삭제할 수 있다"는 HTTP와 상관없는 **비즈니스 규칙**입니다. 비즈니스 규칙을 둘 수 있는 곳은 **서비스**와 **엔티티**입니다. 이 규칙은 글 자신의 데이터(`author`)만 보면 판단할 수 있으므로 `Post`가 직접 답하게 했습니다.

- 컨트롤러는 "글아, 이 사람이 수정해도 되니?"라고 묻기만 합니다.
- 나중에 관리자도 삭제할 수 있게 바뀌면, 컨트롤러가 아니라 `Post.checkActorCanDelete` **한 곳만** 고치면 됩니다.

### 코드 상세 설명

> 줄 번호는 003 커밋 시점의 각 파일 기준입니다. 바뀐 줄은 모두 적었습니다.

**① `Post.java`**

```java
 5  import com.back.global.exception.ServiceException;
...
26      private Member author;
...
64      public void checkActorCanModify(Member actor) {
65          if (!author.equals(actor))
66              throw new ServiceException("403-1", "글 수정 권한이 없습니다.");
67      }
68
69      public void checkActorCanDelete(Member actor) {
70          if (!author.equals(actor))
71              throw new ServiceException("403-2", "글 삭제 권한이 없습니다.");
72      }
```

- **[5]** 엔티티가 직접 예외를 던지게 되었으므로 `ServiceException`을 import합니다. 컨트롤러에 있던 import가 이쪽으로 옮겨 온 셈입니다.
- **[64]** `checkActorCanModify`: "이 회원이 이 글을 수정해도 되는가"를 확인합니다. 매개변수 `actor`는 컨트롤러가 `rq.getActor()`로 찾은 **지금 요청한 회원**입니다. 돌려주는 값은 없습니다(`void`). 권한이 있으면 아무 일 없이 끝나고, 없으면 예외를 던집니다.
- **[65]** 글 작성자(`author`, [26])와 요청한 회원이 다르면 권한이 없습니다. 같은 회원인지는 `BaseEntity.equals`가 **id로** 비교합니다.
  - 전에는 컨트롤러에서 `actor.equals(post.getAuthor())`였고, 이제는 글 안에서 `author.equals(actor)`로 순서가 바뀌었습니다. 둘 다 id 비교라 결과는 같습니다.
  - `author`는 `LAZY`라서 Hibernate 프록시일 수 있습니다. 프록시에 `equals`를 부르면 진짜 `Member`에게 넘겨지고, praticeSecurity2의 010 커밋에서 고친 `equals`가 id를 비교하므로 맞게 동작합니다.
- **[66]** 권한이 없으면 `ServiceException("403-1", …)`을 던집니다. `GlobalExceptionHandler`가 받아 **403 Forbidden**으로 응답합니다. 컨트롤러에서 던지던 것과 응답이 같습니다.
- **[69]** `checkActorCanDelete`: 삭제 권한을 확인합니다.
- **[70]** 비교 방법은 [65]와 같습니다.
- **[71]** 코드가 `403-2`입니다. 전에는 삭제도 `403-1`이었는데, 수정(`403-1`)과 구분되도록 바꿨습니다. 그래서 응답이 바뀝니다(아래 결과 화면).
- 수정과 삭제를 메서드 하나로 합치지 않은 이유: 지금은 규칙이 같아도 나중에 달라질 수 있습니다(예: 삭제는 관리자도 가능). 응답 코드와 메시지도 서로 다릅니다.

**② `PostComment.java`**

```java
 5  import com.back.global.exception.ServiceException;
...
19      private Member author;
...
34      public void checkActorCanModify(Member actor) {
35          if (!author.equals(actor))
36              throw new ServiceException("403-1", "댓글 수정 권한이 없습니다.");
37      }
38
39      public void checkActorCanDelete(Member actor) {
40          if (!author.equals(actor))
41              throw new ServiceException("403-2", "댓글 삭제 권한이 없습니다.");
42      }
```

- **[5]** `Post`와 같은 이유로 `ServiceException`을 import합니다.
- **[34~37]** 댓글 수정 권한 확인. 댓글 작성자(`author`, [19])와 요청한 회원이 다르면 `403-1`, `댓글 수정 권한이 없습니다.`
- **[39~42]** 댓글 삭제 권한 확인. 다르면 `403-2`, `댓글 삭제 권한이 없습니다.` 이 코드도 전에는 `403-1`이었습니다.
- 글 작성자가 아니라 **댓글 작성자**와 비교합니다. 남의 글에 단 내 댓글은 내가 지울 수 있고, 내 글에 달린 남의 댓글은 지울 수 없습니다(지금 규칙 기준).

**③ `ApiV1PostController.java`**

전 (002):

```java
 7  import com.back.global.exception.ServiceException;
...
60          Post post = postService.findById(id).get();
61
62          if (!actor.equals(post.getAuthor()))
63              throw new ServiceException("403-1", "글 삭제 권한이 없습니다.");
...
121         Post post = postService.findById(id).get();
122
123         if (!actor.equals(post.getAuthor()))
124             throw new ServiceException("403-1", "글 수정 권한이 없습니다.");
```

후 (003):

```java
53      @DeleteMapping("/{id}")
...
56      public RsData<Void> delete(@PathVariable int id) {
57          Member actor = rq.getActor();
58
59          Post post = postService.findById(id).get();
60
61          post.checkActorCanDelete(actor);
62
63          postService.delete(post);
...
110     @PutMapping("/{id}")
...
113     public RsData<Void> modify(
...
117         Member actor = rq.getActor();
118
119         Post post = postService.findById(id).get();
120
121         post.checkActorCanModify(actor);
122
123         postService.modify(post, reqBody.title, reqBody.content);
```

- **[전 7]** 컨트롤러에서 더 이상 `ServiceException`을 쓰지 않으므로 import를 지웠습니다. 그래서 뒤쪽 줄 번호가 하나씩 당겨졌습니다.
- **[57]** 인증: `Rq`가 `Authorization` 헤더로 요청한 회원을 찾습니다. 없거나 틀리면 여기서 401로 끝납니다(바뀌지 않음).
- **[59]** 지울 글을 찾습니다(바뀌지 않음).
- **[61]** 인가: 전의 `if` + `throw` 두 줄 대신 **글에게** 묻습니다. 권한이 없으면 `Post.checkActorCanDelete`가 예외를 던지고, [63]의 삭제는 실행되지 않습니다.
- **[63]** 권한이 있을 때만 삭제합니다(바뀌지 않음).
- **[117~123]** 수정도 같은 흐름입니다. 인증([117]) → 글 찾기([119]) → 인가([121], `checkActorCanModify`) → 수정([123]).

**④ `ApiV1PostCommentController.java`**

전 (002):

```java
 8  import com.back.global.exception.ServiceException;
...
69          if (!actor.equals(postComment.getAuthor()))
70              throw new ServiceException("403-1", "댓글 삭제 권한이 없습니다.");
...
101         if (!actor.equals(postComment.getAuthor()))
102             throw new ServiceException("403-1", "댓글 수정 권한이 없습니다.");
```

후 (003):

```java
56      @DeleteMapping("/{id}")
...
59      public RsData<Void> delete(
60              @PathVariable int postId,
61              @PathVariable int id
62      ) {
63          Member actor = rq.getActor();
64
65          Post post = postService.findById(postId).get();
66          PostComment postComment = post.findCommentById(id).get();
67
68          postComment.checkActorCanDelete(actor);
69
70          postService.deleteComment(post, postComment);
...
86      @PutMapping("/{id}")
...
94          Member actor = rq.getActor();
95
96          Post post = postService.findById(postId).get();
97          PostComment postComment = post.findCommentById(id).get();
98
99          postComment.checkActorCanModify(actor);
100
101         postService.modifyComment(postComment, reqBody.content);
```

- **[전 8]** 글 컨트롤러와 같은 이유로 `ServiceException` import를 지웠습니다.
- **[63]** 인증(바뀌지 않음).
- **[65~66]** 글을 찾고, 그 글에서 댓글을 찾습니다(바뀌지 않음).
- **[68]** 인가: 전의 두 줄 대신 **댓글에게** 묻습니다. 권한이 없으면 `403-2`가 나가고 [70]의 삭제는 실행되지 않습니다.
- **[94~101]** 수정도 같습니다. 인증([94]) → 글·댓글 찾기([96~97]) → 인가([99], `checkActorCanModify`) → 수정([101]).

**정리: 컨트롤러 메서드의 모양**

```
인증  Member actor = rq.getActor();            → 401 (Rq)
조회  Post post = postService.findById(id)...
인가  post.checkActorCanXxx(actor);            → 403 (엔티티)
실행  postService.xxx(...)
```

**테스트 결과**: `./gradlew test` 전체 통과. 아직 403 상황을 검사하는 테스트가 없어서 고칠 테스트도 없습니다(권한 테스트는 다음 커밋들에서 추가).

**결과 화면**: Swagger UI에서 `user2`로 `user1`의 1번 글을 `DELETE /api/v1/posts/1`. Swagger에는 `Authorization` 입력 칸이 없어서, 스크린샷 스크립트가 `user2`로 로그인해 받은 `apiKey`를 요청 헤더에 붙였습니다(그래서 화면의 Curl에는 헤더가 안 보입니다).

| 전 (002) | 후 (003) |
|---|---|
| 403, `403-1`, `글 삭제 권한이 없습니다.` | 403, `403-2`, `글 삭제 권한이 없습니다.` |

댓글도 같은 방식으로 확인했습니다(`user2`로 `user1`의 1번 댓글 `DELETE /api/v1/posts/1/comments/1`).

| 전 (002) | 후 (003) |
|---|---|
| 403, `403-1`, `댓글 삭제 권한이 없습니다.` | 403, `403-2`, `댓글 삭제 권한이 없습니다.` |

전:

![003 전](docs/images/003-before.png)

후:

![003 후](docs/images/003.png)

## 커밋 004: 인증 정보 없이 글 작성 시 401 테스트 추가 (37강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 테스트 `t10` 추가: `Authorization` 헤더 없이 글 작성하면 401, `401-1`, `로그인 후 이용해주세요.` |

이 커밋은 **테스트만** 추가합니다. 메시지는 아직 `Authorization 헤더가 존재하지 않습니다.`라서 테스트가 **실패**하고, 다음 커밋 005에서 메시지를 바꿔 통과시킵니다.

### 왜 권한 체크는 테스트를 꼼꼼하게 만드나

| | 유효성 체크 (`@Valid`, `@NotBlank`) | 인증·인가 체크 |
|---|---|---|
| 누가 검사하나 | 스프링이 어노테이션을 보고 자동으로 | 개발자가 직접 쓴 코드 (`rq.getActor()`, `checkActorCanXxx`) |
| 버그 가능성 | 낮음. 어노테이션 자체가 틀릴 일은 거의 없음 | 높음. 호출을 빠뜨리거나 조건을 거꾸로 쓰기 쉬움 |
| 테스트 | 대표적인 경우만 | **경우마다 꼼꼼하게** |

예를 들어 컨트롤러에서 `rq.getActor()` 한 줄을 빠뜨리면 **누구나 글을 쓸 수 있게** 되지만, 다른 테스트들은 모두 헤더를 보내므로 아무도 눈치채지 못합니다. 이번 테스트는 그런 실수를 잡아 줍니다.

### 코드 상세 설명

> 줄 번호는 004 커밋 시점의 파일 기준입니다. 166줄 다음(기존 `t9`와 `t2` 사이)에 25줄을 추가했고, 기존 `t2`부터는 줄 번호가 25씩 밀렸습니다.

```java
167      @Test
168      @DisplayName("글 작성, without authorization header")
169      void t10() throws Exception {
170          ResultActions resultActions = mvc
171                  .perform(
172                          post("/api/v1/posts")
173                                  .contentType(MediaType.APPLICATION_JSON)
174                                  .content("""
175                                          {
176                                              "title": "제목",
177                                              "content": "내용"
178                                          }
179                                          """)
180                  )
181                  .andDo(print());
182
183          resultActions
184                  .andExpect(handler().handlerType(ApiV1PostController.class))
185                  .andExpect(handler().methodName("write"))
186                  .andExpect(status().isUnauthorized())
187                  .andExpect(jsonPath("$.resultCode").value("401-1"))
188                  .andExpect(jsonPath("$.msg").value("로그인 후 이용해주세요."));
189      }
190
191
```

- **[167]** `@Test`: JUnit이 실행할 테스트 메서드라는 표시입니다.
- **[168]** `@DisplayName`: 테스트 결과에 보일 이름입니다. 기존 `글 작성, without title`처럼 "기능, 어떤 상황" 형식입니다.
- **[169]** 메서드 이름 `t10`: 기존 번호(`t1`~`t9`) 다음 번호입니다. 위치는 글 작성 테스트들(`t1`, `t7`~`t9`) 바로 뒤라서, 번호 순서가 아니라 **기능별로** 모여 있습니다.
- **[170~171]** `mvc.perform(...)`: 서버를 실제로 띄우지 않고 가짜 HTTP 요청을 보냅니다.
- **[172]** `POST /api/v1/posts`, 글 작성 API입니다.
- **[173]** 본문이 JSON이라고 알립니다(`Content-Type: application/json`).
- **[174~179]** 본문: 제목·내용 모두 올바른 값입니다. 본문 검사(`@Valid`)는 **통과**하므로, 실패한다면 이유는 인증뿐입니다.
- **`t1`과의 차이**: `t1`에는 있던 `.header("Authorization", "Bearer " + actorApiKey)`가 **없습니다.** 그래서 회원을 찾는 두 줄(`memberService.findByUsername`, `getApiKey`)도 필요 없습니다. 이 테스트의 핵심입니다.
- **[181]** `andDo(print())`: 요청·응답 내용을 콘솔에 찍어서 실패했을 때 확인할 수 있게 합니다.
- **[184~185]** 요청을 `ApiV1PostController.write`가 받았는지 확인합니다. 주소가 틀려 다른 곳으로 가는 경우와 구별합니다.
- **[186]** `isUnauthorized()`: HTTP 상태가 **401**이어야 합니다. 누구인지 모르니 401입니다(403은 "누군지는 알지만 권한 없음").
- **[187]** `resultCode`는 `401-1`. `Rq.getActor()`의 "헤더 없음" 경우에 쓰는 코드입니다.
- **[188]** 메시지는 `로그인 후 이용해주세요.` 사용자에게는 "Authorization 헤더"라는 기술 용어보다 **무엇을 하면 되는지** 알려 주는 편이 낫습니다. 이 메시지가 아직 코드에 없어서 지금은 실패합니다.
- **[190~191]** 다음 테스트 `t2`와의 간격을 기존 파일처럼 빈 줄 두 개로 맞췄습니다.

**지금 테스트를 돌리면**

```
ApiV1PostControllerTest > 글 작성, without authorization header FAILED
    java.lang.AssertionError at ApiV1PostControllerTest.java:188
    JSON path "$.msg" expected:<로그인 후 이용해주세요.> but was:<Authorization 헤더가 존재하지 않습니다.>
17 tests completed, 1 failed
```

- [186] 401과 [187] `401-1`은 **이미 통과**합니다. 인증 확인은 praticeSecurity2의 016 커밋부터 이미 제대로 동작하고 있었다는 뜻입니다.
- [188]의 메시지만 달라서 실패합니다. 다른 16개 테스트는 통과합니다.

**결과 화면**: API 응답은 그대로이므로 **커밋 변경점**을 캡처했습니다.

![004 변경점](docs/images/004-diff.png)

## 커밋 005: 인증 정보가 없을 때 메시지를 `로그인 후 이용해주세요.`로 (37강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `401-1`의 메시지를 `Authorization 헤더가 존재하지 않습니다.` → `로그인 후 이용해주세요.` |

004에서 추가한 테스트 `t10`이 이 커밋으로 **통과합니다.**

### 코드 상세 설명

> 줄 번호는 005 커밋 시점의 파일 기준입니다.

전 (004):

```java
20              throw new ServiceException("401-1", "Authorization 헤더가 존재하지 않습니다.");
```

후 (005):

```java
16      public Member getActor() {
17          String headerAuthorization = req.getHeader("Authorization");
18
19          if (headerAuthorization == null || headerAuthorization.isBlank())
20              throw new ServiceException("401-1", "로그인 후 이용해주세요.");
```

- **[17]** 요청의 `Authorization` 헤더를 읽습니다(바뀌지 않음).
- **[19]** 헤더가 아예 없거나(`null`) 비어 있으면(`isBlank()`) 인증 정보가 없는 것입니다(바뀌지 않음).
- **[20]** 바뀐 줄입니다. 코드 `401-1`은 그대로 두고 **메시지만** 바꿨습니다.
  - 전 메시지는 "무엇이 없는지"(기술적인 원인)를 말했고, 새 메시지는 "무엇을 하면 되는지"(사용자가 할 일)를 말합니다. 헤더가 없다는 건 사용자 입장에서 **아직 로그인하지 않았다**는 뜻이기 때문입니다.
  - 응답 코드가 그대로라서, 프런트엔드가 `401-1`로 분기하고 있었다면 고칠 것이 없습니다.
- `401-2`(Bearer 형식이 아님), `401-3`(API 키가 틀림)은 그대로입니다. 이 둘은 로그인을 하긴 했는데 보낸 값이 잘못된 경우입니다.
- `getActor()`는 글·댓글의 작성·수정·삭제 6곳에서 모두 쓰므로, 6곳 모두 헤더가 없으면 이 메시지가 나갑니다. 한 곳(`Rq`)만 고치면 되는 것이 praticeSecurity2의 016에서 인증 코드를 `Rq`로 모은 이득입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (17개, `글 작성, without authorization header` 포함)

**결과 화면**: Swagger UI에서 `Authorization` 헤더 없이 `POST /api/v1/posts` 실행.

| 전 (004) | 후 (005) |
|---|---|
| 401, `401-1`, `Authorization 헤더가 존재하지 않습니다.` | 401, `401-1`, `로그인 후 이용해주세요.` |

전:

![005 전](docs/images/005-before.png)

후:

![005 후](docs/images/005.png)

## 커밋 006: 잘못된 `apiKey`로 글 작성 시 401 테스트 추가 (38강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 테스트 `t11` 추가: 존재하지 않는 `apiKey`로 글 작성하면 401, `401-3`, `API 키가 유효하지 않습니다.` |

38강은 권한 관련 테스트를 세 개 추가합니다. 참고 코드처럼 테스트 하나씩 커밋을 나눴고, 이 커밋은 그중 첫 번째입니다(006 잘못된 `apiKey`, 007 글 수정 권한 없음, 008 글 삭제 권한 없음).

이 테스트는 추가하자마자 **통과합니다.** `Rq.getActor()`가 이미 `401-3`을 처리하고 있기 때문입니다. 새 기능을 만드는 테스트가 아니라, **지금 동작이 나중에 깨지지 않도록 지키는** 테스트입니다(004에서 말한 "권한 체크는 꼼꼼하게 테스트").

### 004의 `t10`과 무엇이 다른가

| | `t10` (004) | `t11` (006) |
|---|---|---|
| 보내는 헤더 | 없음 | `Authorization: Bearer wrong-api-key` |
| `Rq.getActor()`에서 걸리는 곳 | 헤더 없음 → `401-1` | 형식은 맞지만 그런 `apiKey`의 회원이 없음 → `401-3` |
| 메시지 | `로그인 후 이용해주세요.` | `API 키가 유효하지 않습니다.` |

`Rq.getActor()`의 세 갈래 중 `401-1`과 `401-3`은 이제 테스트가 지킵니다(`401-2`, Bearer 형식이 아닌 경우는 아직 테스트가 없습니다).

### 코드 상세 설명

> 줄 번호는 006 커밋 시점의 파일 기준입니다. 191줄 다음(`t10`과 `t2` 사이)에 26줄을 추가했고, 기존 `t2`부터는 줄 번호가 26씩 밀렸습니다.

```java
192      @Test
193      @DisplayName("글 작성, with wrong authorization header")
194      void t11() throws Exception {
195          ResultActions resultActions = mvc
196                  .perform(
197                          post("/api/v1/posts")
198                                  .header("Authorization", "Bearer wrong-api-key")
199                                  .contentType(MediaType.APPLICATION_JSON)
200                                  .content("""
201                                          {
202                                              "title": "제목",
203                                              "content": "내용"
204                                          }
205                                          """)
206                  )
207                  .andDo(print());
208
209          resultActions
210                  .andExpect(handler().handlerType(ApiV1PostController.class))
211                  .andExpect(handler().methodName("write"))
212                  .andExpect(status().isUnauthorized())
213                  .andExpect(jsonPath("$.resultCode").value("401-3"))
214                  .andExpect(jsonPath("$.msg").value("API 키가 유효하지 않습니다."));
215      }
216
217
```

- **[192]** `@Test`: JUnit이 실행할 테스트입니다.
- **[193]** 이름은 `t10`(`without authorization header`)과 짝이 되게 `with wrong authorization header`로 지었습니다.
- **[194]** `t11`: 다음 번호입니다. 글 작성 테스트들 바로 뒤(`t10` 다음)에 두었습니다.
- **[195~197]** `POST /api/v1/posts`로 가짜 요청을 보냅니다.
- **[198]** **이 테스트의 핵심.** 헤더는 보내되 값이 틀립니다. `Bearer `로 시작하므로 [Rq 22줄]의 형식 검사(`401-2`)는 통과하고, `wrong-api-key`를 가진 회원이 없어서 [Rq 27~29줄]의 `orElseThrow`에서 `401-3`이 납니다.
  - 실제 `apiKey`는 UUID(예: `3f2b…-…`)라서 `wrong-api-key`와 우연히 같을 일이 없습니다.
- **[199]** 본문이 JSON이라고 알립니다.
- **[200~205]** 올바른 제목·내용입니다. 본문 검사(`@Valid`)를 통과시켜서, 실패 이유가 **인증 하나뿐**이 되게 합니다.
- **[207]** 요청·응답을 콘솔에 찍습니다.
- **[210~211]** `ApiV1PostController.write`가 요청을 받았는지 확인합니다.
- **[212]** 401이어야 합니다. 보낸 `apiKey`로는 누구인지 알 수 없으니 403이 아니라 401입니다.
- **[213]** `401-3`: `apiKey`로 회원을 못 찾은 경우의 코드입니다.
- **[214]** 메시지 `API 키가 유효하지 않습니다.`
- **[216~217]** 다음 테스트 `t2`와의 간격을 기존처럼 빈 줄 두 개로 맞췄습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (18개, `글 작성, with wrong authorization header` 포함)

**결과 화면**: API 응답은 그대로이므로 **커밋 변경점**을 캡처했습니다.

![006 변경점](docs/images/006-diff.png)

## 커밋 007: 남의 글 수정 시 403 테스트 추가, 권한 없음 메시지에 번호 넣기 (38강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 테스트 `t12` 추가: `user3`이 `user1`의 1번 글을 수정하면 403, `403-1`, `1번 글 수정 권한이 없습니다.` |
| `src/main/java/com/back/domain/post/post/entity/Post.java` | 수정·삭제 권한 없음 메시지 앞에 글 번호(`%d번`)를 넣음 |
| `src/main/java/com/back/domain/post/postComment/entity/PostComment.java` | 수정·삭제 권한 없음 메시지 앞에 댓글 번호를 넣음 |

지금까지(004, 006)는 **인증**(누구인지 확인, 401) 테스트였고, 이번부터는 **인가**(권한 확인, 403) 테스트입니다. 003에서 엔티티로 옮긴 `Post.checkActorCanModify`를 테스트로 지킵니다.

테스트는 메시지에 **어느 글인지**가 들어가길 기대합니다(`1번 글 수정 권한이 없습니다.`). 그래서 엔티티의 메시지 네 개(글 수정·삭제, 댓글 수정·삭제)에 번호를 함께 넣었습니다. 응답 코드(`403-1`, `403-2`)는 그대로입니다.

### 코드 상세 설명

> 줄 번호는 007 커밋 시점의 각 파일 기준입니다.

**① `ApiV1PostControllerTest.java`**

247줄 다음(글 수정 성공 테스트 `t2`와 글 삭제 테스트 `t3` 사이)에 30줄을 추가했고, 기존 `t3`부터는 줄 번호가 30씩 밀렸습니다.

```java
248      @Test
249      @DisplayName("글 수정, without permission")
250      void t12() throws Exception {
251          int id = 1;
252
253          Member actor = memberService.findByUsername("user3").get();
254          String actorApiKey = actor.getApiKey();
255
256          ResultActions resultActions = mvc
257                  .perform(
258                          put("/api/v1/posts/" + id)
259                                  .header("Authorization", "Bearer " + actorApiKey)
260                                  .contentType(MediaType.APPLICATION_JSON)
261                                  .content("""
262                                          {
263                                              "title": "제목 new",
264                                              "content": "내용 new"
265                                          }
266                                          """)
267                  )
268                  .andDo(print());
269
270          resultActions
271                  .andExpect(handler().handlerType(ApiV1PostController.class))
272                  .andExpect(handler().methodName("modify"))
273                  .andExpect(status().isForbidden())
274                  .andExpect(jsonPath("$.resultCode").value("403-1"))
275                  .andExpect(jsonPath("$.msg").value("%d번 글 수정 권한이 없습니다.".formatted(id)));
276      }
277
```

- **[248]** `@Test`: JUnit이 실행할 테스트입니다.
- **[249]** 이름 `글 수정, without permission`: "글 수정"(성공, `t2`)과 짝이 되는 실패 상황입니다.
- **[250]** `t12`: 다음 번호입니다. 위치는 `t2` 바로 뒤라서 글 수정 테스트끼리 모여 있습니다.
- **[251]** 수정할 글은 1번입니다. 초기 데이터(`BaseInitData`)에서 1번 글의 작성자는 `user1`입니다.
- **[253]** **이 테스트의 핵심.** 요청하는 사람은 `user3`, 1번 글의 작성자가 **아닌** 회원입니다.
  - `t2`는 `post.getAuthor()`로 **작성자 본인**을 골랐고, `t12`는 일부러 **다른 사람**을 고릅니다.
- **[254]** `user3`의 진짜 `apiKey`입니다. 그래서 인증은 **통과**합니다(401이 아님). 누구인지는 알지만 권한이 없는 상황을 만들기 위해서입니다.
- **[256~258]** `PUT /api/v1/posts/1`, 글 수정 API입니다.
- **[259]** `Authorization: Bearer {user3의 apiKey}`.
- **[260~266]** `t2`와 같은 올바른 본문입니다. 본문 검사를 통과시켜서 실패 이유가 **권한 하나뿐**이 되게 합니다.
- **[268]** 요청·응답을 콘솔에 찍습니다.
- **[271~272]** `ApiV1PostController.modify`가 요청을 받았는지 확인합니다.
- **[273]** `isForbidden()`: HTTP 상태가 **403**이어야 합니다. 누구인지는 알지만(`user3`) 이 글을 수정할 권한이 없기 때문입니다.
- **[274]** `403-1`: 003에서 정한 "수정 권한 없음" 코드입니다.
- **[275]** 메시지에 **글 번호**가 들어가야 합니다. `"%d번 …".formatted(id)`는 `%d` 자리에 `id`(1)를 넣어 `1번 글 수정 권한이 없습니다.`를 만듭니다.
- **[277]** 다음 테스트 `t3`와의 간격을 앞뒤 테스트처럼 빈 줄 하나로 맞췄습니다.

**② `Post.java`**

전 (006):

```java
66              throw new ServiceException("403-1", "글 수정 권한이 없습니다.");
...
71              throw new ServiceException("403-2", "글 삭제 권한이 없습니다.");
```

후 (007):

```java
64      public void checkActorCanModify(Member actor) {
65          if (!author.equals(actor))
66              throw new ServiceException("403-1", "%d번 글 수정 권한이 없습니다.".formatted(getId()));
67      }
68
69      public void checkActorCanDelete(Member actor) {
70          if (!author.equals(actor))
71              throw new ServiceException("403-2", "%d번 글 삭제 권한이 없습니다.".formatted(getId()));
72      }
```

- **[66]** 메시지 앞에 `%d번`을 넣고, `.formatted(getId())`로 `%d` 자리에 **이 글의 id**를 채웁니다. 1번 글이면 `1번 글 수정 권한이 없습니다.`
  - `getId()`는 `BaseEntity`에서 물려받은 getter입니다. 메서드가 `Post` 안에 있으므로 "이 글(`this`)의 번호"입니다.
  - 테스트 [275]의 `"%d번 글 수정 권한이 없습니다.".formatted(id)`와 같은 모양이라, 테스트가 기대하는 문자열과 똑같이 만들어집니다.
- **[71]** 삭제 메시지도 같은 방식입니다. 아직 테스트는 없지만(다음 커밋), 수정과 메시지 모양을 맞춰 둡니다.
- [64~65], [69~70]의 권한 판단은 바뀌지 않았습니다.
- 번호를 넣으면 좋은 점: 여러 글을 한 번에 다루는 화면이나 로그에서 **어느 글** 때문에 실패했는지 바로 알 수 있습니다.

**③ `PostComment.java`**

전 (006):

```java
36              throw new ServiceException("403-1", "댓글 수정 권한이 없습니다.");
...
41              throw new ServiceException("403-2", "댓글 삭제 권한이 없습니다.");
```

후 (007):

```java
34      public void checkActorCanModify(Member actor) {
35          if (!author.equals(actor))
36              throw new ServiceException("403-1", "%d번 댓글 수정 권한이 없습니다.".formatted(getId()));
37      }
38
39      public void checkActorCanDelete(Member actor) {
40          if (!author.equals(actor))
41              throw new ServiceException("403-2", "%d번 댓글 삭제 권한이 없습니다.".formatted(getId()));
42      }
```

- **[36]**, **[41]** `Post`와 같은 방식입니다. 여기서 `getId()`는 **댓글의** id입니다. 1번 댓글이면 `1번 댓글 수정 권한이 없습니다.`
- 글과 댓글 메시지 모양을 맞춰 두려고 함께 바꿨습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (19개, `글 수정, without permission` 포함)

- 메시지를 바꾸기 전에 테스트만 먼저 돌려 보면, [273] 403과 [274] `403-1`은 이미 통과하고 [275]의 메시지만 `expected:<1번 글 수정 권한이 없습니다.> but was:<글 수정 권한이 없습니다.>`로 실패했습니다. 메시지를 바꾼 뒤 통과합니다.

**결과 화면**: Swagger UI에서 `user3`으로 `user1`의 1번 글을 `PUT /api/v1/posts/1`. (Swagger에 `Authorization` 입력 칸이 없어서, 스크린샷 스크립트가 `user3`의 `apiKey`를 요청 헤더에 붙였습니다.)

| 전 (006) | 후 (007) |
|---|---|
| 403, `403-1`, `글 수정 권한이 없습니다.` | 403, `403-1`, `1번 글 수정 권한이 없습니다.` |

전:

![007 전](docs/images/007-before.png)

후:

![007 후](docs/images/007.png)

## 커밋 008: 글 삭제·댓글 수정·댓글 삭제 권한 없음 403 테스트 추가 (38~39강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/test/java/com/back/domain/post/post/controller/ApiV1PostControllerTest.java` | 테스트 `t13` 추가: `user3`이 1번 글 삭제 → 403, `403-2`, `1번 글 삭제 권한이 없습니다.` |
| `src/test/java/com/back/domain/post/postComment/controller/ApiV1PostCommentControllerTest.java` | 테스트 `t7`(댓글 삭제), `t6`(댓글 수정) 추가: `user3`이 1번 글의 1번 댓글을 삭제·수정 → 403 |

007에서 "글 수정" 권한 테스트를 만들었고, 이 커밋은 같은 모양의 **나머지 세 경우**를 채웁니다. 세 테스트 모두 모양이 거의 같아서 커밋 하나로 묶었습니다.

이제 003에서 엔티티로 옮긴 권한 체크 네 개가 모두 테스트로 지켜집니다.

| 엔티티 메서드 | 응답 | 지키는 테스트 |
|---|---|---|
| `Post.checkActorCanModify` | 403, `403-1`, `1번 글 수정 권한이 없습니다.` | `ApiV1PostControllerTest.t12` (007) |
| `Post.checkActorCanDelete` | 403, `403-2`, `1번 글 삭제 권한이 없습니다.` | `ApiV1PostControllerTest.t13` (008) |
| `PostComment.checkActorCanModify` | 403, `403-1`, `1번 댓글 수정 권한이 없습니다.` | `ApiV1PostCommentControllerTest.t6` (008) |
| `PostComment.checkActorCanDelete` | 403, `403-2`, `1번 댓글 삭제 권한이 없습니다.` | `ApiV1PostCommentControllerTest.t7` (008) |

세 테스트는 추가하자마자 **통과합니다.** 007에서 네 메시지에 번호를 미리 넣어 두었기 때문입니다.

### 코드 상세 설명

> 줄 번호는 008 커밋 시점의 각 파일 기준입니다.

**① `ApiV1PostControllerTest.java`: `t13` 글 삭제 권한 없음**

301줄 다음(글 삭제 성공 테스트 `t3`와 글 단건조회 테스트 `t4` 사이)에 23줄을 추가했고, 기존 `t4`부터는 줄 번호가 23씩 밀렸습니다.

```java
302      @Test
303      @DisplayName("글 삭제, without permission")
304      void t13() throws Exception {
305          int id = 1;
306
307          Member actor = memberService.findByUsername("user3").get();
308          String actorApiKey = actor.getApiKey();
309
310          ResultActions resultActions = mvc
311                  .perform(
312                          delete("/api/v1/posts/" + id)
313                                  .header("Authorization", "Bearer " + actorApiKey)
314                  )
315                  .andDo(print());
316
317          resultActions
318                  .andExpect(handler().handlerType(ApiV1PostController.class))
319                  .andExpect(handler().methodName("delete"))
320                  .andExpect(status().isForbidden())
321                  .andExpect(jsonPath("$.resultCode").value("403-2"))
322                  .andExpect(jsonPath("$.msg").value("%d번 글 삭제 권한이 없습니다.".formatted(id)));
323      }
324
```

- **[302~303]** 테스트 표시와 이름. "글 삭제"(성공, `t3`)와 짝이 되는 실패 상황입니다.
- **[304]** `t13`: 다음 번호. `t3` 바로 뒤에 두어 글 삭제 테스트끼리 모았습니다.
- **[305]** 1번 글(작성자 `user1`)을 지우려 합니다.
- **[307~308]** 작성자가 **아닌** `user3`의 진짜 `apiKey`. 인증은 통과하고 권한에서 걸리게 합니다(007의 `t12`와 같은 방법).
- **[312]** `DELETE /api/v1/posts/1`. 삭제는 본문이 없으므로 `t12`와 달리 `contentType`, `content`가 없습니다.
- **[313]** `user3`의 `apiKey`를 Bearer 헤더로 보냅니다.
- **[315]** 요청·응답을 콘솔에 찍습니다.
- **[318~319]** `ApiV1PostController.delete`가 요청을 받았는지 확인합니다.
- **[320]** 403이어야 합니다.
- **[321]** `403-2`: "삭제 권한 없음" 코드(003에서 수정 `403-1`과 구분)입니다.
- **[322]** `1번 글 삭제 권한이 없습니다.`(007에서 넣은 번호 포함).
- **[324]** 다음 테스트와의 빈 줄입니다.

**② `ApiV1PostCommentControllerTest.java`: `t7` 댓글 삭제 권한 없음**

125줄 다음(댓글 삭제 성공 테스트 `t3`와 댓글 수정 테스트 `t4` 사이)에 24줄을 추가했습니다.

```java
126      @Test
127      @DisplayName("댓글 삭제, without permission")
128      void t7() throws Exception {
129          int postId = 1;
130          int id = 1;
131
132          Member actor = memberService.findByUsername("user3").get();
133          String actorApiKey = actor.getApiKey();
134
135          ResultActions resultActions = mvc
136                  .perform(
137                          delete("/api/v1/posts/%d/comments/%d".formatted(postId, id))
138                                  .header("Authorization", "Bearer " + actorApiKey)
139                  )
140                  .andDo(print());
141
142          resultActions
143                  .andExpect(handler().handlerType(ApiV1PostCommentController.class))
144                  .andExpect(handler().methodName("delete"))
145                  .andExpect(status().isForbidden())
146                  .andExpect(jsonPath("$.resultCode").value("403-2"))
147                  .andExpect(jsonPath("$.msg").value("%d번 댓글 삭제 권한이 없습니다.".formatted(id)));
148      }
149
```

- **[126~127]** 테스트 표시와 이름. "댓글 삭제"(성공, `t3`)와 짝입니다.
- **[128]** `t7`: 이 파일의 기존 번호는 `t1`~`t5`입니다. 참고 코드에 맞춰 댓글 수정 쪽을 `t6`, 삭제 쪽을 `t7`로 붙였습니다.
- **[129~130]** 1번 글의 1번 댓글. 초기 데이터에서 이 댓글(`댓글 1-1`)의 작성자는 `user1`입니다.
- **[132~133]** 댓글 작성자가 아닌 `user3`의 진짜 `apiKey`입니다.
  - 기존 `t3`은 `postComment.getAuthor()`로 **댓글 작성자 본인**을 골랐고, `t7`은 일부러 **다른 사람**을 고릅니다.
- **[137]** `DELETE /api/v1/posts/1/comments/1`. `"…/%d/comments/%d".formatted(postId, id)`가 두 `%d`를 차례로 채웁니다. 기존 댓글 테스트와 같은 방식입니다.
- **[138]** Bearer 헤더.
- **[140]** 요청·응답을 콘솔에 찍습니다.
- **[143~144]** `ApiV1PostCommentController.delete`가 받았는지 확인합니다.
- **[145~147]** 403, `403-2`, `1번 댓글 삭제 권한이 없습니다.` 메시지의 번호는 **댓글** id(`id`)입니다(글 번호 `postId`가 아님).
- **[149]** 다음 테스트와의 빈 줄입니다.

**③ `ApiV1PostCommentControllerTest.java`: `t6` 댓글 수정 권한 없음**

기존 181줄 다음(댓글 수정 성공 테스트 `t4`와 댓글 작성 테스트 `t5` 사이)에 30줄을 추가했습니다.

```java
182      @Test
183      @DisplayName("댓글 수정, without permission")
184      void t6() throws Exception {
185          int postId = 1;
186          int id = 1;
187
188          Member actor = memberService.findByUsername("user3").get();
189          String actorApiKey = actor.getApiKey();
190
191          ResultActions resultActions = mvc
192                  .perform(
193                          put("/api/v1/posts/%d/comments/%d".formatted(postId, id))
194                                  .header("Authorization", "Bearer " + actorApiKey)
195                                  .contentType(MediaType.APPLICATION_JSON)
196                                  .content("""
197                                          {
198                                              "content": "내용 new"
199                                          }
200                                          """)
201                  )
202                  .andDo(print());
203
204          resultActions
205                  .andExpect(handler().handlerType(ApiV1PostCommentController.class))
206                  .andExpect(handler().methodName("modify"))
207                  .andExpect(status().isForbidden())
208                  .andExpect(jsonPath("$.resultCode").value("403-1"))
209                  .andExpect(jsonPath("$.msg").value("%d번 댓글 수정 권한이 없습니다.".formatted(id)));
210      }
211
```

- **[182~183]** 테스트 표시와 이름. "댓글 수정"(성공, `t4`)과 짝입니다.
- **[184]** `t6`.
- **[185~186]** 1번 글의 1번 댓글(작성자 `user1`).
- **[188~189]** 작성자가 아닌 `user3`의 진짜 `apiKey`.
- **[193]** `PUT /api/v1/posts/1/comments/1`, 댓글 수정 API입니다.
- **[194]** Bearer 헤더.
- **[195~200]** 수정은 본문이 필요합니다. 기존 `t4`와 같은 올바른 본문(`"content": "내용 new"`, 2~100글자)이라 본문 검사는 통과하고, 실패 이유가 **권한 하나뿐**이 됩니다.
- **[202]** 요청·응답을 콘솔에 찍습니다.
- **[205~206]** `ApiV1PostCommentController.modify`가 받았는지 확인합니다.
- **[207~209]** 403, `403-1`, `1번 댓글 수정 권한이 없습니다.`
- **[211]** 다음 테스트와의 빈 줄입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (22개, 새 테스트 3개 포함)

**결과 화면**: API 응답은 그대로이므로 **커밋 변경점**을 캡처했습니다.

![008 변경점](docs/images/008-diff.png)

## 커밋 009: 내 정보 API(`GET /api/v1/members/me`)와 테스트 추가 (40강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `Rq`를 주입받고, 내 정보 API `me()` 추가 |
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | 테스트 `t3`(내 정보) 추가, `get` import 추가 |

새 API: `GET /api/v1/members/me`. `Authorization` 헤더로 보낸 `apiKey`의 주인, 즉 **지금 로그인한 회원 자신의 정보**를 돌려줍니다. 프런트엔드가 화면 위쪽에 "유저1님" 같은 로그인 정보를 보여 줄 때 쓰는 API입니다.

- 주소에 회원 id가 없습니다(`/members/3`이 아니라 `/members/me`). 누구의 정보인지는 **헤더의 `apiKey`로 정해지므로**, 남의 id를 넣어 남의 정보를 볼 방법이 처음부터 없습니다.

### 코드 상세 설명

> 줄 번호는 009 커밋 시점의 각 파일 기준입니다.

**① `ApiV1MemberController.java`**

```java
 7  import com.back.global.rq.Rq;
...
15  import org.springframework.web.bind.annotation.GetMapping;
...
26      private final MemberService memberService;
27      private final Rq rq;
...
97      @GetMapping("/me")
98      @Transactional(readOnly = true)
99      public RsData<MemberDto> me() {
100         Member actor = rq.getActor();
101
102         return new RsData<>(
103                 "200-1",
104                 "%s님의 정보입니다.".formatted(actor.getName()),
105                 new MemberDto(actor)
106         );
107     }
```

- **[7]** `Rq`를 쓰기 위한 import입니다.
- **[15]** `@GetMapping`을 쓰기 위한 import입니다. 이 컨트롤러는 지금까지 `@PostMapping`(가입, 로그인)만 있었습니다.
- **[27]** `Rq`를 주입받습니다. `@RequiredArgsConstructor`가 `final` 필드를 받는 생성자를 만들어 주므로 이 한 줄이면 됩니다. 글·댓글 컨트롤러와 같은 방식입니다.
  - `Rq`는 002에서 싱글톤이 되었으므로 싱글톤 컨트롤러에 그대로 넣어도 됩니다.
- **[97]** `@GetMapping("/me")`: 클래스의 `/api/v1/members`와 합쳐져 `GET /api/v1/members/me`가 됩니다. 정보를 **읽기만** 하므로 GET입니다.
- **[98]** `@Transactional(readOnly = true)`: 읽기 전용 트랜잭션입니다. `rq.getActor()` 안에서 `apiKey`로 회원을 조회합니다. 로그인 API와 같은 설정입니다.
- **[99]** 매개변수가 없습니다. 필요한 정보(누구인지)는 모두 헤더에 있고, 그건 `Rq`가 읽습니다. 반환은 `RsData<MemberDto>`입니다.
- **[100]** `rq.getActor()`: 헤더의 `apiKey`로 회원을 찾습니다. 헤더가 없으면 `401-1`(`로그인 후 이용해주세요.`), 형식이 틀리면 `401-2`, 키가 틀리면 `401-3`이 여기서 나갑니다. 004~006에서 확인한 그대로입니다.
  - 인가(403) 체크는 없습니다. 자기 자신의 정보를 보는 것이라 **로그인만 했으면 누구나** 볼 수 있습니다.
- **[103]** 성공 코드 `200-1`.
- **[104]** `유저1님의 정보입니다.`처럼 이름(닉네임)을 넣은 메시지입니다.
- **[105]** `MemberDto`(praticeSecurity2의 003에서 만든 응답용 DTO)로 바꿔 돌려줍니다. `id`, `createDate`, `modifyDate`, `name`만 나가고 `username`, `password`, `apiKey`는 **나가지 않습니다.**

**② `ApiV1MemberControllerTest.java`**

```java
17  import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
...
97      @Test
98      @DisplayName("내 정보")
99      void t3() throws Exception {
100         Member actor = memberService.findByUsername("user1").get();
101         String actorApiKey = actor.getApiKey();
102
103         ResultActions resultActions = mvc
104                 .perform(
105                         get("/api/v1/members/me")
106                                 .header("Authorization", "Bearer " + actorApiKey)
107                 )
108                 .andDo(print());
109
110         Member member = memberService.findByUsername("user1").get();
111
112         resultActions
113                 .andExpect(handler().handlerType(ApiV1MemberController.class))
114                 .andExpect(handler().methodName("me"))
115                 .andExpect(status().isOk())
116                 .andExpect(jsonPath("$.resultCode").value("200-1"))
117                 .andExpect(jsonPath("$.msg").value("%s님의 정보입니다.".formatted(member.getName())))
118                 .andExpect(jsonPath("$.data").exists())
119                 .andExpect(jsonPath("$.data.id").value(member.getId()))
120                 .andExpect(jsonPath("$.data.createDate").value(Matchers.startsWith(member.getCreateDate().toString().substring(0, 20))))
121                 .andExpect(jsonPath("$.data.modifyDate").value(Matchers.startsWith(member.getModifyDate().toString().substring(0, 20))))
122                 .andExpect(jsonPath("$.data.name").value(member.getName()));
123     }
```

- **[17]** GET 요청을 만드는 `get(...)`을 import합니다. 이 테스트 파일은 지금까지 `post(...)`만 썼습니다.
- **[96~97]** 기존 마지막 테스트 `t2`(로그인) 뒤, 클래스 끝 `}` 앞에 추가했습니다.
- **[98~99]** 이름 `내 정보`, 다음 번호 `t3`.
- **[100~101]** 요청할 사람은 `user1`, 그 진짜 `apiKey`를 꺼냅니다.
- **[105]** `GET /api/v1/members/me`. 본문이 없는 조회 요청입니다.
- **[106]** `user1`의 `apiKey`를 Bearer 헤더로 보냅니다. 이 값이 "누구의 정보인가"를 정합니다.
- **[108]** 요청·응답을 콘솔에 찍습니다.
- **[110]** 응답과 비교할 기준으로 `user1`을 다시 조회합니다. [100]의 `actor`와 같은 회원이지만, 역할(요청하는 사람 / 정답)을 나누려고 기존 테스트들처럼 따로 둡니다.
- **[113~114]** `ApiV1MemberController.me`가 요청을 받았는지 확인합니다.
- **[115~116]** 200, `200-1`.
- **[117]** `유저1님의 정보입니다.` (`getName()`은 닉네임을 돌려줍니다.)
- **[118~122]** `data`가 있고, `id`·`createDate`·`modifyDate`·`name`이 `user1`의 값과 같아야 합니다. 날짜는 JSON으로 바뀌며 소수점 자릿수가 달라질 수 있어 앞 20글자만 비교합니다(회원가입 테스트와 같은 방식).

**테스트 결과**: `./gradlew test` 전체 통과 (23개, `내 정보` 포함)

- 컨트롤러를 고치기 전에 테스트만 먼저 돌려 보면 `내 정보`가 [113]에서 `Handler type expected: …`로 실패했습니다. `/api/v1/members/me`를 처리할 메서드가 없어서 `ApiV1MemberController`가 요청을 받지 못했기 때문입니다.

**결과 화면**: Swagger UI에서 `GET /api/v1/members/me` 실행. 이전에는 없던 API라서 전 화면은 없습니다.

| 상황 | 응답 |
|---|---|
| `user1`로 로그인(헤더 있음) | 200, `200-1`, `유저1님의 정보입니다.`, `data`: `id` 3, `name` `유저1` |
| 로그인 안 함(헤더 없음) | 401, `401-1`, `로그인 후 이용해주세요.` |

로그인했을 때 (스크린샷 스크립트가 `user1`의 `apiKey`를 요청 헤더에 붙임):

![009 로그인](docs/images/009.png)

로그인 안 했을 때:

![009 로그인 안 함](docs/images/009-no-login.png)

## 커밋 010: 로그인 성공 시 `apiKey` 쿠키 생성과 테스트 (48강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `login`이 `HttpServletResponse`를 받아 `apiKey` 쿠키를 응답에 추가 |
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | 로그인 테스트 `t2`에 "응답에 `apiKey` 쿠키가 있고 값이 맞는지" 검사 추가 |

### 왜 쿠키인가 (41~47강 정리, 코드 커밋 없음)

지금까지 클라이언트는 로그인으로 받은 `apiKey`를 **직접 보관했다가 요청마다 `Authorization` 헤더에 직접 넣어야** 했습니다. 이 커밋부터 서버가 `apiKey`를 **쿠키**로도 내려 줍니다. 그 이유를 41~47강에서 설명합니다.

**41강: `apiKey`를 어디에 보관하나**

- 자바스크립트 일반 변수에 두면 새로고침·페이지 이동·브라우저 재시작 때 사라집니다. 매번 다시 로그인해야 합니다.
- 그래서 보통 **로컬 스토리지**(브라우저가 사이트별로 영구 보관하는 저장소)에 둡니다. 다만 요청할 때마다 꺼내서 `Authorization` 헤더에 **직접** 넣어야 합니다.

**42~43강: XSS로 `apiKey`가 털리는 경우**

- **XSS**(Cross Site Scripting): 공격자가 글 본문 같은 곳에 `<script>`를 심어, 그 글을 보는 **다른 사람의 브라우저에서** 스크립트가 실행되게 하는 공격입니다.
- 타임리프·리액트는 기본으로 HTML을 이스케이프해서 막아 주지만, 글 본문에 이미지·스타일을 허용하려고 이스케이프를 끄면 필터링의 허점으로 뚫릴 수 있습니다.
- 그때 악성 스크립트는 `localStorage.getItem("apiKey")`로 키를 읽어 공격자 서버로 보낼 수 있습니다. 로그인한 사람이 그 글을 볼 때마다 키가 하나씩 털리고, 공격자는 그 회원들을 사칭할 수 있습니다.

**44~45강: 쿠키는 자동으로 따라간다**

| | 쿠키 | 로컬 스토리지 |
|---|---|---|
| 서버가 저장시킬 수 있나 | 가능 (`Set-Cookie` 응답 헤더) | 불가능 |
| 요청할 때 | 브라우저가 `Cookie` 헤더에 **자동으로** 넣음 | 개발자가 **직접** 넣어야 함 |
| 자바스크립트로 읽기 | 가능 (단, HttpOnly면 불가능) | 가능 |
| 용량 | 4KB | 5~10MB |

**46강: HttpOnly 쿠키**

- 쿠키에 `HttpOnly`를 붙이면 **자바스크립트로는 읽을 수 없습니다**(금고). 그래도 브라우저는 요청마다 자동으로 보냅니다.
- 그래서 **HttpOnly 쿠키 = 로컬 스토리지의 영속성 + 자동 전송 + XSS로 읽히지 않음.** 로그인 정보를 담기에 알맞습니다. (HttpOnly 설정은 다음 커밋들에서 붙입니다.)

**47강: 헤더와 쿠키 둘 다 받자**

- 웹(브라우저)은 쿠키가 자동으로 가므로 쿠키가 편합니다.
- 앱(모바일·데스크톱)은 브라우저가 아니라 쿠키가 잘 안 되는 경우가 많아 `Authorization` 헤더를 씁니다.
- 그래서 서버는 **둘 다** 받을 수 있게 만드는 게 좋습니다. 이 커밋은 그 첫 단계로 "로그인하면 쿠키도 내려 주기"입니다(받는 쪽은 뒤의 커밋에서).

### 코드 상세 설명

> 줄 번호는 010 커밋 시점의 각 파일 기준입니다.

**① `ApiV1MemberController.java`**

전 (009):

```java
79              @RequestBody @Valid MemberLoginReqBody reqBody
```

후 (010):

```java
10  import jakarta.servlet.http.Cookie;
11  import jakarta.servlet.http.HttpServletResponse;
...
78      @PostMapping("/login")
79      @Transactional(readOnly = true)
80      public RsData<MemberLoginResBody> login(
81              @RequestBody @Valid MemberLoginReqBody reqBody,
82              HttpServletResponse response
83      ) {
84          Member member = memberService.findByUsername(reqBody.username())
85                  .orElseThrow(() -> new ServiceException("401-1", "존재하지 않는 아이디입니다."));
86
87          if (!member.getPassword().equals(reqBody.password()))
88              throw new ServiceException("401-2", "비밀번호가 일치하지 않습니다.");
89
90          response.addCookie(new Cookie("apiKey", member.getApiKey()));
91
92          return new RsData<>(
```

- **[10]** 쿠키 하나를 나타내는 서블릿 클래스 `Cookie`의 import입니다.
- **[11]** HTTP 응답을 나타내는 `HttpServletResponse`의 import입니다.
- **[81]** 기존 매개변수 뒤에 쉼표(`,`)가 붙었습니다. 다음 줄에 매개변수가 하나 더 생겼기 때문입니다.
- **[82]** `HttpServletResponse response`: 컨트롤러 메서드에 이 타입의 매개변수를 적으면 스프링이 **지금 요청의 응답 객체**를 넣어 줍니다. 여기에 헤더나 쿠키를 추가할 수 있습니다.
  - Swagger에는 이 매개변수가 입력 칸으로 나타나지 않습니다. 스프링이 알아서 넣어 주는 값이기 때문입니다.
- **[84~88]** 아이디·비밀번호 확인(바뀌지 않음). 실패하면 여기서 예외가 나므로 [90]까지 오지 않습니다. 즉 **로그인에 성공했을 때만** 쿠키가 만들어집니다.
- **[90]** **이 커밋의 핵심.** 이름 `apiKey`, 값은 이 회원의 `apiKey`인 쿠키를 만들어 응답에 추가합니다. 응답에 `Set-Cookie: apiKey=…` 헤더가 붙고, 브라우저는 이 값을 저장했다가 이후 이 서버로 보내는 모든 요청에 `Cookie: apiKey=…`를 자동으로 붙입니다.
  - 아직 `HttpOnly`, `Path` 같은 옵션은 없습니다(다음 커밋들에서 추가).
- **[92~]** 응답 본문은 그대로입니다. 본문의 `data.apiKey`도 계속 내려 주므로, 쿠키를 못 쓰는 앱은 기존처럼 본문의 값을 헤더에 넣어 쓰면 됩니다.

**② `ApiV1MemberControllerTest.java`**

```java
 5  import jakarta.servlet.http.Cookie;
...
18  import static org.assertj.core.api.Assertions.assertThat;
...
96                  .andExpect(jsonPath("$.data.apiKey").value(member.getApiKey()))
97                  .andExpect(
98                          result -> {
99                              Cookie apiKeyCookie = result.getResponse().getCookie("apiKey");
100                             assertThat(apiKeyCookie.getValue()).isEqualTo(member.getApiKey());
101                         }
102                 );
```

- **[5]** 응답에서 꺼낸 쿠키를 담을 `Cookie` 타입의 import입니다.
- **[18]** `assertThat(…).isEqualTo(…)`: "이 값이 저 값과 같아야 한다"를 검사하는 AssertJ 메서드입니다. `jsonPath`처럼 정해진 검사가 아니라 **직접 꺼낸 값**을 비교할 때 씁니다.
- **[96]** 원래 마지막 줄이라 `;`로 끝났는데, 뒤에 검사가 하나 더 붙어서 `;`를 지웠습니다.
- **[97]** `.andExpect(...)`에는 `jsonPath(...)` 같은 미리 만든 검사뿐 아니라 **람다**(`result -> { … }`)도 넣을 수 있습니다. `result`는 요청·응답 결과 전체입니다.
- **[99]** `result.getResponse().getCookie("apiKey")`: 응답에서 이름이 `apiKey`인 쿠키를 꺼냅니다. 없으면 `null`입니다.
- **[100]** 쿠키 값이 `user1`의 `apiKey`와 같아야 합니다.
- **[101~102]** 람다와 `andExpect`를 닫고, 이 줄이 마지막이라 `;`로 끝냅니다.

**테스트 결과**: `./gradlew test` 전체 통과 (23개)

- 컨트롤러를 고치기 전에 테스트만 먼저 돌려 보면 `로그인`이 [100]에서 `NullPointerException`으로 실패했습니다. 쿠키가 없어서 [99]의 `apiKeyCookie`가 `null`이고, `null.getValue()`를 불렀기 때문입니다.

**결과 화면**: 응답 **본문**은 그대로라 Swagger 화면에 차이가 없습니다. 그리고 브라우저는 보안상 자바스크립트(Swagger UI 포함)에 `Set-Cookie` 헤더를 보여 주지 않습니다. 그래서 앱을 띄우고 `user1`로 로그인 요청을 보내 **응답 헤더를 직접 출력**해 확인했고, 화면은 커밋 변경점을 캡처했습니다(`apiKey` 값은 앞부분만 표시).

| | 전 (009) | 후 (010) |
|---|---|---|
| 상태 | 200 | 200 |
| `Set-Cookie` 헤더 | 없음 | `apiKey=4334c1e5-…` |
| 본문 `data.apiKey` | `4334c1e5-…` | `4334c1e5-…` (그대로) |

![010 변경점](docs/images/010-diff.png)

## 커밋 011: 쿠키 생성 코드를 `Rq.setCookie`로 옮김 (48강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `HttpServletResponse`를 주입받고, 쿠키를 만드는 `setCookie(name, value)` 추가 |
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `login`의 `HttpServletResponse` 매개변수와 import 두 줄을 지우고 `rq.setCookie(...)`로 바꿈 |

**동작은 그대로인 리팩토링**입니다. 010에서 컨트롤러에 직접 쓴 쿠키 코드를 `Rq`로 옮깁니다.

- 쿠키를 만드는 일은 "HTTP 요청·응답을 다루는 공통 작업"입니다. 34강에서 정리했듯 그런 일은 `Rq`가 맡습니다(`getActor()`가 요청 헤더를 읽듯, `setCookie()`는 응답에 쿠키를 씁니다).
- 다음 커밋들에서 쿠키에 `Path`, `HttpOnly` 같은 옵션을 붙이게 되는데, 이제 **`Rq.setCookie` 한 곳만** 고치면 쿠키를 만드는 모든 곳에 적용됩니다.
- 컨트롤러는 `HttpServletResponse`를 몰라도 되어 더 단순해집니다.

### 코드 상세 설명

> 줄 번호는 011 커밋 시점의 각 파일 기준입니다.

**① `Rq.java`**

```java
 6  import jakarta.servlet.http.Cookie;
 7  import jakarta.servlet.http.HttpServletRequest;
 8  import jakarta.servlet.http.HttpServletResponse;
...
14  public class Rq {
15      private final MemberService memberService;
16      private final HttpServletRequest req;
17      private final HttpServletResponse resp;
...
37      public void setCookie(String name, String value) {
38          resp.addCookie(
39                  new Cookie(name, value)
40          );
41      }
```

- **[6]** 컨트롤러에 있던 `Cookie` import가 이쪽으로 옮겨 왔습니다.
- **[8]** `HttpServletResponse` import도 옮겨 왔습니다.
- **[17]** **응답 객체를 필드로 주입받습니다.** [16]의 `req`와 같은 원리입니다.
  - `Rq`는 싱글톤(002)이라 앱이 뜰 때 한 번만 만들어지는데, 응답 객체는 요청마다 다릅니다. 그런데도 괜찮은 이유는 002에서 본 것처럼 스프링이 여기에 **프록시**를 넣어 주기 때문입니다. 프록시는 `resp.addCookie(...)`가 불릴 때마다 **지금 처리 중인 요청의 응답 객체**로 호출을 넘깁니다.
  - `@RequiredArgsConstructor`가 `final` 필드 세 개를 받는 생성자를 만들어 주므로 주입 코드는 따로 필요 없습니다.
- **[37]** `setCookie(name, value)`: 쿠키 이름과 값을 받습니다. `apiKey`만이 아니라 어떤 쿠키든 만들 수 있게 이름도 매개변수로 받습니다. 돌려주는 값은 없습니다(`void`).
- **[38~40]** 010의 `response.addCookie(new Cookie("apiKey", member.getApiKey()))`와 같은 일을 합니다. 나중에 옵션을 붙이기 쉽게 `new Cookie(...)`를 따로 줄에 두었습니다.

**② `ApiV1MemberController.java`**

전 (010):

```java
10  import jakarta.servlet.http.Cookie;
11  import jakarta.servlet.http.HttpServletResponse;
...
81              @RequestBody @Valid MemberLoginReqBody reqBody,
82              HttpServletResponse response
...
90          response.addCookie(new Cookie("apiKey", member.getApiKey()));
```

후 (011):

```java
78      public RsData<MemberLoginResBody> login(
79              @RequestBody @Valid MemberLoginReqBody reqBody
80      ) {
...
87          rq.setCookie("apiKey", member.getApiKey());
```

- **[전 10~11]** 컨트롤러에서 `Cookie`와 `HttpServletResponse`를 더 이상 쓰지 않아 import 두 줄을 지웠습니다. 그래서 뒤쪽 줄 번호가 2씩 당겨졌습니다.
- **[79]** `HttpServletResponse response` 매개변수를 지웠습니다. 그래서 `reqBody` 뒤의 쉼표도 없어졌고, `login`의 모양은 009 때로 돌아왔습니다.
- **[87]** 쿠키 만들기를 `Rq`에 맡깁니다. `rq`는 009에서 이미 주입받아 둔 필드입니다. 로그인 성공 뒤에만 실행되는 위치도 그대로입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (23개). 010에서 추가한 로그인 쿠키 검사가 그대로 통과하므로, 옮긴 뒤에도 쿠키가 잘 만들어진다는 것이 확인됩니다.

앱을 띄워 `user1`로 로그인 요청을 보내 봐도 010과 같이 `Set-Cookie: apiKey=4334c1e5-…`가 내려옵니다.

**결과 화면**: 동작이 그대로이므로 **커밋 변경점**을 캡처했습니다.

![011 변경점](docs/images/011-diff.png)

## 커밋 012: `apiKey` 쿠키에 `Path=/`, `HttpOnly` 설정과 테스트 (49강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `setCookie`가 쿠키에 `Path=/`, `HttpOnly`를 설정 |
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | 로그인 테스트의 쿠키 검사에 `path`가 `/`인지, `HttpOnly`인지 두 줄 추가 |

### 두 옵션이 하는 일

| 옵션 | 없을 때 (011) | 있을 때 (012) |
|---|---|---|
| `Path=/` | 쿠키를 만든 주소의 폴더(`/api/v1/members`)가 기본 경로가 됨. 브라우저는 **그 아래 주소로 갈 때만** 쿠키를 보냄 | **이 서버의 모든 주소**로 갈 때 쿠키를 보냄 |
| `HttpOnly` | 자바스크립트(`document.cookie`)로 읽을 수 있음 → XSS로 털릴 수 있음 | 자바스크립트로 **읽을 수 없음**. 브라우저는 여전히 자동으로 보냄 (46강의 "금고") |

- `Path`가 `/api/v1/members`이면 로그인 후 `/api/v1/posts`로 글을 쓸 때 쿠키가 **안 갑니다.** 그래서 `/`로 넓혀야 합니다.
- **50강 (코드 없음)**: 이제 이 서버로 보내는 **어떤 요청에도** `apiKey` 쿠키가 따라갑니다. 다음 커밋에서 서버가 이 쿠키를 읽어 인증하게 만듭니다.

### 코드 상세 설명

> 줄 번호는 012 커밋 시점의 각 파일 기준입니다.

**① `Rq.java`**

전 (011):

```java
37      public void setCookie(String name, String value) {
38          resp.addCookie(
39                  new Cookie(name, value)
40          );
41      }
```

후 (012):

```java
37      public void setCookie(String name, String value) {
38          Cookie cookie = new Cookie(name, value);
39          cookie.setPath("/");
40          cookie.setHttpOnly(true);
41
42          resp.addCookie(cookie);
43      }
```

- **[38]** 쿠키를 먼저 변수에 담습니다. 011에서는 `addCookie(...)` 안에서 바로 만들었는데, 옵션을 설정하려면 쿠키를 가리킬 이름이 필요하기 때문입니다.
- **[39]** `setPath("/")`: 이 쿠키를 이 서버의 **모든 경로**로 보내라는 설정입니다. 응답 헤더에 `Path=/`가 붙습니다.
- **[40]** `setHttpOnly(true)`: 자바스크립트로 이 쿠키를 읽지 못하게 합니다. 응답 헤더에 `HttpOnly`가 붙습니다.
- **[41]** 설정과 추가를 나누는 빈 줄입니다.
- **[42]** 옵션을 단 쿠키를 응답에 추가합니다.
- `setCookie`로 만드는 쿠키는 **모두** 이 두 옵션을 갖게 됩니다. 011에서 쿠키 코드를 `Rq`로 모아 둔 덕분에 이 한 곳만 고쳤습니다.

**② `ApiV1MemberControllerTest.java`**

```java
99                              Cookie apiKeyCookie = result.getResponse().getCookie("apiKey");
100                             assertThat(apiKeyCookie.getValue()).isEqualTo(member.getApiKey());
101                             assertThat(apiKeyCookie.getPath()).isEqualTo("/");
102                             assertThat(apiKeyCookie.isHttpOnly()).isTrue();
```

- **[101]** 쿠키의 경로가 `/`여야 합니다. 옵션을 안 주면 `getPath()`는 `null`입니다(응답 헤더에 `Path`가 없음).
- **[102]** `isTrue()`: `isHttpOnly()`가 `true`여야 합니다.
- [99~100]은 010에서 만든 그대로입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (23개)

- `Rq`를 고치기 전에 테스트만 먼저 돌려 보면 `로그인`이 [101]에서 `expected: "/" but was: null`로 실패했습니다.

**실제 확인**: 앱을 띄우고 (1) 로그인 응답 헤더를 직접 출력하고, (2) Edge 브라우저에서 Swagger 페이지를 연 뒤 로그인 요청을 보내 **브라우저가 저장한 쿠키**를 확인했습니다(`apiKey` 값은 앞부분만 표시).

| | 전 (011) | 후 (012) |
|---|---|---|
| `Set-Cookie` 헤더 | `apiKey=4334c1e5-…` | `apiKey=4334c1e5-…; Path=/; HttpOnly` |
| 브라우저에 저장된 쿠키의 `path` | `/api/v1/members` (기본값) | `/` |
| 브라우저에 저장된 쿠키의 `httpOnly` | `false` | `true` |
| Swagger 페이지(`/swagger-ui/`)에서 `document.cookie` | `''` | `''` |

- 마지막 줄은 둘 다 빈 문자열이지만 **이유가 다릅니다.** 전에는 쿠키 경로(`/api/v1/members`)가 Swagger 페이지 주소와 달라서 안 보였고, 후에는 경로는 맞지만 `HttpOnly`라서 자바스크립트에 안 보입니다.

**결과 화면**: 응답 본문이 그대로라 Swagger 화면에는 차이가 없으므로 **커밋 변경점**을 캡처했습니다.

![012 변경점](docs/images/012-diff.png)

## 커밋 013: 인증 시 `Authorization` 헤더가 없으면 `apiKey` 쿠키에서 찾기 (51강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `getActor()`가 헤더가 없을 때 요청의 `apiKey` 쿠키에서 키를 꺼냄 |
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | 테스트 `t4` 추가: 헤더 없이 `apiKey` 쿠키만 보내도 내 정보 조회 성공 |

47강에서 정한 "헤더와 쿠키 **둘 다** 받기"를 완성합니다. 010~012에서 서버가 쿠키를 **내려 주게** 했고, 이번에는 서버가 쿠키를 **받아서** 인증에 씁니다.

- 앱: 지금처럼 `Authorization: Bearer {apiKey}` 헤더를 보내면 됩니다.
- 웹: 로그인만 하면 브라우저가 `apiKey` 쿠키를 자동으로 보내므로, 프런트엔드가 키를 **보관할 필요도, 헤더에 넣을 필요도 없습니다.** 키는 `HttpOnly`라 자바스크립트가 읽을 수도 없어 XSS로 털리지 않습니다.
- 둘 다 오면 **헤더가 우선**입니다.

`getActor()`는 모든 인증 API(글·댓글 작성·수정·삭제, 내 정보)가 쓰므로, 이 한 곳을 고쳐서 **모든 API가 쿠키 인증을 지원**하게 됩니다.

### 코드 상세 설명

> 줄 번호는 013 커밋 시점의 각 파일 기준입니다.

**① `Rq.java`**

전 (012):

```java
19      public Member getActor() {
20          String headerAuthorization = req.getHeader("Authorization");
21
22          if (headerAuthorization == null || headerAuthorization.isBlank())
23              throw new ServiceException("401-1", "로그인 후 이용해주세요.");
24
25          if (!headerAuthorization.startsWith("Bearer "))
26              throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");
27
28          String apiKey = headerAuthorization.substring("Bearer ".length()).trim();
29
```

후 (013):

```java
12  import java.util.Arrays;
...
21      public Member getActor() {
22          String apiKey;
23
24          String headerAuthorization = req.getHeader("Authorization");
25
26          if (headerAuthorization != null && !headerAuthorization.isBlank()) {
27              if (!headerAuthorization.startsWith("Bearer "))
28                  throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");
29
30              apiKey = headerAuthorization.substring("Bearer ".length()).trim();
31          } else {
32              apiKey = req.getCookies() == null ?
33                      "" :
34                      Arrays.stream(req.getCookies())
35                              .filter(cookie -> "apiKey".equals(cookie.getName()))
36                              .map(Cookie::getValue)
37                              .findFirst()
38                              .orElse("");
39          }
40
41          if (apiKey.isBlank())
42              throw new ServiceException("401-1", "로그인 후 이용해주세요.");
43
44          Member member = memberService
45                  .findByApiKey(apiKey)
46                  .orElseThrow(() -> new ServiceException("401-3", "API 키가 유효하지 않습니다."));
```

- **[12]** 배열을 스트림으로 바꾸는 `Arrays.stream`을 쓰기 위한 import입니다. (import 한 줄과 빈 줄 하나가 생겨 아래 줄 번호가 2씩 밀렸습니다.)
- **[22]** `apiKey`를 먼저 선언만 합니다. 헤더에서 꺼낼지 쿠키에서 꺼낼지에 따라 값이 정해지므로, 두 갈래([30], [32]) 어느 쪽에서든 채울 수 있게 `if` 바깥에 둡니다.
- **[24]** 헤더를 읽습니다(바뀌지 않음).
- **[26]** **조건이 뒤집혔습니다.** 전에는 "헤더가 없으면 → 401-1"이었는데, 이제는 "헤더가 **있으면** → 헤더에서 키 꺼내기"입니다. 헤더가 없다고 바로 실패하지 않고 쿠키를 보러 갑니다.
  - `!= null && !isBlank()`는 전의 `== null || isBlank()`를 정반대로 뒤집은 것입니다(드모르간 법칙).
- **[27~28]** 헤더가 있는데 `Bearer `로 시작하지 않으면 `401-2`. 전의 [25~26]이 `if` 블록 안으로 들어오면서 한 칸 들여쓰기 됐습니다. 헤더를 보냈다면 형식은 지켜야 합니다.
- **[30]** 헤더에서 키를 꺼냅니다. 전의 [28]과 같고, `String` 선언은 [22]로 옮겨서 대입만 합니다.
- **[31]** `else`: 헤더가 없거나 비었을 때, 즉 **쿠키를 봐야 할 때**입니다.
- **[32~33]** `req.getCookies()`: 요청에 담겨 온 쿠키들을 배열로 줍니다. **쿠키가 하나도 없으면 빈 배열이 아니라 `null`** 을 줍니다. 그래서 `null`이면 키를 빈 문자열(`""`)로 둡니다.
  - `조건 ? A : B`는 삼항 연산자입니다. 조건이 참이면 A, 거짓이면 B가 값이 됩니다.
- **[34]** 쿠키 배열을 스트림으로 바꿉니다.
- **[35]** 이름이 `apiKey`인 쿠키만 남깁니다. `"apiKey".equals(...)`처럼 상수를 앞에 두면 `getName()`이 `null`이어도 예외가 나지 않습니다.
- **[36]** 쿠키에서 값(`apiKey` 문자열)만 꺼냅니다. `Cookie::getValue`는 `cookie -> cookie.getValue()`의 줄임(메서드 참조)입니다.
- **[37]** 첫 번째 것을 고릅니다. 결과는 `Optional<String>`(있을 수도 없을 수도)입니다.
- **[38]** 없으면 빈 문자열입니다. 다른 쿠키는 있는데 `apiKey` 쿠키만 없는 경우입니다.
- **[41~42]** 헤더에서도 쿠키에서도 키를 못 얻었으면 `401-1`, `로그인 후 이용해주세요.` 전의 [22~23]이 하던 "인증 정보 없음" 판단이 이쪽으로 내려왔습니다. 그래서 004의 `t10`(헤더 없이 글 작성 → `401-1`)은 그대로 통과합니다.
- **[44~46]** 키로 회원을 찾고, 없으면 `401-3`(바뀌지 않음). 헤더에서 왔든 쿠키에서 왔든 같은 검사를 받습니다.

**② `ApiV1MemberControllerTest.java`**

```java
135      @Test
136      @DisplayName("내 정보, with apiKey Cookie")
137      void t4() throws Exception {
138          Member actor = memberService.findByUsername("user1").get();
139          String actorApiKey = actor.getApiKey();
140
141          ResultActions resultActions = mvc
142                  .perform(
143                          get("/api/v1/members/me")
144                                  .cookie(new Cookie("apiKey", actorApiKey))
145                  )
146                  .andDo(print());
147
148          Member member = memberService.findByUsername("user1").get();
149
150          resultActions
151                  .andExpect(handler().handlerType(ApiV1MemberController.class))
152                  .andExpect(handler().methodName("me"))
153                  .andExpect(status().isOk())
154                  .andExpect(jsonPath("$.resultCode").value("200-1"))
155                  .andExpect(jsonPath("$.msg").value("%s님의 정보입니다.".formatted(member.getName())))
156                  .andExpect(jsonPath("$.data").exists())
157                  .andExpect(jsonPath("$.data.id").value(member.getId()))
158                  .andExpect(jsonPath("$.data.createDate").value(Matchers.startsWith(member.getCreateDate().toString().substring(0, 20))))
159                  .andExpect(jsonPath("$.data.modifyDate").value(Matchers.startsWith(member.getModifyDate().toString().substring(0, 20))))
160                  .andExpect(jsonPath("$.data.name").value(member.getName()));
161      }
```

- **[134~135]** 마지막 테스트 `t3`(내 정보) 뒤, 클래스 끝 `}` 앞에 추가했습니다.
- **[136~137]** 이름 `내 정보, with apiKey Cookie`, 번호 `t4`.
- **[138~139]** `user1`의 진짜 `apiKey`를 꺼냅니다.
- **[143]** `GET /api/v1/members/me`, 009의 내 정보 API입니다.
- **[144]** **`t3`과 다른 유일한 줄.** `.header("Authorization", ...)` 대신 `.cookie(new Cookie("apiKey", ...))`로 **쿠키만** 보냅니다. 브라우저가 쿠키를 자동으로 붙여 보내는 상황을 흉내 낸 것입니다. `Cookie` import는 010에서 이미 추가했습니다.
- **[146]** 요청·응답을 콘솔에 찍습니다.
- **[148~160]** 검사 내용은 `t3`과 **똑같습니다.** 헤더로 인증하든 쿠키로 인증하든 결과가 같아야 한다는 뜻입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (24개)

- `Rq`를 고치기 전에 테스트만 먼저 돌려 보면 `내 정보, with apiKey Cookie`가 [153]에서 `Status expected:<200> but was:<401>`로 실패했습니다. 헤더가 없어서 쿠키를 보기도 전에 `401-1`이 났기 때문입니다.

**결과 화면**: Edge 브라우저에서 Swagger 페이지를 열고 `user1`로 **로그인 요청만** 보내 `apiKey` 쿠키(`Path=/`)를 받은 뒤, `Authorization` 헤더를 **붙이지 않고** `GET /api/v1/members/me`를 실행했습니다. 화면의 Curl에 헤더가 없지만, 브라우저가 쿠키를 자동으로 함께 보냅니다.

| 전 (012) | 후 (013) |
|---|---|
| 401, `401-1`, `로그인 후 이용해주세요.` (쿠키를 보냈지만 서버가 안 봄) | 200, `200-1`, `유저1님의 정보입니다.` (쿠키로 인증) |

전:

![013 전](docs/images/013-before.png)

후:

![013 후](docs/images/013.png)

## 커밋 014: `getActor` 리팩토링, `Rq.getHeader`·`getCookieValue` 추가 (52강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | 헤더 읽기를 `getHeader(name, defaultValue)`로, 쿠키 값 읽기를 `getCookieValue(name, defaultValue)`로 분리하고 `null` 처리를 `Optional`로 바꿈. `getActor()`는 두 메서드를 부르도록 단순해짐 |

**동작은 그대로인 리팩토링**입니다. 참고 코드는 52강을 작은 커밋 셋(쿠키 `null` 체크를 `Optional`로 → `getCookieValue` 분리 → `getHeader` 분리)으로 나눴는데, 모두 같은 메서드를 다듬는 일이라 하나로 묶었습니다.

- `getActor()` 안에 "헤더 읽기", "쿠키 배열에서 값 찾기" 같은 **낮은 수준의 일**이 섞여 있어 인증 흐름(헤더 → 쿠키 → 키 확인 → 회원 찾기)이 잘 안 보였습니다. 낮은 수준의 일을 이름 있는 메서드로 빼서 `getActor()`가 **흐름만** 보이게 합니다.
- 두 메서드는 "없으면 `null`" 대신 **기본값**을 돌려줍니다. 부르는 쪽에서 `null` 검사를 안 해도 됩니다.

### 코드 상세 설명

> 줄 번호는 014 커밋 시점의 파일 기준입니다.

전 (013):

```java
24          String headerAuthorization = req.getHeader("Authorization");
25
26          if (headerAuthorization != null && !headerAuthorization.isBlank()) {
...
31          } else {
32              apiKey = req.getCookies() == null ?
33                      "" :
34                      Arrays.stream(req.getCookies())
35                              .filter(cookie -> "apiKey".equals(cookie.getName()))
36                              .map(Cookie::getValue)
37                              .findFirst()
38                              .orElse("");
39          }
```

후 (014):

```java
13  import java.util.Optional;
...
22      public Member getActor() {
23          String apiKey;
24
25          String headerAuthorization = getHeader("Authorization", "");
26
27          if (!headerAuthorization.isBlank()) {
28              if (!headerAuthorization.startsWith("Bearer "))
29                  throw new ServiceException("401-2", "Authorization 헤더가 Bearer 형식이 아닙니다.");
30
31              apiKey = headerAuthorization.substring("Bearer ".length()).trim();
32          } else {
33              apiKey = getCookieValue("apiKey", "");
34          }
...
46      private String getHeader(String name, String defaultValue) {
47          return Optional
48                  .ofNullable(req.getHeader(name))
49                  .filter(headerValue -> !headerValue.isBlank())
50                  .orElse(defaultValue);
51      }
52
53      private String getCookieValue(String name, String defaultValue) {
54          return Arrays.stream(Optional.ofNullable(req.getCookies()).orElse(new Cookie[0]))
55                  .filter(cookie -> name.equals(cookie.getName()))
56                  .map(Cookie::getValue)
57                  .filter(value -> value != null && !value.isBlank())
58                  .findFirst()
59                  .orElse(defaultValue);
60      }
```

**`getActor()` 쪽**

- **[13]** `Optional`을 쓰기 위한 import입니다. (한 줄이 생겨 아래 줄 번호가 1씩 밀렸습니다.)
- **[25]** 헤더를 `req.getHeader(...)` 대신 `getHeader("Authorization", "")`로 읽습니다. 헤더가 없거나 비었으면 `null`이 아니라 **기본값 `""`** 이 옵니다.
- **[27]** 그래서 `null` 검사(`!= null &&`)가 필요 없어졌습니다. "비어 있지 않으면"만 보면 됩니다.
- **[28~31]** 헤더 형식 검사와 키 꺼내기(바뀌지 않음).
- **[33]** 쿠키 찾기 7줄이 `getCookieValue("apiKey", "")` 한 줄이 됐습니다. "`apiKey` 쿠키 값, 없으면 `""`"라고 읽힙니다.
- 나머지 [36~43](키가 비면 `401-1`, 회원 찾기, `401-3`)는 바뀌지 않았습니다.

**`getHeader(name, defaultValue)`**

- **[46]** `private`: `Rq` 안에서만 쓰는 도우미입니다. 헤더 이름과, 값이 없을 때 돌려줄 기본값을 받습니다.
- **[47~48]** `Optional.ofNullable(값)`: 값이 `null`일 수도 있음을 나타내는 상자에 담습니다. `null`이면 빈 상자가 됩니다.
- **[49]** `.filter(…)`: 상자 안의 값이 조건(비어 있지 않음)을 만족하지 않으면 빈 상자로 만듭니다. 그래서 `""`나 `"   "` 같은 헤더도 "없음"으로 취급합니다.
- **[50]** `.orElse(defaultValue)`: 상자가 비었으면 기본값, 아니면 안의 값을 꺼냅니다.
- 결과적으로 전의 `headerAuthorization != null && !headerAuthorization.isBlank()` 검사를 이 메서드가 대신 합니다.

**`getCookieValue(name, defaultValue)`**

- **[53]** 쿠키 이름과 기본값을 받습니다. 이름을 매개변수로 받으므로 `apiKey`가 아닌 다른 쿠키도 같은 방법으로 읽을 수 있습니다.
- **[54]** `req.getCookies()`는 쿠키가 없으면 `null`을 줍니다. `Optional.ofNullable(...).orElse(new Cookie[0])`로 `null`이면 **빈 배열**로 바꿉니다. 빈 배열의 스트림은 아무것도 흘려보내지 않으므로 결국 [59]의 기본값이 나옵니다. 전의 삼항 연산자(`== null ? "" : …`)를 대신합니다.
- **[55]** 이름이 일치하는 쿠키만 남깁니다. 전에는 `"apiKey"`로 고정이었고, 이제 매개변수 `name`입니다.
- **[56]** 쿠키에서 값만 꺼냅니다.
- **[57]** **새로 생긴 줄.** 값이 `null`이거나 비어 있으면 버립니다. 예를 들어 `apiKey=` 처럼 값 없는 쿠키는 "없음"으로 취급합니다.
  - 전에도 빈 값이면 [36]의 `apiKey.isBlank()`에서 `401-1`이 났으므로 **응답은 같습니다.** 다만 이제 `getCookieValue`만 따로 써도 빈 값이 나오지 않게 메서드 스스로 걸러 줍니다.
- **[58~59]** 첫 번째 값을 고르고, 없으면 기본값입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (24개). 헤더 인증(`t1` 등), 헤더 없음(`t10`, `401-1`), 잘못된 키(`t11`, `401-3`), 쿠키 인증(`t4`) 테스트가 모두 그대로 통과하므로 동작이 바뀌지 않았음을 확인했습니다.

앱을 띄워서도 확인했습니다. 브라우저에서 로그인만 하고 헤더 없이 `GET /api/v1/members/me` → 200(쿠키 인증), `Authorization` 헤더로 `DELETE /api/v1/posts/9999` → 인증 통과 후 404(글 없음). 013과 같습니다.

**결과 화면**: 동작이 그대로이므로 **커밋 변경점**을 캡처했습니다.

![014 변경점](docs/images/014-diff.png)
