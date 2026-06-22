# Spring Security + JWT 인증 + MVC 인가 구조

## 1. 한 줄 요약

현재 백엔드 인증/인가 구조는 다음과 같이 설명할 수 있다.

```text
Spring Security: 공통 웹 보안 설정과 Stateless 정책 담당
JWT: 로그인 사용자를 증명하는 인증 수단
Spring MVC Interceptor: @LoginRequired, @AdminOnly 기반 인가 담당
```

즉, 이 프로젝트는 Spring Security의 `authorizeHttpRequests`로 API 접근 권한을 직접 판단하지 않는다. Spring Security Filter Chain에서는 CORS, CSRF 비활성화, 기본 로그인 방식 비활성화, 세션 미사용 정책을 설정하고, 실제 API 접근 가능 여부는 Spring MVC의 `AuthInterceptor`에서 판단한다.

## 2. 전체 요청 흐름

JWT 도입 후 보호 API 요청 흐름은 다음과 같다.

```text
Client
  |
  | Authorization: Bearer {accessToken}
  v
Spring Security Filter Chain
  |
  | CORS 처리
  | CSRF 비활성화
  | formLogin/httpBasic/logout 비활성화
  | SessionCreationPolicy.STATELESS
  | anyRequest().permitAll()
  v
Spring MVC
  |
  v
AuthInterceptor
  |
  | @LoginRequired / @AdminOnly 확인
  | Authorization 헤더에서 JWT 추출
  | JWT 서명과 만료 시간 검증
  | memberId, isAdmin 추출
  | request attribute에 저장
  v
Controller
  |
  | @LoginMemberId Long memberId 주입
  v
Service
```

중요한 점은 Spring Security를 사용하지 않는 것이 아니라, Spring Security가 맡는 책임과 MVC Interceptor가 맡는 책임을 분리했다는 것이다.

## 3. 인증과 인가의 구분

### 인증

인증은 "요청한 사용자가 누구인지 확인하는 것"이다.

이 프로젝트에서는 로그인 시 이메일과 비밀번호를 검증하고, 검증에 성공하면 JWT access token을 발급한다.

```text
POST /api/auth/login
email/password 검증
JWT accessToken 발급
```

이후 클라이언트는 보호 API를 호출할 때 다음 헤더를 보낸다.

```http
Authorization: Bearer {accessToken}
```

서버는 JWT를 검증하고 토큰 안의 `memberId`, `isAdmin` 값을 꺼내 현재 사용자를 식별한다.

### 인가

인가는 "인증된 사용자가 이 API에 접근할 권한이 있는지 판단하는 것"이다.

이 프로젝트에서는 다음 커스텀 어노테이션으로 인가 정책을 표현한다.

```java
@LoginRequired
```

로그인한 사용자만 접근할 수 있는 API를 의미한다.

```java
@AdminOnly
```

관리자만 접근할 수 있는 API를 의미한다.

`AuthInterceptor`는 컨트롤러 실행 전에 이 어노테이션을 확인하고, JWT에서 꺼낸 `memberId`, `isAdmin` 값을 기준으로 접근 가능 여부를 판단한다.

## 4. Spring Security의 역할

현재 `SecurityConfig`의 핵심 설정은 다음과 같다.

```java
return http
        .cors(Customizer.withDefaults())
        .csrf(AbstractHttpConfigurer::disable)
        .formLogin(AbstractHttpConfigurer::disable)
        .httpBasic(AbstractHttpConfigurer::disable)
        .logout(AbstractHttpConfigurer::disable)
        .sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(authorize -> authorize
                .requestMatchers(HttpMethod.OPTIONS, "/**").permitAll()
                .anyRequest().permitAll()
        )
        .build();
```

각 설정의 의미는 다음과 같다.

| 설정 | 의미 |
| --- | --- |
| `cors()` | 프론트엔드에서 API를 호출할 수 있도록 CORS 설정 적용 |
| `csrf().disable()` | 세션 기반 웹 폼 로그인이 아니므로 CSRF 보호 비활성화 |
| `formLogin().disable()` | Spring Security 기본 폼 로그인 미사용 |
| `httpBasic().disable()` | HTTP Basic 인증 미사용 |
| `logout().disable()` | Spring Security 기본 로그아웃 미사용 |
| `SessionCreationPolicy.STATELESS` | 서버 세션으로 인증 상태를 저장하지 않음 |
| `anyRequest().permitAll()` | Spring Security 단계에서는 API 접근을 막지 않음 |

`anyRequest().permitAll()` 때문에 Spring Security가 아무 일도 하지 않는다고 오해할 수 있다. 하지만 이 설정은 "인가 판단을 Spring Security Filter Chain에서 하지 않는다"는 의미에 가깝다.

