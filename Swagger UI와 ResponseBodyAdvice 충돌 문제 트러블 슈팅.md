# Swagger UI와 ResponseBodyAdvice 충돌 문제 해결

## 문제 상황

### 1. 증상

- `http://localhost:8081/swagger-ui.html` 접근 시 ClassCastException 발생
- 에러 메시지: `class com.threadly.notification.commons.response.ApiResponse cannot be cast to class [B`
- Swagger UI가 정상적으로 로드되지 않음

#### 에러 로그

```text
java.lang.ClassCastException:
class com.threadly.notification.commons.response.ApiResponse cannot
be cast to class [ B (com.threadly.notification.commons.response.ApiResponse is in unnamed module of loader'app'; [ B is in module java.base of loader 'bootstrap') at org.springframework.http.converter.ByteArrayHttpMessageConverter.
getContentLength(ByteArrayHttpMessageConverter.java:38)
at org.springframework.http.converter.AbstractHttpMessageConverter.
addDefaultHeaders(AbstractHttpMessageConverter.java:268)
at org.springframework.http.converter.AbstractHttpMessageConverter.
write(AbstractHttpMessageConverter.java:210)
```

## 2. 원인 분석

### 1. ResponseBodyAdvice가 모든 응답을 래핑

`ResponseWrapperAdvice`가 모든 HTTP 응답을 `ApiResponse.success(body)`로 래핑하도록 구현됨

```java

@RestControllerAdvice()
public class ResponseWrapperAdvice implements ResponseBodyAdvice<Object> {

  @Override
  public Object beforeBodyWrite(Object body, MethodParameter returnType, ...) {
    // 모든 응답을 ApiResponse로 래핑하고 있음
    return ApiResponse.success(body);
  }
}
```

### 2. Swagger OpenAPI JSON 응답 충돌

- Swagger UI는 `/v3/api-docs` 엔드포인트에서 OpenAPI JSON을 가져옴
- 이 JSON 응답도 `ApiResponse`로 래핑되면서 타입 충돌 발생
- Spring의 ByteArrayHttpMessageConverter가 ApiResponse를 byte array로 변환하려다 실패

### 3. 타입 변환 과정에서의 문제

```
OpenAPI JSON → ResponseBodyAdvice → ApiResponse<OpenAPI JSON> → ByteArrayHttpMessageConverter → ClassCastException
```

---

## 해결 과정

### 1. supports: Jackson 컨버터만 허용

- AbstractJackson2HttpMessageConverter 기반일 때만 Advice가 동작하도록 범위 축소.
- HTML/바이너리 컨버터와의 구조적 충돌 제거.

### 2. 경로 제외 

- 다음 경로는 그냥 통과
    - `/actuator`
    - `/swagger-ui`
    - `/v3/api-docs`
    - `/swagger-ui.html`

### 3. JSON 타입만 래핑

- `Content-Type`이 `application/json` 또는 `*+json(application/problem+json, hal+json 등)`일 때만 래핑.
- `selectedContentType == null`이면 통과.

### 4. 파일/바이너리/스트리밍/SSE는 스킵

- `byte[]`, `Resource`, `SseEmitter`, `StreamingResponseBody` 응답은 래핑 제외

### **최종 코드**

```java

@Override
public boolean supports(MethodParameter returnType,
    Class<? extends HttpMessageConverter<?>> converterType) {

  /*Jackson 컨버터만 허용*/
  return org.springframework.http.converter.json.AbstractJackson2HttpMessageConverter.class
      .isAssignableFrom(converterType);
}

@Override
public Object beforeBodyWrite(Object body, MethodParameter returnType,
    MediaType selectedContentType, Class<? extends HttpMessageConverter<?>> selectedConverterType,
    ServerHttpRequest request, ServerHttpResponse response) {
  String path = request.getURI().getPath();

  /*경로 제외*/
  if (path.startsWith("/actuator") ||
      path.startsWith("/swagger-ui") ||
      path.startsWith("/v3/api-docs") ||
      path.equals("/swagger-ui.html")) {
    return body;
  }

  /*Json타입이 아니면 body 그대로 리턴*/
  if (selectedContentType == null) {
    return body;
  }
  boolean isJson = selectedContentType.isCompatibleWith(MediaType.APPLICATION_JSON) ||
      (selectedContentType.getSubtype() != null
          && selectedContentType.getSubtype().endsWith("+json"));
  if (!isJson) {
    return body;
  }

  /*file, binary, streaming, sse 스킵*/
  if (body instanceof byte[]
      || body instanceof org.springframework.core.io.Resource
      || body instanceof org.springframework.web.servlet.mvc.method.annotation.SseEmitter
      || body instanceof org.springframework.web.servlet.mvc.method.annotation.StreamingResponseBody) {
    return body;
  }

  if (body instanceof ErrorResponse) {
    return ApiResponse.fail(((ErrorResponse) body).getErrorCode());
  }

  return ApiResponse.success(body);
}
```

---

## 결론

### 1. `ResponseBodyAdvice` 설계 시 고려사항

- 모든 경로에 적용하기 전에 제외해야 할 경로들을 미리 식별
- 시스템 내부 API (`/actuator`, `/swagger-ui`, `/v3/api-docs` 등) 제외
- 특정 컨트롤러나 메소드를 대상으로 한정적 적용 고려
- `₩ResponseBodyAdvice`에서 Swagger 경로 제외 확인
- `SecurityConfig`에서 Swagger 경로 허용 확인
- OpenAPI 설정 파일 존재 확인
- Controller에 적절한 Swagger 애노테이션 적용 확인

### 2. 디버깅

```bash
# 애플리케이션 로그에서 에러 확인
tail -f logs/application.log | grep -E "(ClassCastException|ResponseBodyAdvice)"

# Swagger 관련 엔드포인트 직접 테스트
curl -v http://localhost:8081/v3/api-docs
curl -v http://localhost:8081/swagger-ui.html
```

## 3. 관련 파일

- `ResponseWrapperAdvice.java`: ResponseBodyAdvice 구현
- `OpenApiConfig.java`: Swagger 설정
- `SecurityConfig.java`: Security 설정에서 Swagger 경로 허용