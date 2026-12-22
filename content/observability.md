- <https://grafana.com/observability-survey/2024/>

## Concept

- <https://www.splunk.com/en_us/blog/learn/melt-metrics-events-logs-traces.html>

## AI 에이전트 디버깅

- [How to effectively debug when you no longer understand the code](https://copyconstruct.medium.com/how-to-effectively-debug-when-you-no-longer-understand-the-code-bd3dcb2c5f7b) (Cindy Sridharan, 2026.10.10)
    - 지연·메모리 누수·멈춤 사례를 통해 코드만 읽고 만든 그럴듯한 설명보다 로그·프로파일·네트워크 등 실제 실행 증거로 원인을 검증해야 한다고 강조
    - 관측 사실을 모은 `factual tier`와 가설을 다루는 `derivative tier`를 분리하고, 모든 사실을 제약 조건으로 삼아 하나라도 모순되는 가설은 배제
    - 대조군과 비교해 신호를 추린 뒤, 소수 가설만 설명할 수 있는 강한 신호로 후보를 좁히고 모든 사실에 대조해 검증하는 3단계 루프를 제안
    - 신호가 약하거나 모든 가설이 실패하면 추측을 늘리지 말고 더 낮은 계층의 데이터를 수집하며, 반대 검토자도 주장 자체보다 대조군·수집 방법·근거를 검증해야 한다고 설명
    - 개발자의 역할을 코드 이해에서 검증 루프 설계로 확장하고, 에이전트에는 원시 데이터를 제공하되 읽기 전용·조사 범위·기간 제한·개인정보 보호·감사 가능한 접근 정책을 적용할 것을 제안

## Trace

- [대규모 분산 시스템 추적 플랫폼, Pinpoint](https://d2.naver.com/helloworld/1194202)
- [otel-desktop-viewer](https://github.com/CtrlSpice/otel-desktop-viewer)
  - 로컬 개발 환경에서 OpenTelemetry traces, metrics, logs를 받아 `localhost:8000` UI로 탐색하는 Go 기반 CLI 도구. OTLP gRPC `4317`, HTTP `4318` 수신기를 제공한다.

## Platform

- [OneUptime](https://oneuptime.com/)
  - uptime monitoring, status page, on-call, incident management, logs, metrics, traces를 한 플랫폼에 묶은 오픈소스(Apache 2.0) 관측성·인시던트 관리 도구. Pingdom, Statuspage, PagerDuty, Datadog, Sentry를 대체하는 구성을 표방한다.
  - OpenTelemetry-native이며, Cloud 무료 플랜과 Docker Compose·Kubernetes(Helm) self-hosted Community Edition을 제공한다. AI 에이전트가 인시던트의 traces·logs·metrics를 읽어 근본 원인을 설명하고 수정 PR을 여는 기능을 내세운다.
- [OpenObserve](https://github.com/openobserve/openobserve)
  - logs, metrics, traces, RUM, session replay, SLO, LLM observability를 다루는 오픈소스 관측성 플랫폼. Datadog, Splunk, Elasticsearch 대안을 표방하며 단일 바이너리 배포와 낮은 저장 비용을 강조한다.
- [Uptrace](https://github.com/uptrace/uptrace)
  - OpenTelemetry traces, metrics, logs를 지원하는 오픈소스 APM 플랫폼. ClickHouse 기반 self-hosted 구성과 분산 추적, 성능 모니터링을 주요 용도로 한다.
- [SigNoz](https://github.com/signoz/signoz)
  - OpenTelemetry-native 오픈소스 관측성 플랫폼. logs, metrics, traces를 한 도구에서 다루며 APM, distributed tracing, log management, infra monitoring 기능을 제공한다.

## APM

<http://www.javaperformancetuning.com/articles/apm1b.shtml>

자원사용량으로 Applicatino 성능저하를 설명하기 어려움 애플리케이션
서비스가 필요로 하는 자원 중에 단 하나라도 부족하면 수행될 수 없음

Application은 물리적인 리소스를 직접 사용할 수 없음

OS나 시스템S/W는 H/W나 다른 하위 S/W 리소스를 Warping하여

시스템에 존재하는 모든 리소스를 리스트업할 수 없음(현실적으로 불가능)

어플리케이션을 프로파일링

자원의 부족은 자원사용량보다는 서비스 응답시간을 토해서 검출하는 것이
효과적

개별 트랜잭션의 응답시간을 분포도로 모니터링

외부리소스 호출부분..

외부리소스를 사용하는 클래스/메소드 연계지점

### Jennifer

[Jennifer 4.0 사용기](http://blog.openframework.or.kr/82)

<http://blog.naver.com/firebats?Redirect=Log&logNo=30039537369&vid=0>

### Spring insight

<http://www.infoq.com/interviews/travis-springinsight>

## Infra monitoring

- <https://github.com/facebook/osquery>
- <https://github.com/oshi/oshi>
- <https://github.com/hyperic/sigar>
- <https://github.com/firehol/netdata>
- <https://github.com/KDAB/hotspot>

### Linux monitoring

#### 메모리 체크

```sh
free
free -m
free -mt
cat /proc/meminfo
top
```

F, n 엔터

#### vmstat

```sh
vmstat -a
```

- -a : buffer와 cache가 inact와 active
- -S : 단위 지정. k,K,m,M는 각각 1000, 1024, 1000000, 1048576로 나눈 값을 의미
- -f : forks
- -s : 이벤트와 메모리 사용량 통계
- -m : slab 정보
- -d : 디스크 정보
- -p : 디스크 파티션 정보 (fdisk –l 명령어로 어떤 파티션이 있는지 확인 가능함)

#### iostat

- `iostat -x` : device 별로
- `iostat -xd 5`

## SRE

- [What’s the Difference Between DevOps and SRE? (class SRE implements DevOps)](https://www.youtube.com/watch?v=uTEL8Ff1Zvk)
- <https://www.khanacademy.org/college-careers-more/career-content/work-in-tech#site-reliability-engineer>
- [Search Reliability Engineering (부제: 지진에도 흔들리지 않는 네이버 검색시스템)](https://www.slideshare.net/deview/216sresearchreliabilityengineering)

### Google infra

- [Google Production Environment](https://www.youtube.com/watch?v=dhTVVWzpc4Q)
- [Inside a Google data center](https://www.youtube.com/watch?v=XZmGGAbHqa0)

## Children
- [[logging]]

## Related
- [[system-memory]]