이 프로젝트의 실제 인가는 MVC 계층의 `AuthInterceptor`가 담당한다.

## 5. JWT의 역할

JWT는 로그인 상태를 서버 세션에 저장하지 않고, 클라이언트가 들고 다니는 토큰으로 인증 정보를 전달하는 방식이다.

JWT는 보통 다음 세 부분으로 구성된다.

```text
header.payload.signature
```

| 영역 | 의미 |
| --- | --- |
| header | 토큰 타입과 서명 알고리즘 정보 |
| payload | 사용자 식별자, 권한, 만료 시간 같은 claim |
| signature | header와 payload가 위조되지 않았는지 검증하기 위한 서명 |

이 프로젝트의 JWT에는 다음 정보가 들어간다.

```text
subject: memberId
isAdmin: 관리자 여부
issuedAt: 발급 시간
expiration: 만료 시간
```

주의할 점은 JWT payload는 암호화된 비밀 저장소가 아니라는 것이다. 클라이언트가 payload 내용을 볼 수 있다. 따라서 비밀번호, 주민등록번호, API key 같은 민감 정보는 JWT에 넣으면 안 된다.

JWT의 핵심은 "숨김"이 아니라 "위조 방지"다. 사용자가 payload의 `isAdmin` 값을 임의로 `true`로 바꾸면 signature가 맞지 않게 되고, 서버의 검증에서 실패한다.

## 6. JWT 설정 관리

JWT에는 서명용 secret key가 필요하다.

이 프로젝트는 민감 설정을 별도 `backend-secret` 레포에서 관리하므로, JWT secret도 일반 백엔드 레포가 아니라 `application-secret.yml`에서 관리한다.

일반 백엔드 레포의 `application.yml`에는 비밀이 아닌 설정만 둔다.

```yaml
jwt:
  access-token-expiration-millis: ${JWT_ACCESS_TOKEN_EXPIRATION_MILLIS:3600000}
```

secret 레포의 `application-secret.yml`에는 JWT secret을 둔다.

```yaml
jwt:
  secret: ${JWT_SECRET:...}
```

이렇게 분리한 이유는 다음과 같다.

```text
jwt.secret: 토큰 서명에 쓰이는 민감 정보이므로 secret 레포에서 관리
jwt.access-token-expiration-millis: 민감 정보가 아니므로 일반 설정에서 관리
```

`JwtTokenProvider`는 `jwt.secret`이 없거나 만료 시간이 0 이하이면 애플리케이션 시작 시 명확한 설정 오류를 발생시킨다.

## 7. 로그인 흐름

로그인 흐름은 다음과 같다.

```text
1. 클라이언트가 POST /api/auth/login 호출
2. AuthController가 LoginRequest를 받음
3. AuthService가 이메일로 회원 조회
4. PasswordEncoder로 비밀번호 검증
5. 검증 성공 시 JwtTokenProvider가 accessToken 생성
6. LoginResponse에 memberId, name, isAdmin, accessToken 반환
```

로그인 응답 DTO는 다음 정보를 가진다.

```java
public record LoginResponse(
        Long memberId,
        String name,
        boolean isAdmin,
        String accessToken
) {
}
```

세션 방식에서는 로그인 성공 후 서버가 `HttpSession`에 사용자 정보를 저장했다.

```text
과거:
서버 세션에 memberId, isAdmin 저장
브라우저는 JSESSIONID 쿠키 사용
```

JWT 방식에서는 서버가 로그인 상태를 세션에 저장하지 않는다.

```text
현재:
서버는 JWT accessToken 발급
클라이언트는 accessToken을 저장하고 요청마다 Authorization 헤더로 전송
```

## 8. 보호 API 요청 흐름

로그인이 필요한 API의 흐름은 다음과 같다.

```text
1. 클라이언트가 Authorization: Bearer {accessToken} 헤더로 요청
2. Spring Security Filter Chain 통과
3. Spring MVC 진입
4. AuthInterceptor 실행
5. 컨트롤러나 메서드에 @LoginRequired 또는 @AdminOnly가 있는지 확인
6. JWT 추출 및 검증
7. JWT에서 memberId, isAdmin 추출
8. request attribute에 저장
9. 컨트롤러 실행
```

`AuthInterceptor`는 JWT에서 꺼낸 값을 request attribute에 저장한다.

```java
request.setAttribute(AuthConst.MEMBER_ID, memberId);
request.setAttribute(AuthConst.IS_ADMIN, isAdmin);
```

request attribute를 사용하는 이유는 인터셉터와 컨트롤러 파라미터 해석기가 같은 HTTP 요청 안에서 데이터를 공유해야 하기 때문이다. 이 값은 요청 하나가 처리되는 동안만 존재하고, 서버 세션처럼 계속 저장되지 않는다.

