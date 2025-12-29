# Agent 42 - Production AI Architecture

## 🏗️ **What This Is**

**Agent 42** is a production-ready, multi-agent AI orchestration system built on **LangGraph**, featuring:

- **Multi-Agent Workflows** - Parallel task execution with dependency management
- **LLM Orchestration** - Anthropic Claude + OpenAI GPT integration
- **Observability Stack** - Prometheus + Grafana + Structured Logging
- **Scalable Infrastructure** - Docker + Docker Compose + Kubernetes-ready
- **Production Safety** - Health checks, graceful shutdown, retry logic

## 🚀 **Quick Start**

### Prerequisites
```bash
# Required
docker --version          # v25+
docker-compose --version  # v2.20+
python --version          # 3.11+

# API Keys
export ANTHROPIC_API_KEY="your-key"
export OPENAI_API_KEY="your-key"
```

### Deploy Locally
```bash
# 1. Clone & navigate
git clone https://github.com/Senpai-Sama7/agent-42-production.git
cd agent-42-production

# 2. Build & run
docker-compose -f docker-compose.prod.yml up -d

# 3. Verify health
curl http://localhost:8000/health

# 4. Access dashboards
# API:        http://localhost:8000
# Grafana:    http://localhost:3000 (admin/admin)
# Prometheus: http://localhost:9090
```

## 📊 **Architecture**

```
┌─────────────────────────────────────────┐
│         Client / External Systems       │
└────────────────┬────────────────────────┘
                 │
        ┌────────▼────────┐
        │   API Gateway   │ (Port 8000)
        └────────┬────────┘
                 │
    ┌────────────┼────────────┐
    │            │            │
┌───▼──┐ ┌──────▼──────┐ ┌──▼────┐
│Agent │ │ LangGraph   │ │Cache  │
│Logic │ │  Runtime    │ │(Redis)│
└──────┘ └──────┬──────┘ └───────┘
                 │
    ┌────────────┼────────────┐
    │            │            │
┌───▼──────┐ ┌──▼────┐ ┌─────▼─┐
│Claude 3  │ │ GPT   │ │Vector │
│(Anthropic)│ │(OpenAI)│ │DB    │
└──────────┘ └───────┘ └───────┘
                 │
      ┌──────────┼──────────┐
      │          │          │
 ┌────▼──┐ ┌───▼────┐ ┌───▼────┐
 │Postgres│ │Prometheus│ │Grafana │
 │(Data) │ │(Metrics) │ │(Viz)  │
 └───────┘ └─────────┘ └────────┘
```

## 📦 **Core Components**

### 1. **LangGraph Agent Runtime** (`langgraph_api_server.py`)
- Multi-agent task orchestration
- Dependency graph execution
- Streaming output support
- Error recovery & retries

### 2. **Docker Infrastructure** (`docker-compose.prod.yml`)
- Containerized API server
- PostgreSQL for state persistence
- Prometheus for metrics collection
- Grafana for visualization

### 3. **Observability Pipeline**
- Structured JSON logging
- Prometheus metrics endpoint `/metrics`
- Grafana dashboards (pre-configured)
- Health checks & uptime tracking

### 4. **API Endpoints**

| Endpoint | Method | Purpose |
|----------|--------|----------|
| `/health` | GET | System health check |
| `/metrics` | GET | Prometheus metrics |
| `/v1/agents` | GET | List available agents |
| `/v1/workflows` | POST | Execute workflow |
| `/v1/workflows/{id}` | GET | Get workflow status |
| `/v1/workflows/{id}/cancel` | POST | Cancel running workflow |

## 🔧 **Configuration**

### Environment Variables
```bash
# LLM Keys
ANTHROPIC_API_KEY=sk-...
OPENAI_API_KEY=sk-...

# Deployment
ENVIRONMENT=production
PORT=8000
WORKERS=4
LOG_LEVEL=INFO

# Database
POSTGRES_USER=langgraph
POSTGRES_PASSWORD=secure_pass
POSTGRES_DB=claims
```

## 📈 **Performance Targets**

- **Latency**: <2s per agent decision (p95)
- **Throughput**: 100+ concurrent workflows
- **Availability**: 99.9% uptime
- **Memory**: <512MB per container
- **CPU**: Single core capable

## 🛡️ **Production Safety**

✅ **Health Checks** - Every 10s
✅ **Graceful Shutdown** - 30s timeout
✅ **Retry Logic** - Exponential backoff
✅ **Error Handling** - Structured logging
✅ **Rate Limiting** - Request throttling
✅ **Monitoring** - 24/7 observability

## 📚 **Documentation**

- [Architecture Deep Dive](./docs/ARCHITECTURE.md)
- [Deployment Guide](./docs/DEPLOYMENT.md)
- [API Reference](./docs/API.md)
- [Troubleshooting](./docs/TROUBLESHOOTING.md)

## 🤝 **Contributing**

1. Fork the repository
2. Create feature branch: `git checkout -b feature/xyz`
3. Commit changes: `git commit -am 'Add feature'`
4. Push & create PR

## 📝 **License**

MIT License - See LICENSE file for details

---

**Built with** 🔧 LangGraph • Claude 3 • GPT-4 • Prometheus • Grafana

**Author:** [Senpai-Sama7](https://github.com/Senpai-Sama7) | **Location:** Oakland, CA