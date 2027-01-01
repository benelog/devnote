## 사례/연구
- [소프트웨어 엔지니어링을 사랑했던 나, 이제 정말 끝난 걸까? | GeekNews](https://news.hada.io/topic?id=40106) (Matthew McDonagh)
    - 6개월 전까지 AI 버블론을 믿었던 개발자가 고객과 대화하는 10분 사이 시니어 개발자 며칠 분량의 리뷰 가능한 PR 3개를 만든 경험을 계기로 관점을 바꾼 이야기
    - 코드 생성 속도가 사람의 리뷰 속도를 앞지르면서 PR이 병목이 되고, 검토의 중심이 코드 한 줄씩 읽기에서 명세·테스트·가드레일·시뮬레이션으로 옮겨갈 것으로 전망
    - Sheets와 Notion 대신 직접 만든 단기 도구처럼 제작 비용이 낮아지면 일회용 소프트웨어가 늘고, 장기 유지보수가 필요한 소프트웨어와 개발 방식도 달라질 수 있다고 설명
    - 고객 지원 담당자가 버그를 직접 고치고 영업 담당자가 고객별 데모를 만드는 등 직무 경계가 흐려지며, 장수하는 시스템의 신뢰성·보안과 AI 결과를 판단하는 기초 역량은 여전히 중요하다고 강조
- [We are entering the software singularity](https://borischerny.com/ai/2026/12/21/software-singularity.html) (Boris Cherny, 2026.12.21)
    - 소프트웨어 역사를 기계어·어셈블리(1948–1957), 고급 언어(1957–2024), AI 프롬프팅(2024–현재)의 세 시대로 나누고, 각 전환마다 의도와 동작하는 소프트웨어 사이의 마찰(friction)이 한 자릿수 배씩 줄었다고 설명
    - Claude Code 출시(2025.2) 당시 Anthropic에 머지되는 코드 중 Claude가 쓴 비중은 한 자릿수 초반이었으나 15개월 뒤 80%를 넘었고 지금은 거의 100%에 가까우며, 제품 엔지니어 한 명의 산출이 몇 년 전 10–100명분과 맞먹는다고 주장
    - 코딩 자체보다 무엇을 만들지 명확히 말하는 일, 즉 제품 문제 정의·상위 수준 설계·가설 검증 방식 결정이 소프트웨어 작업의 중심이 되었고, 남은 병목은 비엔지니어링 조직과의 조율이나 회사 프로세스인 경우가 많다고 정리
    - 소프트웨어를 계획하는 것보다 만드는 것이 빨라지는 지점을 "소프트웨어 특이점(software singularity)"이라 부르며, 기계가 인간보다 똑똑해질 필요 없이 다음에 만들 것을 정하는 속도보다 빠르게 아이디어를 동작하는 소프트웨어로 바꾸면 된다고 정의
- [There's no such thing as Just a Tool](https://deadsimpletech.com/blog/no-such-thing-as-just-a-tool) (deadSimpleTech, 2026.8.29)
    - 기술을 "그저 도구"라고 부르면 도구가 사용자의 사고방식·행동 가능성·이데올로기를 바꾸는 효과를 논의 밖으로 밀어낸다고 비판
    - 하이데거의 ready-to-hand 개념을 빌려, 잘 작동하는 도구일수록 의식의 배경으로 사라지지만 인간-도구 gestalt를 만들어 특정 행동과 관점을 더 자연스럽게 만든다고 설명
    - React와 Vue를 비교하며 React는 JavaScript 개발자 중심의 팀 구성과 사고를, Vue는 HTML/CSS·디자인·접근성 전문가가 참여할 여지를 더 많이 만든다는 식으로 도구 선택이 협업 구조까지 바꾼다고 주장
    - LLM도 유용한 결과를 낼 수는 있지만 장기 사용이 부주의와 slop을 자연스럽게 만들 수 있으므로, 도구의 affordance를 의식하고 보호 장치를 두는 책임이 필요하다고 정리
- [Coding Is No Longer the Constraint: Scaling Developer Experience to Teams and Agents at Spotify](https://engineering.atspotify.com/2026/6/code-with-claude-coding-is-no-longer-the-constraint) (Spotify Engineering, 2026.6)
    - Spotify 엔지니어의 99% 이상이 매주 AI 코딩 도구를 쓰고, 94%가 생산성 향상을 체감하며, PR 빈도는 76% 증가했다고 소개
    - Fleet Management/Fleetshift로 250만 개 이상의 자동 유지보수 PR을 처리한 기반 위에, Claude Agent SDK 기반 백그라운드 코딩 에이전트 Honk를 Kubernetes에서 병렬 실행
    - Backstage, Soundcheck, golden state, 표준 기술 스택 등 DevEx 투자가 사람뿐 아니라 에이전트의 코드 이해·수정 품질에도 직접적인 가드레일이 된다고 설명
    - 코딩 속도가 올라가면서 PR 리뷰 대상도 76% 늘어났고, 새 병목은 구현 자체가 아니라 PR 리뷰, 자동 머지 범위, 우선순위와 의사결정으로 이동한다고 정리
- [Uber Engineering: Software Factory와 AI 코딩 비용 최적화](https://x.com/UberEng/status/2093444169037762840) (Uber Engineering, 2026.8.28)
    - Uber의 소프트웨어 개발 전 과정에 AI 도구가 내재화되어 PR의 70% 이상이 로컬/클라우드 에이전트에 귀속되고, 3,600개 이상의 agent skill과 하루 3만 회 이상의 skill 실행이 있었다고 공개
    - 2026년 2월~8월 사이 agentic offering의 주간 활성 사용자는 7배, 주간 요청은 9.4배 늘었지만, 모델 라우팅·컨텍스트 절감·캐시 전략 등으로 총 AI 지출은 4월 이후 비교적 안정화되었다고 설명
    - 비용을 adoption/engagement와 token·request·turn 단위의 최적화 항목으로 분해하고, real-work benchmark 기반 Pareto-efficient 모델 선택, subagent 기본 모델 조정, 400k 토큰 자동 compaction, reasoning effort Medium 기본값 등을 레버로 제시
    - 1,000개 이상의 MCP 서버를 직접 세션에 로드하지 않고 CLI gateway와 tool search로 노출해 스키마 토큰 부담을 줄이고, 반복 polling 같은 chatty workflow는 code-mode skill로 묶어 토큰 사용량을 50~90% 이상 절감했다고 정리
    - 2,400만 노드·8,000만 엣지 규모의 AI Context Graph, 상태줄 비용 카운터, session analysis dashboard, spend tier/nudge로 에이전트가 느리게 실패하며 낭비하는 비용을 줄이는 운영 체계를 소개
- [Writing Code vs. Shipping Code: Productivity Effects Across Generations of AI Coding Tools](https://www.nber.org/papers/w35275) (NBER Working Paper 35275, 2026.5) ([PDF](https://www.nber.org/system/files/working_papers/w35275/w35275.pdf))
    - 10만 명 이상의 GitHub 개발자와 AI 사용 텔레메트리 데이터를 결합해 자동완성, 인터랙티브 코딩 에이전트, 자율 코딩 에이전트가 생산성에 미치는 효과를 비교한 연구
    - AI 도구는 커밋 기준 누적 효과를 각각 40%, 140%, 180% 높였지만, 자율 코딩 에이전트의 180% 효과는 프로젝트 수 50%, 실제 릴리스 30%로 생산 단계가 내려갈수록 크게 약화됨
    - AI와 인간 노력 사이의 대체탄력성을 0.25로 추정해, 강한 코딩 생산성 향상이 인간 병목과 보완성 때문에 최종 산출물로는 일부만 전이된다고 해석
    - 4대 앱 마켓 분석에서도 신규 앱 수는 완만히 늘었지만 총 사용량 증가는 확인되지 않아, task-level 생산성 향상과 shipped/used software 사이의 간극을 보여줌
    - 국문 기사: [코딩 180% 증가에도 배포는 30%뿐…AI 가로막는 '인간 병목' 현상](https://www.aitimes.com/news/articleView.html?idxno=211456) (AI타임스, 2026.6.8)
    - DOI: <https://doi.org/10.3386/w35275>
- https://getdx.com/research/measuring-ai-code-assistants-and-agents/
    - 번역 : https://gemini.google.com/share/000116ad7bcd
    * **측정의 3차원:** AI 도구의 효과는 조직의 도입 주기에 맞춰 **활용도, 영향력, 비용(및 거버넌스)**의 세 가지 기준으로 평가해야 합니다.
    * **속도와 품질의 균형:** AI로 인한 단기적인 코딩 속도 향상이 장기적인 코드 유지보수성과 품질을 해치지 않도록 지속적으로 모니터링해야 합니다.
    * **팀의 확장으로서의 AI:** AI 에이전트는 독립된 작업자가 아닌, 이를 지휘하고 관리하는 **개발자와 팀의 역량을 확장하는 도구**로 간주하여 성과를 측정해야 합니다.
    * **현실적 목표와 역할 재정의:** 과장된 마케팅 수치에 휘둘리지 말고 현실적인 목표를 세우며, AI로 코드를 짜는 비기술 직군까지 포함해 '개발자'의 정의를 넓혀야 합니다.
    * **인사 평가 활용 금지:** 지표 조작(Gaming)이나 팀의 신뢰 하락을 막기 위해 AI 관련 측정 지표를 **개인 성과 평가에 절대 활용해서는 안 됩니다.**
    * **종합적인 접근:** AI 지표에만 매몰되지 말고, **전반적인 개발자 생산성 지표와 결합**하여 소통 부재 등 조직의 진짜 병목 현상을 종합적으로 파악해야 합니다.
- [AI in engineering: Q2 2026 benchmarks & research readout](https://www.youtube.com/watch?v=WILFeSGXwio) (DX, YouTube)
    - DX가 2026년 2분기 기준 AI 엔지니어링 벤치마크와 연구 결과를 공유한 영상
    - AI 코드 어시스턴트와 에이전트의 효과를 단일 생산성 수치가 아니라 활용도, 영향, 비용·거버넌스 관점에서 읽어야 한다는 위 DX 연구 메모와 함께 참고할 만함
    - 영상 메타데이터만 확인되어 세부 수치와 주장은 별도 시청 후 보강 필요
- [This CTO Says 93% of Developers Use AI, but Productivity Is Still 10%](https://shiftmag.dev/this-cto-says-93-of-developers-use-ai-but-productivity-is-still-10-8013/)
    - Looking at about 4.2 million developers between November 2025 and February 2026, AI-authored code now makes up 26.9% of all production code – up from 22% last quarter.
- [Over Half of Google's Production Code Is Now AI-Generated 2026-01-12](https://roocode.com/blog/over-half-of-googles-production-code-is-now-aigenerated)
- (2026년 2월) Atlassian의 생산성 개선 수치 ( [Building world-class engineering teams in the age of AI - The Pragmatic Summit](https://www.youtube.com/watch?v=fYh1CWadxDM))
    - 엔지니어당 PR 수 89% 증가
    - 이슈 사이클 타임 42% 감소
    - 보안 취약점의 51%를 에이전트가 수정
    - DORA 메트릭 전반의 개선
- [Anthropic 2026 Agentic Coding Trends Report](https://claude.com/blog/eight-trends-defining-how-software-gets-built-in-2026) : 개발자가 AI에 "완전히 위임" 가능하다고 느끼는 작업은 전체의 0~20%에 불과하며, 감독 없는 완전 자동화는 아직 현실적이지 않다.
- [Google DORA 2025 Report](https://dora.dev/research/2025/dora-report/) : 1년 만에 배포 처리량·제품 성과가 반전되어 긍정적으로 바뀌었지만, 배포 불안정성·번아웃·업무 마찰은 여전히 해소되지 않은 채로 남아 있다.
  - <https://cloud.google.com/blog/products/ai-machine-learning/announcing-the-2025-dora-report?hl=en>
- [METR 2025 RCT 연구](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) : AI 도구를 사용한 숙련 개발자가 실험 결과로는 19% 느려졌음에도 본인들은 20% 빨라졌다고 느껴, 체감 생산성과 실제 생산성 사이에 큰 괴리가 존재함을 보여준다.
  - <https://www.actuia.com/en/news/a-metr-study-reveals-that-ai-slows-down-experienced-developers/>
- [Stack Overflow 2025 Developer Survey (AI 편)](https://survey.stackoverflow.co/2025/ai) : AI 도구가 생산성에 긍정적 영향을 줬다고 답한 개발자는 52%에 불과하고, AI 도구에 대한 호감도도 전년 대비 70%대에서 60%로 하락했다.
- [Daniotti et al., Science (16만 명, 3,000만 커밋 분석)](https://www.science.org/doi/10.1126/science.adz9311) : 미국 내 AI 생성 Python 코드 비율이 2022년 5%에서 2024년 29%로 급증했지만 실제 생산성 향상은 평균 3.6%에 그쳤고, 효과는 숙련 개발자에게만 집중되었다.
- (2025년 7월)) [The AI Productivity Paradox Report 2025](https://www.faros.ai/blog/ai-software-engineering) (10,000명 이상 개발자, 1,255개 팀 대상)
    - 완료 태스크 수 21% 증가
    - 머지되는 PR 수 98% 증가
    - PR 리뷰 소요 시간 91% 증가
    - 개인 산출량 증가가 조직 차원의 검증 부담 증가로 이어졌다.
- <https://www.coderabbit.ai/blog/state-of-ai-vs-human-code-generation-report>
  - [요약 영상](https://www.youtube.com/watch?v=3xo8HslAQRY)
  - AI가 만든 코드는 1.7배 더 많은 문제를 발생시킴
  - 가드레일 없는 가속은 위험하다
  - 안전하게 사용하기 위해서는 프로젝트의 문맥(Context)을 이해하는 프롬프트 활용, 엄격한 코드 리뷰 프로세스, 보안 스캐닝 강화가 필수적
- <https://www.gitclear.com/research/ai_tool_impact_on_developer_productive_output_from_2022_to_2025>
  - In 2025, the average developer checked in 75% more code than they did in 2022
- (2025년 7월) [AI가 개발자 생산성에 미치는 영향 - 스탠포드 연구](https://news.hada.io/topic?id=22248)
  - [같은 자료에 대한 요약](https://www.linkedin.com/posts/kurt-lee-70010391_does-ai-actually-boost-developer-productivity-activity-7354024167538659329-Ndov/)
  - 3년간, 600여 개 회사, 10만 명 이상의 소프트웨어 엔지니어, 십억 줄 이상의 코드, 수천만 건의 커밋 대상으로 측정.
  - 단순 커밋/PR 개수, 평균 작업 시간 변화 등은 실제 생산성을 왜곡할 수 있음.
     - 예: AI 사용 직후엔 버그나 재작업(rework)성 커밋이 함께 증가하여 피상적으로만 생산성이 높아진 것처럼 보임.
  - AI를 쓰면 전체 코드 생산성은 30%-40% 늘어남. 하지만 "Rework" 가 15%-25% 증가, 결과적으로 실제 생산성 증가는 15~20% 수준.
- [AI가 오픈소스 개발자를 느리게 만든다. Peter Naur가 그 이유를 알려줄 수 있다](https://news.hada.io/topic?id=21996)
  - [AI착시와 평균의 함정을 피한 슈퍼 개인의 통찰: AI 도구로 생산성 38% 향상시킨 개발자의 비밀](https://www.facebook.com/seunghwan.lee.9003888/posts/pfbid06AdDqN1kbTSCUbwvBfSzyfs1Hy54msEWzeKBj7LmygKY4zQxASuMLHLdNGjXZRegl)
- [Measuring AI Ability to Complete Long Tasks](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/)
  - AI의 시간 지평(Time Horizon)이 7개월마다 두 배로 증가한다.
  - 비판 의견 : <https://medium.com/@AIchats/are-ai-time-horizon-doubling-every-seven-months-e337162eec83>
- <https://www.darkreading.com/application-security/ai-generated-code-leading-expanded-technical-security-debt>
- <https://jellyfish.co/blog/with-copilot-engineers-get-15-more-capacity-without-additional-headcount/>
  - Ticket 해결 속도가 15% 향상
- [Google DORA 2024 Report](https://dora.dev/dora-report-2024) : AI 도입 초기(2024년)에는 배포 처리량이 오히려 악화되었고, AI 활용 증가가 배포 불안정성을 높이는 부작용이 나타났다.
- [AI 생성 코드의 이해와 Human Accountability](https://www.linkedin.com/feed/update/urn:li:activity:7509904483317899264/) (Sangwoo Ko, LinkedIn)
    - AI가 생성한 코드를 이해하지 않고 제출해도 되는지에 대한 교육생들의 논쟁에서 출발해, Human in the loop가 필요한 이유를 소명 책임(Accountability)으로 설명
    - 글에서는 작업 수행 책임(Responsibility)은 AI와 나눌 수 있지만, 결과를 설명·입증해야 하는 최종 책임은 사람에게 남는다고 구분
    - Chromium 기여 가이드라인을 사례로 들어 제출자의 코드 이해, AI 작성 부분의 불확실성 표시, 사람의 피드백에 대한 사람의 응답을 강조
    - 문제 해결 자체보다 개념적 이해와 통찰이 중요하다는 수학자들의 논의를 인용하며, 이해를 생략하면 AI가 해결하지 못하는 문제에 대응할 역량도 잃을 수 있다고 지적
- [AI 코딩 시대, 성장이 멈추는 개발자의 뇌에서 일어나는 일 | GeekNews](https://news.hada.io/topic?id=28653)
    - AI를 잘 쓰는 핵심 역량은 출력물의 품질을 판단·교정하는 능력이며, AI에 의존할수록 오히려 이 능력이 약화되는 역설을 지적
    - Bjork의 "바람직한 어려움" 이론에 따르면 쉽게 처리한 정보는 장기 기억에 남지 않음
    - Roediger & Karpicke(2006) 연구에서 인출 연습 그룹의 일주일 후 기억 보존율이 반복 읽기 그룹보다 약 50% 높았음
- [조직에 Claude Code를 설치한다고 AX가 되지 않는다](https://flowkater.io/posts/2026-03-15-ax-organization-transformation/)
    - 코딩은 전체 개발 사이클의 약 43%에 불과해, 도구 설치만으로 전사 AI 전환(AX)이 일어나지 않음
    - AX를 달성하려면 프로세스·협업 구조·의사결정 방식을 함께 재설계해야 한다는 주장
    - 단순한 Claude Code 보급 캠페인이 아니라 생산성 병목을 식별하고 문화적 변화를 동반해야 함
- [Scaling Code Reviews: Adapting to a Surge in AI-Generated Code](https://engineering.salesforce.com/scaling-code-reviews-adapting-to-a-surge-in-ai-generated-code/) (Salesforce Engineering, 2026.1)
    - AI 코딩 도구 도입 후 코드량 약 30% 증가, PR이 일상적으로 20개 파일·1,000줄 변경을 초과하면서 'human-in-the-loop' 코드 리뷰 모델이 붕괴(fracture)
    - 리뷰 용량이 제출 물량을 따라가지 못하면 리뷰 품질이 저하 → 핵심 과제가 '생산'에서 '검증'으로 이동
    - 대응으로 코드 리뷰를 IDE·PR 앞단으로 당기는(left-shift) 내부 도구 Prizm 구축. 그룹화·권고·보안 점검을 포함한 전체 분석을 최대 5분 내 수행
- [Cursor acquires code review startup Graphite](https://fortune.com/2025/12/19/cursor-ai-coding-startup-graphite-competition-heats-up/) (Fortune, 2025.12)
    - AI 코딩 도구 선두주자 Cursor가 코드 리뷰 스타트업 Graphite를 2.9억 달러 이상에 인수
    - '코드를 쓰는 회사가 코드를 검토하는 회사를 인수' → 시장의 초점이 생산에서 검증·리뷰로 이동하는 신호
- [AI Copilot Code Quality: 2025 Data Suggests 4x Growth in Code Clones](https://www.gitclear.com/ai_assistant_code_quality_2025_research) (GitClear, 2025) ([원문 PDF](https://gitclear-public.s3.us-west-2.amazonaws.com/GitClear-AI-Copilot-Code-Quality-2025.pdf))
    - 2억 1,100만 줄 분석. 2024년은 측정 이래 처음으로 '복사/붙여넣기' 코드(12.3%)가 '이동(리팩터링·재사용)' 코드(9.5%)를 추월한 해
    - 리팩터링 신호인 '이동' 코드 비중이 2021년 25% → 2024년 10% 미만으로 붕괴, 5줄 이상 중복 블록은 한 해 만에 약 8배 증가
    - (유의) 벤더 자체 발간이며 AI 도입 시기와 겹친 시계열 '상관'일 뿐 인과를 입증한 통제 실험은 아님
- [2025 GenAI Code Security Report](https://www.veracode.com/blog/genai-code-security-report/) (Veracode, 2025)
    - LLM 100여 종을 80여 개 과제로 테스트 → AI 생성 코드의 45%가 보안 테스트에 실패하고 OWASP Top 10 취약점을 도입
    - 모델이 더 크거나 최신이어도 보안은 개선되지 않음(기능 정확도는 향상되나 보안 성능은 정체). Java가 72% 실패로 최악
- [Asleep at the Keyboard? Assessing the Security of GitHub Copilot's Code Contributions](https://cacm.acm.org/research-highlights/asleep-at-the-keyboard-assessing-the-security-of-github-copilots-code-contributions/) (NYU, IEEE S&P 2022 / CACM)
    - MITRE Top-25 CWE 기반 89개 시나리오에서 Copilot이 생성한 1,689개 프로그램 중 약 40%가 취약
    - 버그·취약 예제를 포함한 오픈소스로 학습된 이상, 안전하지 않은 제안은 이상 현상이 아니라 예견된 결과라고 결론
- [Security Weaknesses of Copilot-Generated Code in GitHub Projects](https://arxiv.org/abs/2310.02059) (ACM TOSEM, 2025)
    - 실제 GitHub 프로젝트의 AI 생성 스니펫 분석 → Python 스니펫의 29.5%, JavaScript의 24.2%가 보안 약점(43개 CWE)의 영향을 받음
- [Do Users Write More Insecure Code with AI Assistants?](https://arxiv.org/abs/2211.03622) (Stanford, ACM CCS 2023)
    - AI 어시스턴트를 사용한 참가자가 사용하지 않은 참가자보다 통계적으로 유의하게 덜 안전한 코드를 작성(5개 과제 중 4개에서 유의)
    - 그러면서도 자신이 더 안전하게 짰다고 믿는 '잘못된 안도감(false sense of security)' 효과 → 사람의 자기검증만으로는 신뢰하기 어렵다는 시사점
- [The AI Verification Bottleneck](https://srlabs.de/blog/ai-verification-bottleneck) (SRLabs, 2026.3)
    - "보안은 텍스트 변환의 파이프라인이 아니라 검증의 파이프라인이며, 그 파이프라인은 인간 능력에 제약된다(human-limited)" → 병목이 발견·생산에서 검증으로 이동
    - Sonar 개발자 설문(1,100여 명) 인용: AI 출력을 완전히 신뢰하지 않는 비율은 96%인데도 커밋 전 '항상' 검증하는 비율은 48%에 그침. 생성이 검증보다 빨리 확장되면 팀은 '위험 감소'가 아니라 '항목 마감'을 최적화하게 됨
### 대규모 코드 마이그레이션 작업

- (Uber) [This Year in Uber’s AI-Driven Developer Productivity Revolution](https://dpe.org/sessions/ty-smith-adam-huda/this-year-in-ubers-ai-driven-developer-productivity-revolution/)
  - AI 도구 활용하여 Kotlin으로 적극 전환
- (Airbnb) [Accelerating Large-Scale Test Migration with LLMs](https://medium.com/airbnb-engineering/accelerating-large-scale-test-migration-with-llms-9565c208023b)
  - FE 테스팅 라이브리(Enzyme to RTL(React Testing Library)) 전환 작업을 수동으로는 1.5년 예상, AI 도구 도움으로 6주만에 완료
  - 75% of Target Files Migrated in just 4 Hrs
  - Retry Loops & Dynamic Prompting이 효과적
- (Google) [Accelerating code migrations with AI](https://research.google/blog/accelerating-code-migrations-with-ai/)(
  - 파일 그룹별로 코드 수정, 빌드, 테스트 싸이클을 거친 후 선별, 취합하여 코드 Changeset을 생성
  - 구글의 [DIDACT 방법론](https://research.google/blog/large-sequence-models-for-software-development-activities/)에 의해 트레이닝
  - Google 광고 시스템에서 32bit의 ID를 64bit로 변경하는 작업에서 50% 속도 개선 효과
- (Amazon) [Evaluating Human-AI Partnership for LLM-based Code Migration](https://assets.amazon.science/bc/ec/8213526e4857b6fa09af53b10c66/evaluating-human-ai-partnership-for-llm-based-code-migration.pdf)
  - Amazon의 코드 마이그리에션 도구인 Amazon Q Code Transformation 사용 경험 인터뷰
  - 개발자는 본인의 전문성을 바탕으로 AI가 하는 일을 제어,안내,꼼꼼한 검증을 하는 역할을 하기를 바람
  - AI-인간 파트로십의 불완전성을 감추기보다는 한계를 드러내야함
- <https://analyticsindiamag.com/global-tech/airbnb-uses-llms-to-pull-off-an-18-month-enzyme-to-rtl-migration-in-just-6-weeks/>
  - 위의 3개 사례를 개한 종합 내용
  - AI도구를 써도 인간의 통찰, 리뷰, 검증이 필요하다는 문장으로 마무리

## 코드 생산 비용과 소프트웨어의 가치

[Gemini 공유 대화: 소프트웨어 가치 0 수렴 공식 출처](https://share.gemini.google/IqCJoZlrZKHY) ([정규 공유 주소](https://gemini.google.com/share/77c5ce67bc7fa04577432c1a77a30999))의 내용을 출처 확인 수준에 따라 재정리. 공유 답변에 포함된 인용 링크는 모두 보존했다.

### 구분할 개념

- **코드 생산 비용(Cost of code)**: 코드를 구현하는 데 드는 비용. AI로 이 비용이 크게 낮아진다는 주장과 소프트웨어 전체의 가치가 없어진다는 주장은 다르다.
- **코딩 행위의 가치(Value of coding)**: 구현 작업 자체의 경제적 가치. 작동하는 소프트웨어 결과물의 효용(Value of code)과 구분해야 한다.
- **제품의 경쟁 우위(Moat)**: 구현 비용이 낮아지면 기능 복제가 쉬워지지만, 도메인 지식·데이터·업무 흐름·신뢰성까지 자동으로 복제되는 것은 아니다.
- 아래 자료는 경영진의 전망과 기술·투자 분석이다. 비용이 문자 그대로 0이 되었다는 실증 결과나 업계 전체의 합의로 해석하지 않는다. 아키텍처, 테스트, 거버넌스, 유지보수 비용도 별도로 남는다.

### 본문에서 확인한 직접 출처

- [Beyond AI Models: Databricks and Optiver on the Future of Enterprise AI](https://www.optiver.com/insights/technology-blog/beyond-ai-models-databricks-and-optiver-on-the-future-of-enterprise-ai/) (Optiver, 2026.7.7)
    - Databricks 제품 총괄 SVP David Meyer의 발언: “The cost of code is going to zero.”
    - 수개월의 계획과 개발이 필요하던 커넥터를 AI로 일주일 만에 구현할 수 있게 되었다는 사례를 소개한다.
    - 핵심은 코딩 속도뿐 아니라 프로세스 재설계다. 구현이 빨라져도 요구사항 문서 작성에 90일을 쓰는 방식은 비효율적이라고 지적한다.
    - 팀들이 빠르게 만드는 과정에서 중복·상충하는 기능이 생길 수 있어, 공통 플랫폼·표준·인터페이스와 조직 차원의 조율이 더 중요해진다.
    - 원문은 아키텍처·테스트·거버넌스·유지보수가 여전히 필요하다고 명시한다. 모델에 업무·기술·도메인 맥락을 전달하는 일도 주요 과제다.
- [Zero or hero: A technical framework for valuing AI companies (Part II: AI applications)](https://www.leoniscap.com/research/zero-or-hero-a-technical-framework-for-valuing-ai-companies-(part-ii-ai-applications)) (Leonis Capital, 2025.4.22)
    - “As the cost of code goes to zero, it is much easier for companies to reach feature parity and much harder to build a moat around single features.”
    - 코드 비용 하락으로 경쟁사의 기능을 따라잡기는 쉬워지고, 단일 기능으로 경쟁 우위를 지키기는 어려워진다는 분석이다.
    - AI 애플리케이션은 기반 모델의 기능 확장과 다른 애플리케이션의 시장 진입이라는 양방향 경쟁에 노출된다.
    - 방어력은 독점 데이터, 깊은 업무 통합, 규제·컴플라이언스, 도메인 전문성, 예외 상황을 처리하는 역량에서 찾는다.

### 경제 분석: 2차 글과 원문 구분

- [The Cost of Code Is Going to Zero](https://keon.kim/writing/cost-of-code-is-going-to-zero/) (Keon Kim, 2026.2.13)
    - 인터넷이 신문의 배포 비용을 낮춘 것처럼, AI가 소프트웨어 제작 비용을 낮추면서 기존 SaaS의 경쟁 구조를 흔든다는 분석이다.
    - 개별 기업은 저렴한 코드의 혜택을 받지만 경쟁사도 같은 혜택을 받아 제품이 빠르게 범용화될 수 있다고 본다.
    - 업무를 기록하는 시스템(system of record)에서 업무를 수행하는 시스템으로 가치가 이동하고, 좌석 기반 과금도 압박받는다는 주장이다.
    - Gemini 답변은 이 링크를 Ben Thompson의 Stratechery 글처럼 소개했지만, 실제로는 해당 글을 참고문헌에 인용한 **별도의 2차 글**이다.
    - 이 글에 제시된 원문: [Microsoft and Software Survival](https://stratechery.com/2026/microsoft-and-software-survival/) (Ben Thompson, Stratechery, 2026.2.3). 원문 전문은 이 정리에서 별도로 확인하지 않았다.

### 공유 답변의 인터뷰·발언: 직접 확인이 더 필요한 항목

다음은 공유 답변의 내용을 옮긴 것이다. 연결된 영상의 전체 발언이나 정확한 문맥을 별도로 확인하지 않았으므로, 직접 인용에는 원문 확인이 필요하다.

- **Satya Nadella — BG2 Pod** (공유 답변 표기: 2024.12)
    - [BG2 Pod 인터뷰 — Bill Gurley & Brad Gerstner 진행](https://www.youtube.com/watch?v=b4PhtbjZL30)
    - 공유 답변은 비즈니스 애플리케이션을 비즈니스 로직이 얹힌 CRUD 데이터베이스로 설명하고, 로직 계층이 AI 에이전트 계층으로 이동한다는 발언을 소개한다.
    - 이는 애플리케이션 구조와 SaaS의 변화에 관한 논의다. “소프트웨어의 가치가 0”이라는 직접 발언과 동일시하지 않는다.
- **Francisco D'Souza — CNBC 인터뷰** (공유 답변 표기: 2026.4, 전 Cognizant CEO / Recognize 파트너)
    - [Recognize's Francisco D'Souza on Value of Code vs. Coding](https://www.youtube.com/watch?v=kv9bXtroCgE)
    - 공유 답변이 인용한 표현: “The value of code is infinite, but the value of coding is zero.”
    - 결과물의 가치와 구현 행위의 가치를 대비하는 표현이다. 정확한 발언·게시일은 영상 확인이 필요하다.
- **Dylan Field — Figma CEO**
    - 공유 답변이 인용한 표현: “The marginal cost of software production is trending toward zero.”
    - 구현이 쉬워질수록 무엇을 만들지 결정하는 안목(Taste)과 맥락(Context)이 중요해진다는 설명이다.
    - 공유 답변은 2025년 말~2026년 초 인용 확산으로 소개하지만 **직접 출처 링크가 없다**. 인물 귀속·문구·시점을 검증된 직접 인용으로 사용하지 않는다.

### 기술 패러다임 변화: 비용 0 주장의 배경 자료

- **Andrej Karpathy**
    - [Software 2.0](https://karpathy.medium.com/software-2-0-a64152b37c35) (공유 답변 표기: 2017.11, Medium)
    - 공유 답변은 사람이 명시적으로 작성하는 논리를 학습된 신경망 가중치로 대체하는 Software 2.0을 배경으로 소개한다. 이 글 자체를 코드의 경제적 가치가 0이라는 직접 근거로 간주하지 않는다.
    - “The hottest new programming language is English”라는 표현과 2025년 Software 3.0 강연도 언급한다. 해당 게시물·강연 링크는 공유 답변에 없으며, 게시 시점과 문맥은 별도 확인이 필요하다.
- **Jensen Huang — World Governments Summit 대담** (공유 답변 표기: 2024.2)
    - 공유 답변은 자연어로 프로그래밍할 수 있게 되어 누구나 프로그래머가 될 수 있다는 취지의 발언을 소개한다.
    - 직접 출처 링크가 없고 발언 전문도 확인하지 않았다. “아무도 프로그래밍을 배울 필요가 없다” 또는 “코딩 기술의 시장 가치가 0이다”라는 단정적 인용은 피한다.

### 인용할 때의 결론

- 직접 확인한 표현은 “코드의 **생산 비용**이 0으로 향한다”와 “단일 기능의 **경쟁 우위**를 유지하기 어려워진다”이다.
- 이를 “소프트웨어 결과물의 효용이 사라졌다”거나 “모든 개발·운영 비용이 이미 0이다”로 확대 해석하지 않는다.
- 코드 작성 이후의 검증·통합·운영, 무엇을 만들지 결정하는 판단, 조직의 지식과 업무 맥락을 연결하는 일은 별도 가치와 비용을 갖는다.

## Related
- [[code-review]]
- [[ai-agent-role]]
- [[devx]]
