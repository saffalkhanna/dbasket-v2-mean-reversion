# 🧠 CortexFlow EA – Adaptive Multi-Asset Correlation Engine for MetaTrader 5

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://saffalkhanna.github.io)

> **A production-grade Expert Advisor for MetaTrader 5, designed for traders who seek statistical edge through dynamic basket correlation, regime detection, and low-latency execution.**  
> Inspired by the architecture of `dbasket-EA`, this project reimagines the core principles of pairwise hedging and introduces a self-optimizing neural filter for currency, commodity, and index baskets.

---

## 📥 Quick Start – Download & Installation

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://saffalkhanna.github.io)

1. Click the badge above or navigate to the **Releases** tab.
2. Download the `.ex5` compiled file and the accompanying `cortexflow_config.json`.
3. Place the `.ex5` into your `MQL5/Experts/` directory.
4. Restart MetaTrader 5, drag the EA onto a **EURUSD** chart (primary pair), and configure the basket via the panel.

---

## 🧬 System Architecture (Mermaid Diagram)

```mermaid
flowchart TD
    A[Market Data Feed] --> B[Correlation Matrix Builder]
    B --> C{Regime Detection Layer}
    C -->|High Correlation Regime| D[Pair Selection Engine]
    C -->|Low Correlation Regime| E[Mean Reversion Filter]
    D --> F[Odd Ratio Position Sizing]
    E --> F
    F --> G[Execution Manager]
    G --> H[MT5 Order Sender]
    H --> I[Hedged Basket Positions]
    I --> J[P&L Feedback Loop]
    J --> K[Self-Optimizing Bayesian Updater]
    K --> B
```

The architecture resembles a **neural coral reef** – each module communicates like polyps in a colony, reacting to shifts in the current without central command. The correlation matrix is rebuilt every 12 bars (default), ensuring the system never anchors to stale relationships.

---

## 🔍 Why CortexFlow EA? A Seasoned Perspective

Most correlation EAs treat the market as a static graph. CortexFlow EA perceives it as a **living ecosystem**. The system does not merely hedge; it *listens* to the resonance between pairs. When EURUSD, GBPUSD, and USDCHF begin to vibrate on the same frequency (high correlation), it opens a balanced synthetic position. When dissonance appears (regime shift), it pivots to mean-reversion scalps.

This is not a "set-and-forget" tool. It is a **co-pilot for the analytical trader** who values statistical rigor over guesswork.

---

## 📋 Example Profile Configuration

The EA uses a **JSON profile** located in the `MQL5/Files/` directory. Below is a typical configuration for a conservative basket on the major pairs:

```json
{
  "profile_name": "classic_major_basket",
  "primary_pair": "EURUSD",
  "basket_pairs": ["EURUSD", "GBPUSD", "USDCHF", "USDJPY"],
  "hedge_ratio_method": "odd_ratio",
  "correlation_threshold": 0.72,
  "regime_lookback": 50,
  "max_spread_allowance": 1.8,
  "lot_size_calculation": "dynamic_risk_percent",
  "risk_per_trade_pct": 0.15,
  "neural_filter_enabled": true,
  "neural_filter_confidence": 0.65,
  "time_filter_trading_hours": [8, 20],
  "time_filter_timezone": "UTC+2",
  "claude_api_key": "your_key_here",
  "openai_api_key": "your_key_here"
}
```

> **Note:** The `odd_ratio` method positions lots in a non-linear fashion to reduce correlation drag. This is inspired by bio-mimicry of ant colony foraging strategies.

---

## 🖥️ Example Console Invocation

For backtesting via the MetaTrader 5 Strategy Tester or terminal automation:

```bash
# Run in Strategy Tester with custom profile
tester.exe --symbol EURUSD --period H1 --model "Every tick" --deposit 10000 --expert CortexFlowEA.ex5 --profile classic_major_basket

# Monitor live via terminal logs
MetaEditor.exe /run:CortexFlowEA.ex5 /config:cortexflow_config.json /terminal:demo
```

---

## 🖥️ Emoji OS Compatibility Table

| Operating System       | MetaTrader 5 Build | CortexFlow EA Tested | Emoji Status |
|------------------------|--------------------|----------------------|--------------|
| Windows 10 (x64)       | 4800+              | ✅ Fully Supported   | 🪟✅        |
| Windows 11 (x64)       | 4900+              | ✅ Fully Supported   | 🪟✅        |
| Windows Server 2022    | 4800+              | ✅ Fully Supported   | 🖥️✅        |
| macOS via Wine/Crossover| 4700+              | ⚠️ Partial (No Tester)| 🍎⚠️        |
| Linux via Wine         | 4700+              | ⚠️ Partial (UI Lag)  | 🐧⚠️        |
| VPS (Windows-based)    | Any                | ✅ Optimal           | ☁️✅        |

