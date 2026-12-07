## Hi, i'm Fedor Bogatyrev 👋

Go developer with a growing focus on **Application Security (AppSec)**. I build backends and enjoy understanding how things break — from unsafe input handling to misconfigured containers.

**Languages & fundamentals:**
- **Go** — primary language (goroutines, channels, context, interfaces)
- **Python** — read-only (can understand and modify existing code)
- **SQL** — queries, indexes, transactions
- **Bash** — basic scripting

**Infrastructure & DevOps:**
- **Linux** — CLI, systemd, networking basics
- **Docker** — multi-stage builds, `distroless`, non-root users
- **Docker Compose** — healthchecks, service dependencies
- **CI/CD** — GitHub Actions: tests, linting, builds
  
**AppSec focus:**
- **OWASP Top 10 (2025)** — understanding of Broken Access Control, Security Misconfiguration, Injection, Authentication Failures
- **Secure coding in Go** — parameterized SQL (no string concatenation), `crypto/rand` for tokens, bcrypt for passwords, constant-time comparison
- **Security tooling** — `gosec` (SAST for Go), `govulncheck` (dependency vulnerability scanner), `golangci-lint`
- **Container security** — non-root users, minimal base images (`distroless`), no secrets in layers

**My Pet Project:**

**1. [REST API Scheduler Task](https://github.com/Wahnt/rest-api-scheduler-task/pull/1) — task scheduler with recurring events**
Go, Chi, PostgreSQL, JWT, Docker, CI.
Features: JWT auth, graceful shutdown, layered architecture, tests, GitHub Actions.
**Security touches:** parameterized queries, JWT algorithm verification, non-root Docker image.

**2. [Port Scanner](https://github.com/Wahnt/portscan) — concurrent TCP scanner with banner grabbing**
Go, `net`, worker pool, `golang.org/x/time/rate`, Docker.
Features: worker pool with bounded concurrency, rate limiting, banner grabbing (reads first bytes from services like SSH/HTTP), graceful shutdown on `SIGINT`.
**What I practiced:** goroutines, channels, `context` cancellation, `net.Dialer` timeouts, classifying errors (closed vs filtered), separating the engine (`scanner`) from the probe (`probe`) and output (`reporter`).

**Contact:**
- Telegram: [@Theod_ore]
