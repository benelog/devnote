## Harness Engineering

* [모든 코드가 엉망이다, 내 코드만 빼고 [영상]](https://news.hada.io/topic?id=38035) (GeekNews, 2026.11.29)
    - 해설 영상: [AI 코드 슬롭 안 만드는 법 — SpaceX Grok Bot 팀이 PR 1만 개를 내보내고 0.5%만 되돌린 장치들](https://www.youtube.com/watch?v=ueA116hO_ho) (AgentOS)
    - 원본 발표: [All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI](https://www.youtube.com/watch?v=O_zcc6Xl12g) (AI Engineer)
    - Lauren Tan의 발표를 정리한 글로, 에이전트 자동화보다 코드베이스 정돈과 신뢰할 수 있는 검증 환경 구축이 먼저라고 강조
    - 자연어 지침을 늘리기보다 API 설계·타입·린트·테스트로 제약을 강제하며, Dune에서는 제품 코드의 `useEffect` 사용과 Electron 메인·렌더러 간 임포트를 제한
    - 에이전트가 앱을 직접 실행하고 영상·스크린샷·테스트 결과를 남기게 하며, TLA+·Lean 형식 검증과 UI 속성 기반 테스트를 추가 검증 계층으로 활용
    - 팀이 한 달간 PR 11,000건을 프로덕션에 반영하면서 되돌린 비율을 약 0.5%로 유지하고 성능도 개선했다고 소개하며, 저품질 개발 루프의 자동화는 코드 문제와 토큰 비용만 확대한다고 지적

* [스킬이 쏟아지는 시대, 내 하네스는 내가 만든다](https://news.hada.io/weekly/202615)
* [같은 Opus인데 왜 결과가 다를까 — 하네스 엔지니어링이라는 답](https://www.fullstackfamily.com/@urstory/posts/14381)
* [AI에게 게임을 만들게 하는 법 — 하네스 엔지니어링 실전 가이드]](https://www.fullstackfamily.com/@urstory/posts/14386)
* [하네스 엔지니어링 — 민호의 하네스로 배우는 AI 팀 설계 (WEBNORI)](https://wiki.webnori.com/pages/viewpage.action?pageId=125731373)
    - "민호의 하네스" 사례를 통해 AI 에이전트 팀 설계 패턴을 학습하는 DevBegin 커뮤니티 정리 문서
    - 하네스 구성 요소와 운영 노하우를 실무 관점에서 풀어낸 글
* ["하네스 구성해줘" 한 마디로 에이전트 팀이 만들어진다 — Harness가 보여주는 AI 에이전트 오케스트레이션의 미래](https://wikidocs.net/blog/@jaehong/10292/)
    - 자연어 한 줄로 하네스를 구성해 여러 에이전트를 자동 오케스트레이션하는 접근 소개
    - 하네스 기반 오케스트레이션이 향후 AI 개발 방식을 어떻게 바꿀지에 대한 전망
* [프롬프트에서 하네스까지 — AI 에이전틱 패턴 4년의 기록](https://bits-bytes-nn.github.io/insights/agentic-ai/2026/04/05/evolution-of-ai-agentic-patterns.html)
    - "엔지니어링의 엄밀함은 사라지지 않는다 — 이동할 뿐이다"라는 관점으로 4년간의 패턴 진화를 정리
    - 단순 프롬프트 엔지니어링에서 하네스 중심 설계로 옮겨온 변곡점과 배경을 짚음
    - 에이전틱 시스템 설계 시 어떤 레이어에 엔지니어링 역량을 투입해야 하는지 지침 제공

## Related
- [[claude-code]]