## 9. @LoginRequired와 @AdminOnly

`@LoginRequired`는 로그인한 사용자만 접근할 수 있는 API를 표시한다.

```java
@LoginRequired
@GetMapping("/me")
public MemberResponse getMyMember(@LoginMemberId Long memberId) {
    return memberService.getMyMember(memberId);
}
```

이 경우 `AuthInterceptor`는 JWT가 없거나 유효하지 않으면 `401 Unauthorized`를 반환한다.

`@AdminOnly`는 관리자만 접근할 수 있는 API를 표시한다.

```java
@AdminOnly
@PostMapping
public ResponseEntity<NoticeIdResponse> createNotice(
        @Valid @RequestBody NoticeRequest request,
        @LoginMemberId Long memberId
) {
    return ResponseEntity.status(HttpStatus.CREATED)
            .body(noticeService.createNotice(memberId, request));
}
```

이 경우 JWT가 없으면 `401 Unauthorized`, JWT는 있지만 관리자가 아니면 `403 Forbidden`을 반환한다.

```text
401 Unauthorized: 인증되지 않음
403 Forbidden: 인증은 되었지만 권한이 없음
```

## 10. @LoginMemberId의 역할

컨트롤러는 현재 로그인한 회원 ID가 필요하지만, JWT를 직접 파싱하면 안 된다. 컨트롤러가 JWT 구조를 알게 되면 인증 방식에 강하게 의존하게 된다.

그래서 `@LoginMemberId`와 `LoginMemberIdArgumentResolver`를 사용한다.

```java
public RouteResponse calculateRoute(
        @Valid @RequestBody RouteRequest request,
        @LoginMemberId Long memberId
) {
    return routeService.calculateRoute(memberId, request);
}
```

`LoginMemberIdArgumentResolver`는 request attribute에서 `memberId`를 꺼내 컨트롤러 파라미터에 넣어준다.

```java
Object memberId = request.getAttribute(AuthConst.MEMBER_ID);
```

따라서 컨트롤러는 다음 사실만 알면 된다.

```text
현재 로그인한 사용자 ID가 필요하다.
그 값은 @LoginMemberId로 받는다.
```

JWT를 어떻게 검증하는지, 어떤 claim에 memberId가 들어있는지는 컨트롤러가 몰라도 된다.

## 11. 로그아웃 처리

세션 방식에서는 로그아웃할 때 서버 세션을 무효화한다.

```text
session.invalidate()
```

JWT 방식에서는 서버가 로그인 상태를 저장하지 않기 때문에 기본 로그아웃은 클라이언트가 토큰을 삭제하는 방식이다.

```text
클라이언트 저장소에서 accessToken 삭제
```

따라서 현재 `/api/auth/logout`은 서버에서 세션을 제거하지 않고 성공 응답만 반환한다.

만약 "이미 발급한 토큰을 즉시 무효화"해야 한다면 추가 설계가 필요하다.

가능한 방식은 다음과 같다.

| 방식 | 설명 |
| --- | --- |
| Access token 짧은 만료 시간 | 탈취 피해 시간을 줄임 |
| Refresh token 저장소 | access token 재발급을 서버가 통제 |
| Token blacklist | 로그아웃된 access token을 서버 저장소에 기록 |
| Token version | 사용자별 token version을 두고 과거 토큰 무효화 |

현재 구현은 기본 JWT access token 방식이며, refresh token과 blacklist는 포함하지 않는다.

## 12. 왜 Spring Security 인가로 전면 이전하지 않았나

Spring Security의 정석적인 JWT 구조는 보통 다음과 같다.

```text
OncePerRequestFilter
  -> JWT 검증
  -> SecurityContextHolder에 Authentication 저장
  -> authorizeHttpRequests 또는 @PreAuthorize로 인가
```

하지만 이 프로젝트는 이미 MVC 계층에 다음 구조가 있었다.

```text
@LoginRequired
@AdminOnly
AuthInterceptor
@LoginMemberId
```

이 구조는 컨트롤러 메서드 단위로 접근 의도를 명확히 표현하고 있었고, 기존 코드와 테스트도 이 구조를 기준으로 작성되어 있었다.

따라서 JWT 도입 시 전체 인가 구조를 Spring Security로 옮기지 않고, 기존 MVC 인가 구조를 유지했다.

이번 설계 결정은 다음과 같이 정리할 수 있다.

```text
기존 구조 유지: @LoginRequired, @AdminOnly, AuthInterceptor
변경한 부분: 인증 상태 저장 방식
과거 저장 방식: HttpSession
현재 저장 방식: JWT accessToken
```

이 방식의 장점은 변경 범위가 작고, 기존 컨트롤러의 의도를 유지할 수 있다는 점이다.

