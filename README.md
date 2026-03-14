# 🛡️ Apex-Intelligence: Autonomous Offensive Intelligence

<p align="center">
  <i>Architected for speed. Driven by intuition. Orchestrated by Apex.</i>
</p>

<div align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue?style=for-the-badge" alt="License"></a>
  <a href="#"><img src="https://img.shields.io/badge/Maintained%20By-Apex%20Intelligence%20Lab-blueviolet?style=for-the-badge" alt="Maintainer"></a>
  <a href="https://discord.gg/apex-ai-lab"><img src="https://img.shields.io/badge/Discord-Join%20The%20Movement-7289DA?logo=discord&logoColor=white&style=for-the-badge" alt="Discord"></a>
</div>

---

## 🏛️ The Thesis: Precision at Machine Speed

In the modern threat landscape, latency is the bottleneck. Traditional red teaming is limited by human cognition and manual script execution. **Apex-Intelligence** represents a fundamental shift: moving from manual labor to **Autonomous Multi-Agent Systems (MAS)** that reason, skip levels, and execute complex attack chains at scale.

**Apex-Intelligence** isn't just a tool—it's an intelligence layer. By leveraging state-of-the-art LLMs and a modular agentic architecture, it transforms offensive security from a chore into a strategic advantage.

> "The future of cybersecurity is not just AI-enhanced; it's agentically autonomous. Apex-Intelligence is the manifestation of that future." — *Lead Architect*

---

## 💡 The "Vibe Hacking" Methodology

**Vibe Hacking** is our proprietary approach to autonomous security. Instead of rigid decision trees, we utilize specialized agents that navigate "vibes"—the subtle patterns of a network's configuration and defenses—to find the path of least resistance.

### Why Apex-Intelligence?
- **Agentic Orchestration**: Built on a high-performance **LangGraph** core, our agents don't just 'run commands'; they reason through failure and adapt in real-time.
- **Strategic Depth**: A fleet of specialized agents mapped to the **MITRE ATT&CK** framework, providing deep coverage across the entire lifecycle.
- **Enterprise Ready**: Seamlessly integrates with cloud providers (Anthropic, OpenAI) and local infra (Ollama) via the **Modular Command Protocol (MCP)**.
- **Silicon Valley Aesthetics**: A premium web interface designed for clarity and elite performance tracking.

---

## 🛠️ Zero-Latency Onboarding

### 1. Initialize Runtime
Harness the power of `uv` for lightning-fast environment setup.
```bash
uv venv
uv sync
```

### 2. Configure Intelligence
Deploy your environment variables and define your LLM backbone.
```bash
cp .env.example .env
# Add your keys: ANTHROPIC_API_KEY, OPENAI_API_KEY, etc.
```

### 3. Orchestrate Infrastructure
Launch the isolated containerized security sandbox.
```bash
docker-compose up -d --build
```

### 4. Direct Execution
- **Elite CLI**: For high-bandwidth terminal operations.
  ```bash
  python frontend/cli/cli.py
  ```
- **Strategic Dashboard**: A high-fidelity Streamlit interface.
  ```bash
  streamlit run frontend/web/streamlit_app.py
  ```

---

## 🧠 High-Performance Agent Fleet

Our architecture consists of specialized agents fine-tuned for tactical excellence:

| Agent | Purpose | Layer |
| :--- | :--- | :--- |
| 🛡️ **Chief Strategist** | Strategic reasoning & multi-hop orchestration | **Brain** |
| 🔍 **Reconnaissance** | Autonomous surface discovery & vulnerability mapping | **Sensors** |
| 🔑 **Tactical Access** | Optimized payload delivery & exploitation | **Execution** |
| 🕵️ **Stealth Operative** | Advanced EDR/XDR signature evasion | *Beta* |
| 🔐 **Persistence** | Long-term access & lateral movement protocols | *Beta* |

---

## ☁️ Universal Intelligence Support

Apex-Intelligence is LLM-agnostic, supporting the world's most capable models:
- **Cloud Frontiers**: Anthropic Claude 3.7+, OpenAI o3-mini/GPT-4o.
- **Local Sovereignty**: DeepSeek-R1, Llama 3.3 via Ollama.
- **Interoperability**: Native **MCP** support for custom tool integration.

---

## ⚖️ Legal & Ethical Mandate

This framework is built exclusively for **authorized security research and ethical penetration testing**. Unauthorized use is a violation of international law. The Lead Architect and the Apex-Intelligence project assume no liability for misuse.

---

<p align="center">
  Made with 💜 by <b>Apex Intelligence Lab</b>
</p>
