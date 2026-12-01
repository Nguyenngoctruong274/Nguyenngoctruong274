<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:00ADD8&height=200&section=header&text=Nguyen%20Ngoc%20Truong&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Backend%20Engineer%20%E2%80%A2%20Go%20%E2%80%A2%20Distributed%20Systems&descAlignY=58&descSize=18" width="100%"/>

<div align="center">

<a href="https://github.com/Nguyenngoctruong274">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&pause=1000&color=00ADD8&center=true&vCenter=true&width=640&lines=Building+reliable+backends+in+Go+%F0%9F%9A%80;Payments+%E2%80%A2+Ledgers+%E2%80%A2+Event-driven+systems;Shipping+one+real-world+project+every+10+days" alt="Typing SVG" />
</a>

<br/>

![Profile views](https://komarev.com/ghpvc/?username=Nguyenngoctruong274&color=00ADD8&style=flat-square&label=PROFILE+VIEWS)
![Followers](https://img.shields.io/github/followers/Nguyenngoctruong274?style=flat-square&color=00ADD8&label=FOLLOWERS)

<br/>

<a href="https://www.linkedin.com/in/gnourt274/"><img src="https://img.shields.io/badge/LinkedIn-gnourt274-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/Nguyenngoctruong274?tab=repositories"><img src="https://img.shields.io/badge/GitHub-Projects-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
<a href="https://www.buymeacoffee.com/nguyenngoctruong"><img src="https://img.shields.io/badge/Buy_me_a_coffee-☕-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black" alt="Buy me a coffee" /></a>

</div>

---

### 👨‍💻 About me
```go
type Engineer struct {
    Name     string
    Role     string
    Stack    []string
    Focus    []string
    Learning string
}

var truong = Engineer{
    Name:     "Nguyễn Ngọc Trường",
    Role:     "Backend Engineer",
    Stack:    []string{"Go", "PostgreSQL", "Redis", "Kafka", "gRPC", "Docker", "Kubernetes"},
    Focus:    []string{"payments & ledgers", "event-driven systems", "observability"},
    Learning: "building one production-style Go project every 10 days",
}
```

### 🛠️ Tech stack

<div align="center">

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white)
![gRPC](https://img.shields.io/badge/gRPC-244c5a?style=for-the-badge&logo=grpc&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)

</div>

### 🚀 10-day build series

One real-world backend project every 10 days, built in the open with daily commits.

| # | Project | What it shows | Status |
|---|---|---|---|
| 01 | [**go-ledger**](https://github.com/Nguyenngoctruong274/go-ledger) | Double-entry wallet: ordered row locks, idempotency, transactional outbox, signed webhooks, Prometheus metrics, end-to-end tests | ✅ [v1.0.0](https://github.com/Nguyenngoctruong274/go-ledger/releases/tag/v1.0.0) |
| 02 | [**go-ratelimiter**](https://github.com/Nguyenngoctruong274/go-ratelimiter) | Distributed rate limiter: token bucket, sliding window and GCRA as atomic Redis Lua scripts, HTTP middleware, policies with hot reload, circuit breaker with local fallback, pipelining, Prometheus metrics | ✅ [v1.0.0](https://github.com/Nguyenngoctruong274/go-ratelimiter/releases/tag/v1.0.0) |
| 03 | [**go-jobqueue**](https://github.com/Nguyenngoctruong274/go-jobqueue) | Background job queue on PostgreSQL: `SKIP LOCKED` claims with leases and fencing tokens, retries with backoff and jitter, dead-letter queue, reaper, worker pool, transactional enqueue, `LISTEN/NOTIFY`, metrics and alerts | ✅ [v1.0.0](https://github.com/Nguyenngoctruong274/go-jobqueue/releases/tag/v1.0.0) |
| 04 | [**go-partner-export**](https://github.com/Nguyenngoctruong274/go-partner-export) | Daily partner file export: report day in a time zone, pipe-delimited CSV, archive to GCS with locally computed V4 signed URLs, SFTP delivery with pinned host keys and atomic upload, replayable runs, Prometheus metrics and alerts | ✅ [v1.0.0](https://github.com/Nguyenngoctruong274/go-partner-export/releases/tag/v1.0.0) |
| 05 | [**go-webhook-gateway**](https://github.com/Nguyenngoctruong274/go-webhook-gateway) | Reliable webhook delivery: HMAC signing with secret rotation, transactional fan-out on PostgreSQL, fenced retries with backoff, per-endpoint circuit breaker, rate limit and ordering shared across instances, SSRF guard at the socket, customer API with replay, metrics and alerts, Docker stack smoke-tested in CI | ✅ [v1.0.0](https://github.com/Nguyenngoctruong274/go-webhook-gateway/releases/tag/v1.0.0) |
| 06 | [**go-saga-orders**](https://github.com/Nguyenngoctruong274/go-saga-orders) | Order saga across three services over Kafka: orchestration with compensation, transactional outbox and inbox for exactly-once effects, crash recovery, timeouts and dead-lettered sagas, saga timeline API, choreography compared on the same code, metrics and tested alerts, Docker stack smoke-tested in CI | ✅ [v1.0.0](https://github.com/Nguyenngoctruong274/go-saga-orders/releases/tag/v1.0.0) |

### 📦 Featured work

| Project | Description | Stack |
|---|---|---|
| [**go-ledger**](https://github.com/Nguyenngoctruong274/go-ledger) | Double-entry wallet service: no double charges, no deadlocks, no lost events; tested end to end | Go · PostgreSQL · Prometheus · Docker |
| [**go-ratelimiter**](https://github.com/Nguyenngoctruong274/go-ratelimiter) | Distributed rate limiter: one limit across every instance through Redis Lua scripts; library, middleware or service; 96k checks/s with pipelining | Go · Redis · Prometheus · Docker |
| [**go-jobqueue**](https://github.com/Nguyenngoctruong274/go-jobqueue) | Job queue on PostgreSQL: each attempt runs once, crashed workers lose the lease not the job, enqueue in your own transaction; verified end to end | Go · PostgreSQL · Prometheus · Docker |
| [**go-webhook-gateway**](https://github.com/Nguyenngoctruong274/go-webhook-gateway) | Webhook gateway: signed deliveries to customer endpoints with retries, circuit breakers and SSRF protection; every instance shares state through PostgreSQL; ten documented design decisions | Go · PostgreSQL · Prometheus · Docker |
| [**go-saga-orders**](https://github.com/Nguyenngoctruong274/go-saga-orders) | Order saga across three services over Kafka: every effect exactly once through an outbox and inboxes, fenced retries and timeouts that compensate, operator replay, and the same flow as a choreography to show what the orchestrator buys | Go · PostgreSQL · Kafka · Prometheus · Docker |
| [**cinema-seating-reservation**](https://github.com/Nguyenngoctruong274/cinema-seating-reservation) | REST API for cinema layouts and seat reservations that enforces social-distancing rules | Go · Gin |
| [**Two-factor-authentication**](https://github.com/Nguyenngoctruong274/Two-factor-authentication) | Centralized JWT auth: login service issues tokens, a resource service checks revocation on every request | Go · Gin · MongoDB |

### 📊 GitHub stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=Nguyenngoctruong274&show_icons=true&theme=tokyonight&hide_border=true&count_private=true&include_all_commits=true" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Nguyenngoctruong274&layout=compact&theme=tokyonight&hide_border=true&langs_count=6" />

<img src="https://streak-stats.demolab.com?user=Nguyenngoctruong274&theme=tokyonight&hide_border=true" />

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Nguyenngoctruong274&theme=tokyo-night&hide_border=true&area=true" />

</div>

### 🐍 Contribution snake

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Nguyenngoctruong274/Nguyenngoctruong274/output/github-snake-dark.svg" />
  <img alt="contribution snake" src="https://raw.githubusercontent.com/Nguyenngoctruong274/Nguyenngoctruong274/output/github-snake.svg" />
</picture>

### ☕ Support

If one of these projects saved you a debugging night, a coffee keeps the
next one going.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00ADD8,50:203a43,100:0f2027&height=110&section=footer" width="100%"/>
