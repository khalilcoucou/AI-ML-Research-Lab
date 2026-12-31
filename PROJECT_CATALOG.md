# Project Catalogue

This is the first-pass inventory of selected repositories from the GitHub account. **README reviewed** means only the repository's README and stated scope were checked; it does not mean the implementation, security, model quality, or claims have been independently validated.

| Project in account | Repository | Category | Main technology | Methods / capabilities stated in README | Status | Notes |
|---|---|---|---|---|---|---|
| AlphaCode Agent | [khalilcoucou/alphacode-agent](https://github.com/khalilcoucou/alphacode-agent) | Artificial-Intelligence / Multi-Agent-Systems | Rust; LLM integrations | Coding agent, tool use, multi-agent orchestration, local and hosted model providers | README reviewed | Agent/tooling platform, not a standalone ML algorithm. Upstream link in README: [dragonked2/alphacode](https://github.com/dragonked2/alphacode). |
| Paperclip Company AI Agents | [khalilcoucou/paperclip-company-ai-agents](https://github.com/khalilcoucou/paperclip-company-ai-agents) | Artificial-Intelligence / Multi-Agent-Systems | Node.js; React | Agent orchestration, task assignment, budgets, governance, multi-agent coordination | README reviewed | Orchestration and management platform; not a model-training library. Upstream: [paperclipai/paperclip](https://github.com/paperclipai/paperclip). |
| OpenHands | [khalilcoucou/OpenHands](https://github.com/khalilcoucou/OpenHands) | Artificial-Intelligence / Multi-Agent-Systems | Agent Canvas; multiple agent backends | Coding agents, task automation, local/remote/cloud backends | README reviewed | Agent execution environment; inspect permissions and isolation before any use. |
| Langflow | [khalilcoucou/langflow](https://github.com/khalilcoucou/langflow) | Artificial-Intelligence / Multi-Agent-Systems | Python | Visual AI workflow builder, LLM and vector database integrations, retrieval, API/MCP deployment | README reviewed | Workflow/orchestration platform. Upstream: [langflow-ai/langflow](https://github.com/langflow-ai/langflow). |
| Ruflo Agents Team Top | [khalilcoucou/ruflo-Agents-Team-Top](https://github.com/khalilcoucou/ruflo-Agents-Team-Top) | Artificial-Intelligence / Multi-Agent-Systems | TypeScript / Node.js | Agent harness, swarm orchestration, agents, skills, hooks, MCP | README reviewed | Agent framework, not evidence that its agents are ML models. Upstream: [ruvnet/ruflo](https://github.com/ruvnet/ruflo). |
| AgentVerse OS | [khalilcoucou/AgentVerse-OS](https://github.com/khalilcoucou/AgentVerse-OS) | Artificial-Intelligence / Multi-Agent-Systems | Rust; Svelte | Self-hosted workspace and multiple coding-agent engines | README reviewed | README describes alpha status and a single-user test setup; treat as experimental. |
| Ollama | [khalilcoucou/ollama-run-ai-local](https://github.com/khalilcoucou/ollama-run-ai-local) | Artificial-Intelligence / Other-Projects | Local model runtime; Python and JavaScript libraries | Local inference for open-weight language models; REST API and agent integrations | README reviewed | Model runtime, not a training algorithm. Upstream: [ollama/ollama](https://github.com/ollama/ollama). |
| Atomic Chat AI | [khalilcoucou/Atomic-Chat-AI](https://github.com/khalilcoucou/Atomic-Chat-AI) | Artificial-Intelligence / Other-Projects | Tauri; Node.js | Local AI chat and inference for open-weight LLMs | README reviewed | Application/runtime rather than a new ML method. Upstream: [AtomicBot-ai/Atomic-Chat](https://github.com/AtomicBot-ai/Atomic-Chat). |
| Microsoft Qlib | [khalilcoucou/qlib](https://github.com/khalilcoucou/qlib) | Trading-Research / Time-Series | Python | LightGBM, XGBoost, CatBoost, MLP, LSTM, GRU, Transformer, TCN, TFT, meta-learning, RL framework | README + benchmark docs reviewed | Detailed review: [Analyses/QLIB_SOURCE_REVIEW.md](Analyses/QLIB_SOURCE_REVIEW.md). Benchmark figures are repository-reported, not independently reproduced. Upstream: [microsoft/qlib](https://github.com/microsoft/qlib). |
| GS Quant | [khalilcoucou/gs-quant](https://github.com/khalilcoucou/gs-quant) | Trading-Research / Statistical-Models | Python | Quantitative analytics, derivatives analysis, statistical packages, risk analytics | README reviewed | Categorised under Trading-Research / Research-Tools and Statistical-Models. README says API access requires institutional credentials. No specific ML model is established by the README. Upstream: [goldmansachs/gs-quant](https://github.com/goldmansachs/gs-quant). |
| Make Money with TensorFlow 2.0 | [khalilcoucou/Make_Money_with_Tensorflow_2.0-machine-learning](https://github.com/khalilcoucou/Make_Money_with_Tensorflow_2.0-machine-learning) | Machine-Learning / Deep-Learning | TensorFlow 2.0; Flask | Time-series forecasting, BERT sentiment, and deep RL are proposals in the README | README reviewed; incomplete prototype | Detailed review: [Analyses/TENSORFLOW_NEURALFUND_REVIEW.md](Analyses/TENSORFLOW_NEURALFUND_REVIEW.md). README marks all main integration/model tasks as TODO; implementation is not established. |

## First-pass findings

- **Agent orchestration, not ML research:** AlphaCode, Paperclip, OpenHands, Langflow, Ruflo, and AgentVerse primarily provide agent runtimes, workflow builders, or coordination.
- **Local inference infrastructure:** Ollama and Atomic Chat provide ways to run language models; they are not themselves new model architectures.
- **Potential ML research framework:** Qlib is the strongest candidate in this first batch for deeper study of time-series and ML research components.
- **Incomplete educational project:** The TensorFlow 2.0 repository describes proposed work, not a validated end-to-end system.
- **Quantitative analytics:** GS Quant is mainly a statistical/quantitative toolkit; its README does not establish a particular ML strategy.

## Not yet reviewed

Other repositories in the account, including API/bot projects, cybersecurity automation, and general-purpose utilities, have not yet been classified. Reviews of trading-related material are limited to static educational analysis and offline datasets; this catalogue does not support live account integration, automated trading, or wagering.

## Review checklist

- [x] Inspect README and identify the stated project purpose for the entries above.
- [ ] Confirm upstream repository, license, and fork relationship for every entry.
- [ ] Inspect source code to verify actual algorithms and dependencies.
- [ ] Check dataset provenance, preprocessing, and possible leakage where applicable.
- [ ] Run safe, reproducible offline tests and record limitations.


## Detailed reviews

- [Qlib model and framework review](Analyses/QLIB_SOURCE_REVIEW.md)
- [TensorFlow NeuralFund project review](Analyses/TENSORFLOW_NEURALFUND_REVIEW.md)