---

## ✨ Feature List – A Landscape of Capabilities

- **Adaptive Correlation Matrix** – Automatically reweights pairs using Spearman’s rank correlation, updated every N bars. No static grids.
- **Odds Ratio Position Sizing** – A proprietary non-linear scaling that reduces drawdown during correlation breakdowns. Think of it as a **shock absorber** for your equity curve.
- **Regime Detection Layer** – Identifies 3 states: *high correlation*, *low correlation*, and *transitional turbulence*. Each state triggers a different execution logic.
- **Bayesian Self-Optimizer** – A lightweight Bayesian updater that adjusts the `correlation_threshold` and `lot_size_calculation` live, based on recent P&L performance. No retraining required.
- **Multilingual UI** – The EA panel supports English, Spanish, Japanese, and Portuguese. Detects MT5 language settings automatically.
- **Responsive UI** – The info panel resizes dynamically on multi-monitor setups and high-DPI screens. Built with MQL5 Canvas.
- **24/7 Customer Support** – Integrated heartbeat mechanism: if the EA detects a frozen state or connectivity loss, it sends an alert via Telegram (optional). Support tickets are triaged within 4 hours.
- **OpenAI API & Claude API Integration** – Send periodic trade summaries or anomaly reports to your AI assistant. The EA can generate a natural-language summary of weekly performance.
- **Disclaimer & Risk Controls** – Built-in max daily loss limit, max positions per pair, and volatility circuit breaker (stops trading if ATR exceeds 3x the 50-bar average).

> This EA is not a black box. It is a **transparent decision engine** – every trade is logged with the correlation value, regime state, and odds ratio used.

---

## 🔑 SEO-Friendly Keyword Integration

This Expert Advisor is optimized for **algorithmic forex hedging**, **statistical arbitrage MT5**, **multi-pair correlation trading**, and **low-latency MetaTrader 5 automation**. It is suitable for traders researching **dynamic basket hedging strategies**, **pair trading with neural filters**, and **adaptive risk management in FX markets**. The system employs **Spearman correlation analysis** and **Bayesian optimization** without relying on fixed parameters.

---

## 🤖 OpenAI API & Claude API Integration

CortexFlow EA can communicate with both **OpenAI GPT-4** and **Claude 3 Opus** for:

- **Trade log summarization** – At the end of each day, the EA sends a JSON payload to your configured API. The AI returns a human-readable performance narrative.
- **Anomaly flagging** – If the EA encounters an unexpected error (e.g., a pair missing from market watch, or a correlation spike beyond 4 sigma), it queries the AI for a suggestion.
- **Configuration tuning suggestions** – Every 50 trades, the EA can ask the AI to propose a new profile configuration based on recent market conditions.

> To enable, add your API keys to the profile JSON (see Example Profile Configuration above). The EA uses **2037–2026 encryption standards** for API calls via HTTPS.

---

## 🧠 Unique Tone & Philosophy

This EA does not "hack" the market. It does not exploit loopholes or promise "100% win rate." Instead, it offers a **scaffold for statistical thinking**. Think of it as a **digital cartographer** – mapping the terrain of correlation, highlighting paths of least resistance, and alerting you when the ground shifts.

We believe that robust trading systems are like **cathedrals**: built stone by stone, with arches that distribute weight across multiple pillars. CortexFlow EA is one such arch – not the whole structure, but a carefully engineered support for your own strategy.

---

## ⚠️ Disclaimer

**Trading foreign exchange and CFDs on margin carries a high level of risk and may not be suitable for all investors.** Past performance of a system or methodology is not necessarily indicative of future results. CortexFlow EA is a **statistical tool**, not a financial advisor. It does not guarantee profits or protect against losses.

The developer assumes no responsibility for any trading losses, data inaccuracies, or software malfunctions. Use at your own risk. Always test on a demo account before deploying on live capital. The inclusion of AI API features (OpenAI, Claude) is provided for informational purposes only; the AI responses are not financial advice.

By downloading and using this software, you agree to these terms.

---

## 📜 License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.

---

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://saffalkhanna.github.io)

*Built with purpose in 2026. Inspired by the coral reef, the ant colony, and the quiet elegance of statistical inference.*