단점은 Spring Security의 권한 관리 기능을 적극적으로 활용하지 않는다는 점이다. 향후 권한 정책이 복잡해지면 `SecurityContextHolder`, `@AuthenticationPrincipal`, `@PreAuthorize` 기반 구조로 이전하는 것을 검토할 수 있다.

## 13. 면접 설명 예시

다음과 같이 설명하면 된다.

```text
저희 프로젝트는 기존에 Spring MVC 인터셉터 기반으로 인가를 처리하고 있었습니다.
컨트롤러나 메서드에 @LoginRequired, @AdminOnly를 붙이면 AuthInterceptor가 이를 확인하고 접근 여부를 판단하는 구조였습니다.

JWT를 도입하면서 이 인가 구조를 Spring Security로 전면 이전하지는 않았습니다.
대신 Spring Security는 CORS, CSRF 비활성화, 기본 로그인 방식 비활성화, Stateless 세션 정책 같은 공통 보안 설정을 담당하게 두었습니다.

인증 상태 저장 방식은 기존 HttpSession에서 JWT access token으로 변경했습니다.
로그인 성공 시 memberId와 isAdmin을 담은 JWT를 발급하고, 이후 요청에서는 Authorization Bearer 헤더의 토큰을 AuthInterceptor가 검증합니다.
검증에 성공하면 토큰에서 memberId와 isAdmin을 꺼내 request attribute에 저장하고, @LoginMemberId ArgumentResolver가 컨트롤러 파라미터로 memberId를 주입합니다.

즉, Spring Security + JWT 인증 + MVC 인가 구조입니다.
이 선택은 기존 코드의 인가 표현 방식을 유지하면서 서버 세션 의존성을 제거하기 위한 점진적 개선이었습니다.
```

## 14. 현재 구조의 장단점

### 장점

- 서버 세션에 인증 상태를 저장하지 않는다.
- 기존 `@LoginRequired`, `@AdminOnly` 기반 인가 구조를 유지할 수 있다.
- 컨트롤러가 JWT 파싱이나 헤더 처리에 직접 의존하지 않는다.
- `@LoginMemberId`로 현재 사용자 ID를 명확하게 주입받을 수 있다.
- JWT secret을 `backend-secret` 레포에서 관리하여 민감 정보 노출 위험을 줄인다.

### 단점

- Spring Security의 `SecurityContextHolder` 기반 인증 객체를 사용하지 않는다.
- `@AuthenticationPrincipal`, `@PreAuthorize` 같은 Spring Security 기능과 직접 연결되어 있지 않다.
- access token만 사용하는 구조라 토큰 탈취 시 즉시 무효화가 어렵다.
- refresh token, blacklist 같은 고급 토큰 관리 기능은 별도 구현이 필요하다.

## 15. 향후 개선 방향

현재 구현은 프로젝트 규모와 기존 구조를 고려한 현실적인 JWT 도입이다.

향후 다음 요구가 생기면 구조를 확장할 수 있다.

| 요구 | 개선 방향 |
| --- | --- |
| 로그인 유지 시간 연장 | refresh token 도입 |
| 로그아웃 즉시 토큰 무효화 | token blacklist 또는 token version 도입 |
| 권한 종류 증가 | role claim 확장 또는 권한 테이블 분리 |
| Spring Security 기능 활용 | JWT filter + SecurityContextHolder 구조로 이전 |
| 메서드 단위 권한 복잡화 | `@PreAuthorize` 도입 검토 |

다만 현재 단계에서는 다음 기준을 유지하는 것이 좋다.

```text
인가 정책이 단순하다면 MVC Interceptor 유지
권한 정책이 복잡해지면 Spring Security 인가로 이전 검토
```

## 16. 용어 정리

| 용어 | 의미 |
| --- | --- |
| 인증 | 사용자가 누구인지 확인 |
| 인가 | 사용자가 특정 API에 접근할 권한이 있는지 확인 |
| JWT | 서명된 토큰으로 사용자 정보를 전달하는 방식 |
| Access Token | API 요청 시 사용하는 짧은 수명의 토큰 |
| Refresh Token | Access Token을 재발급받기 위한 긴 수명의 토큰 |
| Claim | JWT payload에 들어가는 정보 조각 |
| Bearer Token | 토큰을 가진 사람이 권한을 가진다고 보는 인증 방식 |
| Stateless | 서버가 클라이언트 로그인 상태를 세션에 저장하지 않는 방식 |
| Interceptor | Spring MVC에서 컨트롤러 실행 전후 요청을 가로채는 구성 요소 |
| Filter | Servlet/Spring Security 계층에서 MVC보다 앞단의 요청을 처리하는 구성 요소 |

