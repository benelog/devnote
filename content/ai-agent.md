## 적용 사례

- [Beyond Vibe Coding to Agentic Coding: 카카오의 AI 협업 개발  실험](https://tech.kakao.com/posts/711)
- <https://toss.tech/article/toss-frontend-ai-docs>
- <https://vercel.com/blog/becoming-an-ai-engineering-company>
- <https://v0.dev/>
- [자율 에이전트를 활용한 AI 네이티브 자바 개발 (SpringCamp 2026, 최용호)](https://github.com/springcamp/presentations/blob/main/SpringCamp-2026-Presentations/%5B%EC%B5%9C%EC%9A%A9%ED%98%B8%EB%8B%98%5D%20%EC%9E%90%EC%9C%A8%20%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8%EB%A5%BC%20%ED%99%9C%EC%9A%A9%ED%95%9C%20AI%20%EB%84%A4%EC%9D%B4%ED%8B%B0%EB%B8%8C%20%EC%9E%90%EB%B0%94%20%EA%B0%9C%EB%B0%9C.pdf)
- [AI 데이터 분석가 ‘물어보새’ 등장 – 1부. RAG와 Text-To-SQL  활용](https://techblog.woowahan.com/18144/)

## 도구

* [Mixdog](https://mixdog.ai/)
    - 자체 Rust 하네스 기반의 무료 오픈소스 데스크톱 앱으로, 여러 모델의 코딩 에이전트를 한곳에서 병렬 실행·관리
    - 역할마다 모델·추론 수준·규칙을 지정하고 자동 폴백을 지원하며, 분할 화면에서 독립 세션과 토큰 사용량·예상 비용·캐시 적중률을 확인
    - Claude·ChatGPT·Grok 계정 또는 API 키로 연결하고, 편집기·터미널·Git을 통합해 변경 검토·테스트·커밋까지 처리
    - 원격 SSH·모바일 세션 접근과 상주 봇·예약 실행·웹훅을 제공하며, Windows·macOS·Linux에서 사용 가능하다고 안내
* [Paseo](https://paseo.sh/)
    - 여러 코딩 에이전트를 실행하고 진행 상황 확인·변경 리뷰·병합까지 한곳에서 처리하는 오픈소스 개발 환경
    - Claude Code·Codex·OpenCode·Pi 등 기존 에이전트를 설치된 그대로 실행하며, 사용자의 구독·스킬·설정을 활용
    - iOS·Android 네이티브 앱에서 에이전트 실행·변경 검토·병합을 지원하고, 홈 서버나 클라우드의 실행 환경에 SSH·Tailscale·릴레이로 연결
    - MCP 도구·CLI·TypeScript 클라이언트로 에이전트를 생성·관리하며, 플러그인으로 제공자·패널·테마·명령을 확장
    - Paseo Hub에서 GitHub·Linear·Slack 등의 이벤트와 예약 실행·웹훅을 연결해 사용자 소유 머신에서 작업을 시작하도록 구성
* [Tern](https://tern.build/)
    - 여러 코딩 에이전트를 병렬 운영하는 네이티브 앱·터미널 도구로, 작업마다 별도 Git worktree와 브랜치를 만들어 변경을 격리
    - 통합 리뷰 큐에서 diff에 남긴 의견을 에이전트에 전달하고, 작업 간 동일 파일 수정 경고와 병합·푸시·PR 생성 흐름을 제공
    - Claude Code·Codex·Gemini CLI 등 기존 CLI 에이전트와 사용자 계정을 활용하며, 창을 닫아도 데몬이 실행을 유지하고 터미널 재접속·휴대폰 승인을 지원
    - 별도 Tern 서버 없이 로컬에서 동작하되 에이전트는 각 모델 제공자와 통신하며, 원격 접근에는 Tailscale·LAN·자체 릴레이를 활용
    - 무료이지만 비공개 소스이며, 데스크톱 앱은 macOS용, CLI·터미널 UI는 Linux·FreeBSD도 지원한다고 안내

- [OpenClaw — Personal AI Assistant](https://openclaw.ai/)
* [Stagehand](https://github.com/browserbase/stagehand)
    - Browserbase가 만든 브라우저 에이전트용 SDK로, TypeScript·Python·Go에서 Playwright 기반 브라우저 자동화에 LLM의 `observe`, `act`, `extract` 추상화를 얹어 사용
    - `observe()`는 실제 셀렉터를 찾아 자격 증명을 모델에 넘기지 않고 입력할 수 있게 하고, `act()`는 UI 변경에 어느 정도 self-healing되는 자연어 액션을 제공
    - `extract()`는 Zod/Pydantic 스키마에 맞춰 구조화 데이터를 뽑아내며, 로그인 세션 유지와 구조화 추출을 결합한 웹 업무 자동화에 적합하다고 소개
    - GitHub 설명 기준 Claude Code, Codex, Eve, Mastra 등 에이전트 환경에서 웹 상호작용과 데이터 추출을 돕는 SDK로 포지셔닝
* [Jev Ultrafast](https://github.com/browser-use/jev-ultrafast)
    - 동적으로 인덱싱한 브라우저 요소 테이블에서 작업(`CLICK`, `TYPE_TEXT`, `SELECT`, `WAIT` 등)과 대상 요소를 고르는 브라우저 에이전트
    - 작업과 대상 선택을 한 TypeSafe 요청으로 묶고, `TYPE_TEXT`일 때만 작은 LLM이 텍스트를 생성해 기본 루프에서 스크린샷 없이 구조화된 상태로 빠르게 동작하도록 설계
    - Google Flights에서 Zürich→London 검색을 7.1초에 완료한 데모와, 최적화 전 대비 median task time 25.0% 감소·TypeSafe 요청 22→17회 감소라는 제한적 비교 결과를 제시
    - `uv sync` 후 `TYPESAFE_API_KEY`, `TEXT_MODEL_API_KEY`를 설정해 로컬 inspector나 Python 라이브러리로 실행하며, Chrome 연결은 Browser Harness를 사용
* [ARTEMIS](https://github.com/google/artemis)
    - 자연어 지시로 실제 Android 기기나 에뮬레이터를 조작해 테스트 워크플로와 일상 작업을 수행하는 모바일 자동화 에이전트
    - UI element index를 우선 사용하고 좌표·시각 기반 탐색으로 보완해 커스텀 UI에서도 동작하도록 설계
    - MCP 서버를 제공해 Antigravity, Claude Code, Codex, Windsurf 같은 AI IDE가 기기를 제어하고 Logcat·스크린샷을 수집할 수 있게 함
    - AndroidWorld 벤치마크에서 100개 이상 멀티스텝 작업 기준 99%+ 완료율을 제시하며, Flash/Pro 실행 프로필과 히스토리 압축 구조를 제공
* [Hermes Agent — The Agent That Grows With You](https://hermes-agent.nousresearch.com/) 
* [TencentDB Agent Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory)
    - AI 에이전트가 대화·문서·코드에서 Chat Memory, Skill, LLM-Wiki, Code-Graph 같은 재사용 가능한 팀 메모리 자산을 만들고 공유하도록 돕는 메모리 허브
    - 단기 컨텍스트는 원본 로그 → 단계 요약 → Mermaid 캔버스로 계층화하고, 장기 개인화는 Conversation → Atom → Scenario → Persona 피라미드로 구성한다고 설명
    - flat vector store나 단순 요약 대신 하위 계층의 근거를 보존하고 상위 계층의 구조화된 Markdown을 제공해 추적성과 디버깅 가능성을 강조
    - OpenClaw 연동 기준 토큰 사용량을 최대 61.38% 줄이고 WideSearch 성공률을 33%에서 50%로 높였다고 제시하며, Hermes·Claude Code·Codex 등 여러 에이전트와의 연동을 제공
* [Graft](https://github.com/trailhq/Graft)
    - Claude Code, Cursor, Codex, Gemini 같은 코딩 에이전트가 코드베이스별 맥락을 더 빨리 이해하도록 돕는 오픈소스 context layer
    - Tree-sitter 기반 구조 그래프와 LLM 요약으로 `graft/` 폴더에 시스템·API·개념 단위 Markdown 노드를 만들고, 에이전트가 일반 파일처럼 열고 따라갈 수 있게 함
    - `graft init`으로 에이전트 연동과 로컬 그래프 생성을 설정하며, 생성된 그래프는 커밋하지 않는 재생성 가능한 캐시로 두는 방식을 제안
    - 벤치마크에서 Claude Code 기준 토큰·도구 호출·시간을 줄이고, SWE-bench Verified에서는 정답률 향상도 있었다고 주장
* [Prime Agent](https://github.com/PrimeIntellect-ai/prime-agent)
    - 코딩 워크플로와 장기 자율 작업을 위한 오픈소스 코딩·리서치 에이전트로, Recursive Language Model(RLM)과 Continual Harness를 핵심 추상화로 제시
    - persistent IPython을 기본 도구로 삼아 파일·셸·도구 호출·서브에이전트·컨텍스트 관리를 모두 코드로 다루는 programmatic agent 구조를 강조
    - `rlm(...)`으로 실제 child agent를 병렬·백그라운드 실행하고, `/refine`으로 현재 작업 궤적을 검토해 보조 프롬프트·메모리·스킬 같은 harness state를 근거 기반으로 개선
    - daemon 기반 세션 재접속, 자동 compaction, persistent goals, heartbeat, schedules, autonomous mode로 긴 작업이 터미널 세션을 넘어 계속 진행되도록 설계
* [Semantica](https://github.com/semantica-agi/semantica)
    - LLM·벡터스토어·에이전트 프레임워크 아래에서 동작하는 graph-native context/decision infrastructure로, 임베딩만 남기는 방식 대신 의미·결정·근거를 감사 가능하게 보존하는 것을 목표로 함
    - 기업 데이터에서 Context Graph와 Knowledge Graph를 만들고 graph analytics, causal reasoning, ontology management, provenance tracking을 제공한다고 설명
    - 그래프 구성·추론·provenance에 LLM이 필수는 아니며, RDF와 labeled property graph를 모두 지원하는 self-hostable·auditable 인프라를 지향
    - 규제 산업처럼 “왜 그런 결정을 했는가”를 나중에 설명해야 하는 agentic system에서 decision intelligence와 end-to-end traceability를 제공하는 용도로 소개
* [MiMo Code](https://mimo.xiaomi.com/mimocode/start)
    - Xiaomi의 개발자용 AI 코딩 에이전트 문서로, 코드베이스 이해·변경 계획·안전한 코드 편집·검토·디버깅을 지원한다고 소개
    - 터미널, 데스크톱 앱, IDE 확장에서 같은 경험을 제공하며 Install & Launch, 모델 연결, 세션/컨텍스트, 작업 모드, 도구 사용을 문서화
    - rules, skills, custom commands, MCP, custom tools, specialized agents, formatter, LSP 등 팀 워크플로에 맞춘 커스터마이징 항목을 제공
* [Pi Coding Agent](https://pi.dev/)
    - 워크플로를 제품에 맞추기보다 하네스를 워크플로에 맞게 바꾸는 것을 지향하는 미니멀 에이전트 하네스
    - extensions, skills, prompt templates, themes를 Pi packages로 묶어 npm이나 git으로 공유·설치할 수 있음
    - interactive, print/JSON, RPC, SDK 네 가지 모드를 제공해 TUI 사용부터 스크립트·외부 앱 임베딩까지 지원
    - AGENTS.md/SYSTEM.md, 커스텀 compaction, on-demand skills, dynamic context 등 컨텍스트 엔지니어링을 직접 제어할 수 있는 구조를 강조
* [oh-my-pi](https://github.com/can1357/oh-my-pi)
    - Pi에서 fork한 터미널용 AI 코딩 에이전트로, 해시 기반 편집과 모델별 튜닝된 하네스를 강조
    - LSP/DAP, Python·Bun 코드 실행, 브라우저, 서브에이전트, GitHub 파일시스템, ACP 등을 기본 도구로 묶어 제공
    - 40개 이상 프로바이더와 수백 개 모델 라우팅을 지원하고 `omp` CLI, SDK, RPC, ACP 진입점을 제공
* https://github.com/lsdefine/GenericAgent
* [OpenCrabs — Open-Source Terminal AI Agent](https://opencrabs.com/) 
- <https://github.com/block/goose>
- [25년 현재 어떤 CLI툴을 써야하는지 말씀드리겠습니다](https://youtube.com/watch?si=fp9Uqlc_n8bCv1Nq&v=K2rVBIb-KWE) (박진형 님)
- <https://opencode.ai/>
- [Vibe Kanban: OpenCode + Claude Code 동시에? AI 코딩 에이전트 오케스트레이션](https://fornewchallenge.tistory.com/entry/%F0%9F%9A%80-Vibe-Kanban-OpenCode-Claude-Code-%EB%8F%99%EC%8B%9C%EC%97%90-AI-%EC%BD%94%EB%94%A9-%EC%97%90%EC%9D%B4%EC%A0%84%ED%8A%B8-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98)

### GitHub Copilot

- [코파일럿 ‘열일’하게 만들기](https://techblog.woowahan.com/21240/)

### Cursor

- [Cursor Max mode로 대형 코드 베이스 다루기](https://devway.tistory.com/70)

### 모델 라우팅

- [서비스 개발에 집중할 수 있는 AI 플랫폼 만들기](https://toss.tech/article/ai-platform-foundation) (토스, 2026.10.13)
    - GenAI Portal에서 프로젝트별 모델 권한·예산·데이터 등급과 승인 절차를 관리하고, GenAI Gateway가 실제 호출에 인증·사용량 제한·가드레일과 공급자별 연동을 적용
    - 모델 호출은 GenAI Gateway, 사내 도구 실행은 MCP Gateway로 분리하며, 도구 실행 권한과 연결 서비스의 데이터 접근 권한도 별도로 검증
    - 입력의 개인정보·프롬프트 공격 검사와 운영 로그의 개인정보 마스킹을 분리하고, 공통 추적 식별자로 Langfuse 서비스 트레이스와 Gateway 호출 기록을 연결
    - 월 예산과 TPM 처리량을 별도로 관리하고, 진행 중인 요청의 토큰을 먼저 예약한 뒤 실제 사용량으로 보정해 스트리밍·재시도에서도 한도 초과를 방지
    - 확보한 PTU 용량을 우선 사용하고 부족하면 같은 모델의 PAYG 경로로 전환하며, 오류 유형별 재시도와 복구 확인으로 약정 용량을 다시 활용
- [사내 LLM 요청을 한곳으로 모은 AI Gateway 구축기](https://tech.inflab.com/20260825-ai-gateway/) (인프랩, 2026.9.8)
    - 30곳 넘는 LLM 사용처의 모델 선택, API 키 관리, 사용량 관측을 한곳에 모으기 위해 Envoy AI Gateway 기반 사내 라우팅 서비스를 구축한 사례
    - LiteLLM Proxy, Portkey AI Gateway와 비교해 셀프호스팅 무료 플랜에서 예산/rate limit, OpenTelemetry 관측성, 비용 추적, 가드레일이 상용 플랜 뒤에 잠기지 않는 점을 Envoy 선택 이유로 설명
    - 서비스 코드에는 `low`/`medium`/`high` 등급만 노출하고, 게이트웨이 설정에서 실제 모델과 우선순위 fallback을 관리해 모델 은퇴와 가격 변동 대응 비용을 낮춤
    - 서비스명과 `X-Service-Feature` 헤더로 기능별 토큰·비용을 추적하고, 등급 라우팅과 사용량 가시화로 최고 월 대비 전체 LLM 비용을 약 78% 줄였다고 공유
- [커서, AI 비용 60% 절감하는 '커서 라우터' 공개… "작업별 최적 모델 자동 배정"](https://www.aitimes.com/news/articleView.html?idxno=213097) (AI타임스, 2026.7.23)
    - Cursor Router는 60만 건 이상의 실제 사용자 요청 데이터를 학습한 AI 분류기로 작업 난이도·맥락·도메인을 분석해 적합한 모델을 자동 선택한다고 소개
    - 단순 작업은 비용 효율 모델로, UI 수정은 디자인 강점 모델로, 장기 추론 작업은 고성능 추론 모델로 보내는 방식
    - 프롬프트 캐시 미스 비용까지 평가에 반영하고, 온라인 A/B 테스트에서 사용자 만족도와 코드 유지율을 핵심 지표로 사용했다고 설명
    - Auto Intelligence 모드는 최고 수준 모델과 비슷한 만족도를 유지하면서 비용을 약 60% 낮췄고, 기업 초기 운영에서는 30~50% 비용 절감 효과를 확인했다고 정리
- [메타, AI 비용 절감 위한 내부 라우팅 모델 '스위치보드' 개발](https://www.finance-scope.com/article/view/scp202607220022) (파이낸스스코프, 2026.7.23)
    - 메타 AAI 랩스가 작업 난이도를 점수화해 간단한 요청을 더 작고 저렴한 모델로 배정하는 내부 모델 라우팅 도구 `스위치보드`를 개발 중이라고 보도
    - 모든 요청에 최고급 모델 비용을 지불하는 비효율과 AI 인프라 지출 증가가 개발 배경이며, 최근 내부적으로 토큰 사용량 제한과 지출 추적 플랫폼 구축도 공지했다고 설명
    - 스위치보드는 아직 초기 단계라 최종 구현은 불확실하지만, 내부 배포뿐 아니라 외부 조직 대상 공개도 검토 중이라고 정리
    - 메타가 대규모 AI 인프라 투자를 비용 절감과 AI 도구 시장의 새 수익원으로 연결하려는 움직임으로 해석
- [GPT 5.6 luna 80% 비용 인하 성능 테스트(vs opus5, Gpt 5,6 sol)](https://www.linkedin.com/pulse/gpt-56-luna-80-%EB%B9%84%EC%9A%A9-%EC%9D%B8%ED%95%98-%EC%84%B1%EB%8A%A5-%ED%85%8C%EC%8A%A4%ED%8A%B8vs-opus5-sol-%EC%84%B1%EC%88%98-%EA%B9%80-cchgc)
    - 같은 프롬프트로 3인칭 드래곤 보스전을 만들게 한 비교에서 Luna 186원·9분 8초, Sol 3,931원·9분 27초, Claude Opus 5 120,854원·1시간 37분으로 비용 차이가 크게 났다고 정리
    - 공격 패턴, 선딜 신호, 구르기 무적, 2페이즈 전환, UI 같은 체크리스트는 세 모델 모두 통과했지만, 실제 플레이 품질은 Opus 5가 훨씬 몰입감 있었다고 평가
    - 핵심 차이로 Opus 5는 브라우저를 열어 스크린샷과 조작으로 직접 검증한 반면 Luna/Sol은 기본 지시만으로는 코드 작성 후 완료 선언에 머물렀다고 분석
    - 저렴한 모델을 쓸 때도 “직접 실행·검증하고 부족한 부분을 고쳐달라”는 명시적 지시를 붙이면 결과가 달라질 수 있으며, 모델 자체 성능뿐 아니라 Codex/Claude Code 같은 하네스 차이도 영향을 줄 수 있다고 본다

### MCP
* [MCP is DEAD](https://www.youtube.com/watch?v=JZW2W5rwsD4) (Youtube)
* [MCP is dead. Long live the CLI](https://ejholmes.github.io/2026/02/28/mcp-is-dead-long-live-the-cli.html)


## Terminal 도구

* [Cloudflare Computer](https://github.com/cloudflare/computer)
    - Durable Object 안의 SQLite를 권위 있는 상태로 삼는 virtual filesystem과, `workspace.runtime.exec(source, { backend })` 단일 실행 표면을 제공하는 에이전트용 컴퓨터 환경
    - Container backend는 SQLite 상태를 FUSE mount로 sandbox container에 투영해 Linux userland·실제 바이너리·네트워크를 제공하고, 변경 사항을 RPC로 다시 동기화
    - Worker 기반 isolate shell과 isolate JavaScript backend도 제공해 컨테이너 없이 just-bash나 ECMAScript module을 Dynamic Worker에서 실행할 수 있음
    - MCP 예제, Think agent 예제, runtime 비교 UI, Artifact·Assets 예제를 포함하지만 preview 단계라 API 안정성과 프로덕션 사용에는 주의가 필요
* [BBARIT Terminal](https://bbarit.com/)
    - AI agent, terminal, IDE, design, Office, embedded browser를 한 화면에 묶은 네이티브 AI workspace
    - repo를 읽고 안전하게 수정·검사·수정 반복을 수행하는 BBARIT Agent와, developer/reviewer 터미널을 격리된 worktree에서 돌리는 Broker Agent를 제공
* [Herdr](https://herdr.dev/)
    - 여러 coding agent를 하나의 터미널에서 실행·상태 확인·재접속할 수 있는 agent multiplexer
    - 각 agent를 실제 터미널에서 서버 프로세스로 유지하며 SSH나 휴대폰에서도 blocked/working/done 상태를 보고 이어서 지시할 수 있음
* [Orca](https://github.com/stablyai/orca)
    - Codex, Claude Code, OpenCode, Pi 같은 coding agent를 각자 isolated git worktree에서 나란히 실행·추적하는 ADE
    - parallel worktrees, terminal splits, mobile companion, SSH worktrees로 여러 agent의 결과를 비교하고 선택해 병합하는 흐름을 지원
* [Crabbox — Run Any Repository Command in the Right Box](https://crabbox.sh/) (김옥현 님 공유)
    - 로컬 편집 상태를 local container, cloud VM, SSH host, Windows/WSL2/macOS, managed sandbox 등 적절한 실행 환경으로 동기화해 명령을 실행하고 결과를 다시 스트리밍하는 CLI
    - fast test loop, coding agent sandbox, cross-platform 실행, browser/desktop QA, parallel experiments, GPU workload 같은 작업별 provider 추천과 `crabbox doctor` 검증 흐름을 제공
    - 작업 후 임대한 컨테이너나 sandbox를 정리하는 disposable execution 경로를 강조해, agent 하네스 선택과 실행 환경 격리·정리 보장을 분리해서 비교할 수 있게 한다

## Agent platform
* [The Secrets of Claude's Agent Platform From the Team Who Built It](https://www.youtube.com/watch?v=lLypHkIVLqc)
    - Every의 AI & I 인터뷰로, Anthropic Claude Platform 제품·엔지니어링 리더가 Managed Agents 방향을 설명
    - 목표와 예산만 주면 클라우드 컴퓨터 위 Claude를 실행·확장·관리하는 형태를 지향하며, 에이전트 제품의 운영 인프라 부담을 플랫폼이 맡는다는 관점
    - 하네스와 모델이 하나의 단위로 가까워지는 흐름, 팀용 에이전트 형태, 장시간 실행 에이전트의 프로덕션 안정성 이슈를 다룸
    - 법무팀의 마케팅 문구 리뷰 에이전트 사례, advisor/adversarial pair/swarm 같은 멀티 에이전트 오케스트레이션, outcome·budget 기반 성공 측정도 언급

## Open 스펙
- <https://agents.md/>
- <https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation>

### Skill
* <https://agentskills.io/>
  * [agentskills.io/ 소개](https://www.linkedin.com/feed/update/urn:li:activity:7408299241556606976/?updateEntityUrn=urn%3Ali%3Afs_updateV2%3A%28urn%3Ali%3Aactivity%3A7408299241556606976%2CFEED_DETAIL%2CEMPTY%2CDEFAULT%2Cfalse%29)
* [Agent Skills](https://github.com/addyosmani/agent-skills)
    - AI 코딩 에이전트가 개발 전 과정에서 일관되게 따를 수 있도록, 시니어 엔지니어의 워크플로·품질 게이트·베스트 프랙티스를 skill로 패키징한 저장소
    - `/spec`, `/plan`, `/build`, `/test`, `/review`, `/webperf`, `/code-simplify`, `/ship` 8개 slash command가 개발 생명주기 단계별 skill을 자동 활성화
    - `npx skills add addyosmani/agent-skills`로 24개 skill 전체를 설치하거나, `code-review-and-quality`, `interview-me`, `test-driven-development` 같은 개별 skill만 골라 설치 가능
    - Claude Code, Cursor, Codex, Copilot, Cline 등 70개 이상 에이전트/IDE 환경을 대상으로 한 설치 경로와 네이티브 통합 문서를 제공
* [Google Agent Skills](https://github.com/google/skills)
    - Google 제품과 Google Cloud 기술을 위한 Agent Skills 모음으로, `npx skills add google/skills`로 저장소의 개별 skill을 선택 설치할 수 있음
    - Google Cloud 시작·인증·온보딩, solution architecture, agentic analytics, data science workflow, bidirectional streaming, RAG, serverless app 같은 multi-product solution skill을 제공
    - Agent Platform, BigQuery AI/ML, Gemini API, Live API, Model Garden, prompt management, RAG Engine, eval flywheel 등 AI/ML 관련 운영 skill을 포함
    - GKE inference, cluster creation, networking, storage, reliability, productionize, troubleshooting 등 인프라 skill까지 포함해 클라우드 작업 절차를 에이전트 skill로 패키징하려는 방향을 보여줌
* [Three.js Game Skills](https://github.com/majidmanzarpour/threejs-game-skills)
    - Codex와 Claude Code에서 Three.js 브라우저 게임을 만들 때 쓰는 9개 agent skill 묶음으로, `threejs-game-director`가 gameplay, AAA 그래픽, UI, asset generation, audio, debug, QA/release skill을 라우팅
    - `SKILL.md`, reference, helper script와 Vite + TypeScript + Three.js scaffold를 함께 제공하며, 생성 게임에는 seeded RNG와 deterministic test hook, Playwright smoke/visual regression/bot playtest 템플릿을 포함
    - `npx skills add majidmanzarpour/threejs-game-skills --skill '*' -a codex -g -y` 또는 `-a claude-code`로 설치하며, 외부 API 키가 없으면 procedural/local asset 경로로 계속 진행한다고 설명
* https://www.productcompass.pm/p/pm-skills-marketplace-claude
* [Claude Skills는 굉장하다, MCP보다 더 큰 혁신일지도](https://news.hada.io/topic?id=23734)

## Children
- [[claude-code]]
- [[ai-agent-harness]]

## Related
- [[ai-agent-role]]
- [[ai-productivity]]
