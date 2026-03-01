# trading-arena

Multi-agent A-share research system with real-time debate and visualization

## motivation

Analyzing A-share markets is hard. Traditional tools give you data but not insight. Multiple perspectives matter when evaluating stocks, but coordinating human analysts is slow and expensive.

This project simulates a research team where AI agents take different analytical roles (fundamental analyst, technical analyst, sentiment analyst, risk manager) and debate investment theses in real-time. You get to watch their arguments, see where they agree or conflict, and make better-informed decisions. Think of it as a research team that never sleeps and costs nothing to scale.

## architecture

```mermaid
graph TB
    A[Market Data Feed] --> B[Data Processor]
    B --> C{Agent Orchestrator}
    C --> D[Fundamental Agent]
    C --> E[Technical Agent]
    C --> F[Sentiment Agent]
    C --> G[Risk Agent]
    D --> H[Debate Arena]
    E --> H
    F --> H
    G --> H
    H --> I[Consensus Engine]
    I --> J[WebSocket Server]
    J --> K[Web Dashboard]
    H --> K
    L[Config Store] --> C
    L --> B
```

## getting started

### install

```
pip install trading-arena
```

Or from source:

```
git clone https://github.com/yourusername/trading-arena.git
cd trading-arena
pip install -e .
```

### quickstart

```python
from trading_arena import Arena, Agent
from trading_arena.agents import FundamentalAgent, TechnicalAgent

# Initialize the arena
arena = Arena(
    market="a-share",
    update_interval=60  # seconds
)

# Add agents
arena.add_agent(FundamentalAgent(name="Graham"))
arena.add_agent(TechnicalAgent(name="Wyckoff"))

# Start debate on a stock
debate = arena.start_debate(
    ticker="600519.SH",  # Moutai
    duration_minutes=10
)

# Watch the debate live
for message in debate.stream():
    print(f"[{message.agent}]: {message.content}")

# Get final consensus
result = debate.get_consensus()
print(f"Rating: {result.rating}, Confidence: {result.confidence}")
```

## how it works

The system polls market data at configured intervals and feeds it to specialized agents. Each agent analyzes the data from its domain (fundamentals, technicals, sentiment, risk) and generates opinions with supporting evidence.

These opinions enter the debate arena where agents can respond to each other's arguments. The debate follows a structured protocol: claim, evidence, counter-argument, synthesis. A consensus engine tracks agreement levels and identifies key points of contention.

The web dashboard shows this process in real-time through WebSocket updates. You see agent positions plotted on agreement/conviction axes, argument threads as they develop, and live charts of the underlying market data.

All agent reasoning uses configured LLM backends (OpenAI, Anthropic, or local models via Ollama). Each agent has a system prompt defining its analytical approach and personality.

## configuration

Create `config.yaml` in your project root:

```yaml
market:
  source: "tushare"  # or "akshare", "local"
  api_key: "your_key_here"
  update_interval: 60

agents:
  fundamental:
    model: "gpt-4"
    temperature: 0.3
  technical:
    model: "claude-3-sonnet"
    temperature: 0.5
  sentiment:
    model: "gpt-3.5-turbo"
    temperature: 0.7

debate:
  max_rounds: 5
  timeout_minutes: 15
  min_consensus: 0.7

server:
  host: "localhost"
  port: 8080
  cors_origins: ["http://localhost:3000"]
```

Environment variables:

```bash
TRADING_ARENA_CONFIG=/path/to/config.yaml
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
```

## faq

**Q: Does this actually trade stocks?**

No. This is a research and analysis tool. It generates opinions and debates, but executes no trades. You still need to make your own decisions.

**Q: Which data sources are supported?**

Tushare and AkShare for A-share data. You can also implement custom data adapters by subclassing `MarketDataSource`.

**Q: Can I add custom agents?**

Yes. Subclass `BaseAgent` and implement the `analyze()` and `respond()` methods. See `docs/custom-agents.md` for details.

**Q: What models work best?**

GPT-4 and Claude 3 Opus give the most coherent arguments. Smaller models work but tend to be repetitive. Local models via Ollama are possible but quality varies.

**Q: How much does this cost to run?**

Depends on your debate frequency and model choice. A typical 10-minute debate with 4 agents using GPT-4 costs around $0.50 in API calls.

**Q: Is real-time data required?**

No. You can run debates on historical data by setting `market.mode: "backtest"` in config.

## license

MIT
