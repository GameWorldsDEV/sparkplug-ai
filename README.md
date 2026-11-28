# Spark Plug ⚡ — Local-First AI Inference Broker

Spark Plug routes AI agent workloads between **local models** and **cloud models**, so teams can run fast, private, low-cost inference on their own hardware and fall back to the cloud only when needed.

## What it does
- **Smart routing** between local (llama.cpp, MLX, Ollama) and cloud (Anthropic, OpenAI) models
- **Model residency** — keeps the right models loaded on GPU, swaps on demand
- **Request queuing & session management** for many agents at once
- **Routing policies** — cost, latency, privacy, and capability rules
- **Image/video generation pipelines** alongside text models

## Built on
NVIDIA DGX Spark (GB10 Blackwell, 128 GB unified memory) · Python · Docker Compose · Supabase · MCP

## Roadmap
- [x] Core broker + routing
- [x] Local model residency + queue
- [ ] Public Community edition (Q1 2027)
- [ ] Marketplace for model + agent configs

---
**Status:** in active development · public release and demos coming soon.

Built by [Antonio Noel](https://github.com/GameWorldsDEV) · Founder, GameWorlds Technology & Development LLC · [gameworlds.online](https://gameworlds.online)

