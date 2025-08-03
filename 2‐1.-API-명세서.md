
# 📋 책갈피 API 명세서

| 항목 | 내용 |
| --- | --- |
| **API 주소** | [https://server.bookmark.soop.run/](https://server.bookmark.soop.run/) |
| **헤더 (Header)** | `Authorization: Bearer {token}` |

---

## 1. 인증 및 토큰 처리

- 클라이언트는 로그인 시 **엑세스 토큰(Access Token)**을 로컬 저장소(localStorage)에 저장합니다.
- API 요청 시, 로컬 저장소에서 엑세스 토큰을 꺼내 `Authorization` 헤더에 `Bearer {token}` 형식으로 포함시켜야 합니다.
- 서버는 해당 토큰을 통해 유저 아이디를 식별합니다.
- 만약 토큰이 없거나 유효하지 않으면, 서버가 **401 Unauthorized** 응답을 반환합니다.
- 401 응답을 받으면 클라이언트는 로그인 페이지로 리다이렉트해야 합니다.

---

## 2. 주요 요청 흐름

| 단계 | 설명 |
| --- | --- |
| 1 | 로그인 후 발급받은 토큰을 로컬 저장소에 저장 |
| 2 | API 요청 시 토큰을 헤더에 담아 서버로 전송 |
| 3 | 서버는 토큰을 검증하고 유저 정보를 반환 |
| 4 | 토큰이 없거나 만료 시, 401 응답 처리 및 로그인 페이지 이동 |

---

## 3. 참고

- **토큰 저장 위치** : `localStorage`
- **헤더 키** : `Authorization`
- **토큰 타입** : Bearer 토큰
- **응답 코드** : 401 Unauthorized (인증 실패 시)


