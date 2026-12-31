## IDOR와 BOLA의 관계

로그인한 사용자가 주문 조회 기능을 쓸 수 있다고 해서 모든 주문을 볼 수 있는 것은 아니다. 서버는 **이 사용자가 해당 주문에 대해 요청한 작업을 할 권한이 있는지** 확인해야 한다.

- **IDOR(Insecure Direct Object Reference)**: 서버가 요청에 담긴 주문 번호나 파일명으로 대상을 직접 찾으면서 접근 권한을 제대로 확인하지 않아, 사용자가 참조값을 바꾸면 권한이 없는 대상에도 접근할 수 있는 취약점이다.
- **BOLA(Broken Object Level Authorization)**: API가 특정 객체에 대한 사용자의 작업 권한을 검사하지 않거나 잘못 판단하는 문제다. OWASP API Security Top 10의 API1:2023 항목이다.

예를 들어 본인 주문만 공개하는 서비스에서 다른 고객의 주문 번호를 지정했을 때 그 주문이 반환된다면 두 용어가 모두 적용된다. IDOR는 **객체를 직접 가리키는 값**에, BOLA는 **객체별 권한 검사 실패**에 초점을 둔다. 주문 번호를 노출하는 것 자체가 취약점은 아니다.

## 예방과 회귀 테스트

- 사용자와 소속 조직은 서버가 검증한 인증 정보에서 확인한다. 본인 주문만 조회할 수 있다면 전체 주문에서 번호로 찾는 대신, 해당 사용자의 주문 범위 안에서 찾는다.
- 조회·수정·삭제 권한을 따로 판단한다. 예를 들어 문서를 읽기 전용으로 공유받은 사용자는 내용을 볼 수 있지만 수정하거나 삭제할 수 없어야 한다.
- 무작위 UUID는 식별자를 추측하기 어렵게 할 뿐이다. 식별자를 이미 아는 사용자에게도 같은 인가 규칙을 적용한다.
- 테스트에 문서 소유자, 읽기 전용 공유 대상, 공유받지 않은 사용자를 둔다. 각 사용자의 허용·거부 결과를 확인하고, 거부된 쓰기 작업은 원본을 변경하지 않았는지도 검증한다.

## 참고 자료

- [OWASP – Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
- [OWASP API Security Top 10 – API1:2023 Broken Object Level Authorization](https://owasp.org/API-Security/editions/2023/en/0xa1-broken-object-level-authorization/)

## Related
- [[spring-security]]