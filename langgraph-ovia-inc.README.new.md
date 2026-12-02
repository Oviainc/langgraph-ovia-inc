![Ovia Inc — LangGraph: low-level orchestration framework for building resilient agents](.github/images/logo-light.svg)

## Ovia Inc LangGraph fork

This repository is a fork of [langchain-ai/langgraph](https://github.com/langchain-ai/langgraph), held in the Ovia Inc collection for evaluation. Modifications by Ovia Inc: this header (Ovia section, story, and reference note), first added in short form on November 10, 2026 and expanded to the full standard on December 2, 2026. Upstream code and content are otherwise unchanged from the fork point, except where a later commit says so. All credit for the project belongs to the upstream authors and contributors; the licence is MIT, as recorded in the upstream repository.

### What this is

LangGraph is a low-level orchestration framework for building long-running, stateful agents. It models an agent as a graph of steps, with durable execution that resumes from where a run left off, human-in-the-loop points where a person can inspect and modify state, and memory in both working and persistent forms. It is built by the LangChain team and can be used with or without the LangChain framework, which sits beside it in this collection.

### Story

Most agent frameworks hide the control flow; LangGraph exposes it as a graph a team can inspect, interrupt, and resume. That explicitness is what production agent work eventually demands, and it is the orchestration reference the rest of the harness shelf gets measured against. We forked langchain-ai/langgraph on November 10, 2026 so the shelf holds the reference itself: when a multi-step agent build needs state that survives failure, a pause for a person, or a path that can be read after the fact, this is the design the other frameworks are compared with, on the same evaluation workloads.

### What we evaluate

- Durable execution in practice: whether a long-running agent resumes from the exact point of failure, and what state discipline that asks of the builder.
- Human-in-the-loop as a control surface: inspecting and modifying agent state mid-run, and how that fits review and approval steps in managed operations.
- Memory shape: short-term working memory against long-term persistent memory, and where each belongs in a stateful build.
- Graph explicitness against the hidden-flow frameworks on the same shelf, on the same multi-step workloads, including the base LangChain framework held beside it.

### OVIA en français

OVIA est un studio et un laboratoire qui conçoit, construit et exploite des technologies pour tous, dans tous les domaines. LangGraph est un cadre d'orchestration de bas niveau pour construire des agents résilients et durables : le flux de contrôle y prend la forme d'un graphe que l'on peut inspecter, interrompre et reprendre, avec une exécution durable et des points d'intervention humaine. Nous l'évaluons comme la référence d'orchestration de l'étagère des harnais, sur les mêmes charges de travail que les autres cadres. Le crédit du projet revient aux auteurs en amont et la licence MIT est préservée.

### OVIA en español

OVIA es un estudio y un laboratorio que diseña, construye y opera tecnología para cualquier persona, en cualquier dominio. LangGraph es un marco de orquestación de bajo nivel para construir agentes resilientes y duraderos: el flujo de control toma la forma de un grafo que se puede inspeccionar, interrumpir y reanudar, con ejecución durable y puntos de intervención humana. Lo evaluamos como la referencia de orquestación del estante de arneses, con las mismas cargas de trabajo que los demás marcos. El crédito del proyecto corresponde a los autores originales y se conserva la licencia MIT.

### Modifications and sync

Ovia modifications are documentation only: this header, expanded on December 2, 2026 from the short fork note that stood here before. A sync was not applied in this pass; the exact ahead and behind count was not verified in this run, because the public compare endpoint returned a rate limit response on December 2, 2026, and a reviewed sync is the recommendation.

---

<div align="center">
  <a href="https://www.langchain.com/langgraph">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset=".github/images/logo-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset=".github/images/logo-light.svg">
      <img alt="LangGraph Logo" src=".github/images/logo-dark.svg" width="50%">
    </picture>
  </a>
</div>

<div align="center">
  <h3>Low-level orchestration framework for building stateful agents.</h3>
</div>

<div align="center">
  <a href="https://opensource.org/licenses/MIT" target="_blank"><img src="https://img.shields.io/pypi/l/langgraph" alt="PyPI - License"></a>
  <a href="https://pypistats.org/packages/langgraph" target="_blank"><img src="https://img.shields.io/pepy/dt/langgraph" alt="PyPI - Downloads"></a>
  <a href="https://pypi.org/project/langgraph/" target="_blank"><img src="https://img.shields.io/pypi/v/langgraph.svg?label=%20" alt="Version"></a>
  <a href="https://x.com/langchain_oss" target="_blank"><img src="https://img.shields.io/twitter/url/https/twitter.com/langchain_oss.svg?style=social&label=Follow%20%40LangChain" alt="Twitter / X"></a>
</div>

<br>

Trusted by companies shaping the future of agents – including Klarna, Replit, Elastic, and more – LangGraph is a low-level orchestration framework for building, managing, and deploying long-running, stateful agents.

```bash
pip install -U langgraph
```

> [!TIP]
> If you're looking to quickly build agents, check out **[Deep Agents](https://docs.langchain.com/oss/python/deepagents/overview)** — a higher-level package built on LangGraph for agents that can plan, use subagents, and leverage file systems for complex tasks.

For an equivalent JS/TS library, check out [LangGraph.js](https://github.com/langchain-ai/langgraphjs) and the [JS docs](https://docs.langchain.com/oss/javascript/langgraph/overview).

## Why use LangGraph?

LangGraph provides low-level supporting infrastructure for *any* long-running, stateful workflow or agent:

- **[Durable execution](https://docs.langchain.com/oss/python/langgraph/durable-execution)** — Build agents that persist through failures and can run for extended periods, automatically resuming from exactly where they left off.
- **[Human-in-the-loop](https://docs.langchain.com/oss/python/langgraph/interrupts)** — Seamlessly incorporate human oversight by inspecting and modifying agent state at any point during execution.
- **[Comprehensive memory](https://docs.langchain.com/oss/python/langgraph/memory)** — Create truly stateful agents with both short-term working memory for ongoing reasoning and long-term persistent memory across sessions.
- **[Debugging with LangSmith](https://www.langchain.com/langsmith)** — Gain deep visibility into complex agent behavior with visualization tools that trace execution paths, capture state transitions, and provide detailed runtime metrics.
- **[Production-ready deployment](https://docs.langchain.com/langsmith/deployments)** — Deploy sophisticated agent systems confidently with scalable infrastructure designed to handle the unique challenges of stateful, long-running workflows.

> [!TIP]
> For developing, debugging, and deploying AI agents and LLM applications, see [LangSmith](https://docs.langchain.com/langsmith/home).

## LangGraph ecosystem

While LangGraph can be used standalone, it also integrates seamlessly with any LangChain product, giving developers a full suite of tools for building agents.

To improve your LLM application development, pair LangGraph with:

- [Deep Agents](https://docs.langchain.com/oss/python/deepagents/overview) – Build agents that can plan, use subagents, and leverage file systems for complex tasks.
- [LangChain](https://docs.langchain.com/oss/python/langchain/overview) – Provides integrations and composable components to streamline LLM application development.
- [LangSmith](https://www.langchain.com/langsmith) – Helpful for agent evals and observability. Debug poor-performing LLM app runs, evaluate agent trajectories, gain visibility in production, and improve performance over time.
- [LangSmith Deployment](https://docs.langchain.com/langsmith/deployments) – Deploy and scale agents effortlessly with a purpose-built deployment platform for long-running, stateful workflows. Discover, reuse, configure, and share agents across teams – and iterate quickly with visual prototyping in [LangSmith Studio](https://docs.langchain.com/langsmith/studio).

---

## Documentation

- [docs.langchain.com](https://docs.langchain.com/oss/python/langgraph/overview) – Comprehensive documentation, including conceptual overviews and guides
- [reference.langchain.com/python/langgraph](https://reference.langchain.com/python/langgraph) – API reference docs for LangGraph packages
- [LangGraph Quickstart](https://docs.langchain.com/oss/python/langgraph/quickstart) – Get started building with LangGraph
- [Chat LangChain](https://chat.langchain.com/) – Chat with the LangChain documentation and get answers to your questions

**Discussions**: Visit the [LangChain Forum](https://forum.langchain.com) to connect with the community and share all of your technical questions, ideas, and feedback.

## Additional resources

- **[Guides](https://docs.langchain.com/oss/python/learn)** – Quick, actionable code snippets for topics such as streaming, adding memory & persistence, and design patterns (e.g. branching, subgraphs, etc.).
- **[LangChain Academy](https://academy.langchain.com/courses/intro-to-langgraph)** – Learn the basics of LangGraph in our free, structured course.
- **[Case studies](https://www.langchain.com/built-with-langgraph)** – Hear how industry leaders use LangGraph to ship AI applications at scale.
- [Contributing Guide](https://docs.langchain.com/oss/python/contributing/overview) – Learn how to contribute to LangChain projects and find good first issues.
- [Code of Conduct](https://github.com/langchain-ai/langchain/?tab=coc-ov-file) – Our community guidelines and standards for participation.

---

## Acknowledgements

LangGraph is inspired by [Pregel](https://research.google/pubs/pub37252/) and [Apache Beam](https://beam.apache.org/). The public interface draws inspiration from [NetworkX](https://networkx.org/documentation/latest/). LangGraph is built by LangChain Inc, the creators of LangChain, but can be used without LangChain.
