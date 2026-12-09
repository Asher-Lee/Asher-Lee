<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&height=230&text=Asher&fontSize=84&fontAlignY=42&desc=Backend%20%C2%B7%20Data%20Pipeline%20%C2%B7%20Cloud&descAlignY=68&descSize=20&color=0:0d9488,50:0ea5e9,100:6366f1&fontColor=ffffff&animation=twinkling" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=22&duration=2500&pause=900&color=38BDF8&center=true&vCenter=true&width=700&height=40&lines=Python+Backend+Developer;Sensor+data+pipelines+for+greenhouses;On-prem+greenhouse+control+over+Modbus+TCP;AWS+%2B+Terraform" alt="typing" />

</div>

## About

```python
class Asher:
    role = "Backend Developer"
    since = 2016
    domain = ["smart farm", "time-series data", "search", "recommendation"]
    builds = ["data pipelines", "API servers", "cloud infrastructure", "on-prem control systems"]
    works_by = ["docs before code", "tests as a CI gate", "AI code review on every PR"]
```

## Now

**On-premises greenhouse control system**

- 구성: Modbus TCP PLC 게이트웨이 · 제어 판정 엔진 · REST API 서버 · 클라우드 업로더 · 워치독 · 가상 PLC 시뮬레이터 (Docker Compose, 컨테이너 8개)
- 제어: 일출·일몰 기준 단계 스케줄, 환기·난방 기준선, 데드존이 있는 P밴드 창 개도, 커튼·유동팬·냉난방기 조건표, 수동 명령 만료, 보호 규칙 우선순위
- 저장: PostgreSQL, If-Match 낙관적 잠금 기반 설정 저장, 설정 변경 이력, 마이그레이션 사슬 검증
- 화면: React 19 · TypeScript · TanStack Router/Query · ECharts · Tailwind
- 검증: 가상 물리 시뮬레이터 배속 시험, 요구사항 ID 단위 코드 대조, 커버리지 90% CI 게이트

**Sensor data platform**

- 구조: 메타데이터 관리(Django) · 수집 · 계산 엔진 · 조회 API(FastAPI) 4개 서비스, 공유 DB 계약과 SQS 큐로 연결
- 수집: 스케줄 발행 → 외부 API 호출 → 적재 3단계 큐 분리, Redis 토큰 버킷 rate limit, DLQ와 복구 스윕
- 계산: 원본 → 리샘플링 → 파생 지표 → 집계 4단계, 의존 그래프 기반 부분 재계산(지연 도착 데이터 처리)
- 조회: Cognito JWT 검증, 결측 구간 gap-fill, 차트용 다운샘플링, zstd 응답 압축
- 인증·알림: Django REST Framework, 3단계 역할 권한 모델, Celery · RabbitMQ 비동기 발송

**Infrastructure**

- AWS: VPC(2 AZ) · ECS Fargate(ARM64) · RDS PostgreSQL · SQS · Cognito · Secrets Manager · ALB
- IaC·CI: Terraform, GitHub Actions, PR 단위 AI 코드 리뷰(Claude · Codex)

**Side projects**

- [TCGDUCK](https://tcgduck.com): 읽기 API · 쓰기 API(JWT) · 관리 도구 3-tier, 다중 소스 시세 수집·매칭 파이프라인, Next.js SSR(ko · en · ja), Expo Android
- Godot 4 게임 개발 (GDScript)

## Tech stack

<div align="center">

[![Skills](https://skillicons.dev/icons?i=python,fastapi,django,flask,postgres,mysql,redis,kafka&perline=8)](https://skillicons.dev)

[![Skills](https://skillicons.dev/icons?i=aws,terraform,docker,kubernetes,githubactions,linux,nginx,rabbitmq&perline=8)](https://skillicons.dev)

[![Skills](https://skillicons.dev/icons?i=react,ts,nextjs,tailwind,vite,godot&perline=8)](https://skillicons.dev)

</div>

## Contributions

<div align="center">

<img src="https://raw.githubusercontent.com/Asher-Lee/Asher-Lee/main/profile-3d-contrib/profile-night-rainbow.svg" width="100%" alt="3D contribution graph" />

<img src="https://streak-stats.demolab.com?user=Asher-Lee&theme=tokyonight&hide_border=true" alt="streak" />

<img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=Asher-Lee&theme=tokyonight&utcOffset=9" alt="productive time" />

<img src="https://github-trophies.vercel.app/?username=Asher-Lee&theme=tokyonight&no-frame=true&no-bg=true&row=1&column=6" alt="trophies" />

</div>

## Arcade

내 잔디밭으로 돌아가는 게임들. 매일 새로 그려진다.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Asher-Lee/Asher-Lee/output/pacman-contribution-graph-dark.svg" />
  <img alt="pacman contribution graph" src="https://raw.githubusercontent.com/Asher-Lee/Asher-Lee/output/pacman-contribution-graph.svg" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Asher-Lee/Asher-Lee/output/tetris-contribution-graph-dark.svg" />
  <img alt="tetris contribution graph" src="https://raw.githubusercontent.com/Asher-Lee/Asher-Lee/output/tetris-contribution-graph.svg" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Asher-Lee/Asher-Lee/output/snake-dark.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/Asher-Lee/Asher-Lee/output/snake.svg" />
</picture>

<img src="https://readme-jokes.vercel.app/api?theme=tokyonight&hideBorder" alt="dev joke" />

<img src="https://capsule-render.vercel.app/api?type=waving&height=110&section=footer&color=0:0d9488,50:0ea5e9,100:6366f1" width="100%" />

</div>
