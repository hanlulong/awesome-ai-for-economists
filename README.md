# Awesome AI for Economists [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://makeapullrequest.com)
[![Last Commit](https://img.shields.io/github/last-commit/hanlulong/awesome-ai-for-economists)](https://github.com/hanlulong/awesome-ai-for-economists/commits/main)

A curated list of AI tools, agent skills, libraries, and resources for economics research, teaching, and policy analysis.

> **Scope:** AI tools and resources with specific value for economists, plus research on the economics of AI. General-purpose AI assistants, coding agents, and agent frameworks are in the Appendix.

> **Start here:** Pick the line closest to you.
>
> - New to AI tools: start with the [guides to using AI in research][go-guides], pick an assistant in the [Appendix][go-appendix], then connect it through [Coding Tools][go-coding].
> - Working in Stata, R, or Overleaf: see [Coding Tools][go-coding], [Agent Skills][go-skills], [Causal Inference and Econometrics][go-causal], and [Academic Writing and LaTeX][go-writing].
> - Policy or central bank work: see [MCP Servers][go-mcp] for official statistics, [Forecasting][go-forecasting], [Text as Data][go-text] for policy communication, and [Policy and Evidence Synthesis][go-policy]. For confidential data, Ollama in the [Appendix][go-appendix] can run models locally; check your data-use rules first.
> - Studying the economics of AI: see [AI Adoption and Exposure Trackers][go-trackers], [Benchmarks][go-benchmarks], and [Key Papers][go-papers].
>
> [go-guides]: #guides-to-using-ai-in-research
> [go-appendix]: #appendix-general-purpose-ai
> [go-coding]: #coding-tools-for-economists
> [go-skills]: #agent-skills-for-economists
> [go-causal]: #causal-inference-and-econometrics
> [go-writing]: #academic-writing-and-latex
> [go-mcp]: #mcp-servers-for-economic-data
> [go-forecasting]: #forecasting-and-nowcasting
> [go-text]: #nlp-and-text-as-data
> [go-policy]: #policy-and-evidence-synthesis
> [go-trackers]: #ai-adoption-and-exposure-trackers
> [go-benchmarks]: #benchmarks-and-evaluation
> [go-papers]: #economics-of-ai

<!-- Highlights repeats the team's own entries on purpose. Its reference-style links are not counted by awesome-lint's double-link check, which stays strict for every inline link below. -->
> **Highlights:** Projects from the [OpenEcon](https://openecon.ai/) team, which maintains this list. Entries in **bold** below are the team's own.
>
> - [**AI-research-setup**][ai-research-setup] - Step-by-step guide to setting up Claude Code and Codex for economics research on macOS and Windows. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/AI-research-setup?style=flat-square)
> - [**OpenEcon Data**][openecon-data] - MCP server and web app for plain-English queries over 330,000+ indicators from FRED, World Bank, IMF, Eurostat, and more. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/openecon-data?style=flat-square)
> - [**Stata-MCP**][stata-mcp] - Runs Stata from VS Code, Cursor (now Grok Build), Claude Code, Codex, and Copilot with live output, data, and graphs. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/stata-mcp?style=flat-square)
> - [**Econ Writing Skill**][econ-writing-skill] - Economics paper-writing skill synthesizing 50+ guides by Cochrane, McCloskey, Shapiro, Head, and others. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/econ-writing-skill?style=flat-square)
> - [**Econ Paper Review Skill**][econ-paper-review-skill] - Writes referee reports on economics papers with verified comments, editing notes, and a step-by-step revision plan; free for non-commercial use. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/econ-paper-review-skill?style=flat-square)
> - [**Econ Slides Skill**][econ-slides-skill] - Turns a paper into a Beamer talk with a timed speaker script, including job-market and discussant decks. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/econ-slides-skill?style=flat-square)
> - [**overleaf-sync-now**][overleaf-sync-now] - Agent skill and CLI that pull recent Overleaf web edits into a Dropbox-synced copy before AI agents edit it. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/overleaf-sync-now?style=flat-square)
> - [**Econ Auto Research**][econ-auto-research] - Vision-stage plan (no code yet) for an economist-directed AI pipeline from research question to working paper, with adversarial self-refereeing. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/econ-auto-research?style=flat-square)
>
> [ai-research-setup]: https://github.com/hanlulong/AI-research-setup
> [openecon-data]: https://github.com/hanlulong/openecon-data
> [stata-mcp]: https://github.com/hanlulong/stata-mcp
> [econ-writing-skill]: https://github.com/hanlulong/econ-writing-skill
> [econ-paper-review-skill]: https://github.com/hanlulong/econ-paper-review-skill
> [econ-slides-skill]: https://github.com/hanlulong/econ-slides-skill
> [overleaf-sync-now]: https://github.com/hanlulong/overleaf-sync-now
> [econ-auto-research]: https://github.com/hanlulong/econ-auto-research

## Contents

- [MCP Servers for Economic Data](#mcp-servers-for-economic-data)
- [Agent Skills for Economists](#agent-skills-for-economists)
- [Coding Tools for Economists](#coding-tools-for-economists)
- [Autonomous Research Agents](#autonomous-research-agents)
- [Causal Inference and Econometrics](#causal-inference-and-econometrics)
  - [Core Libraries](#core-libraries)
  - [Difference-in-Differences and Synthetic Control](#difference-in-differences-and-synthetic-control)
  - [Inference with AI-Generated Data](#inference-with-ai-generated-data)
  - [LLM and Foundation-Model Causal Tools](#llm-and-foundation-model-causal-tools)
- [Simulation, Forecasting and Macro Modeling](#simulation-forecasting-and-macro-modeling)
  - [Agent-Based Models and LLM Simulation](#agent-based-models-and-llm-simulation)
  - [Forecasting and Nowcasting](#forecasting-and-nowcasting)
  - [Time-Series Foundation Models](#time-series-foundation-models)
  - [Game Theory and Mechanism Design](#game-theory-and-mechanism-design)
  - [DSGE and Structural Models](#dsge-and-structural-models)
- [Literature Review and Research Discovery](#literature-review-and-research-discovery)
  - [Paper Search and Literature Reports](#paper-search-and-literature-reports)
  - [Citation Maps](#citation-maps)
  - [Systematic Reviews and Meta-Analysis](#systematic-reviews-and-meta-analysis)
  - [Reading and Zotero Tools](#reading-and-zotero-tools)
- [Economic Data and Analysis](#economic-data-and-analysis)
  - [AI Data Analysis Platforms](#ai-data-analysis-platforms)
  - [Economic Data Sources](#economic-data-sources)
- [Academic Writing and LaTeX](#academic-writing-and-latex)
- [Document Processing and OCR](#document-processing-and-ocr)
- [NLP and Text as Data](#nlp-and-text-as-data)
- [Policy, Labor and Alternative Data](#policy-labor-and-alternative-data)
  - [Policy and Evidence Synthesis](#policy-and-evidence-synthesis)
  - [Labor Market Data](#labor-market-data)
  - [Spatial, Satellite and Alternative Data](#spatial-satellite-and-alternative-data)
- [Finance-Specific AI](#finance-specific-ai)
- [Data Collection Tools](#data-collection-tools)
  - [Web Scraping](#web-scraping)
  - [Survey and Qualitative Research](#survey-and-qualitative-research)
  - [Synthetic Data](#synthetic-data)
- [AI Adoption and Exposure Trackers](#ai-adoption-and-exposure-trackers)
  - [Occupation and Industry Exposure Measures](#occupation-and-industry-exposure-measures)
  - [Adoption and Impact Trackers](#adoption-and-impact-trackers)
- [Benchmarks and Evaluation](#benchmarks-and-evaluation)
- [Papers and Books](#papers-and-books)
  - [Key Papers](#key-papers)
  - [Books](#books)
- [Courses, Conferences and Community](#courses-conferences-and-community)
  - [Guides to Using AI in Research](#guides-to-using-ai-in-research)
  - [Courses on Machine Learning and the Economics of AI](#courses-on-machine-learning-and-the-economics-of-ai)
  - [Conferences](#conferences)
  - [Community](#community)
- [Appendix: General-Purpose AI](#appendix-general-purpose-ai)
  - [Assistants and Coding Agents](#assistants-and-coding-agents)
  - [Agent Frameworks](#agent-frameworks)

## MCP Servers for Economic Data

[Model Context Protocol](https://modelcontextprotocol.io/) (MCP) servers let AI assistants query economic databases directly. Connect Claude, Cursor (now Grok Build), or other MCP-compatible tools to live data from FRED, World Bank, IMF, and more.

- [Data Commons MCP Server](https://docs.datacommons.org/mcp/) - Official hosted Data Commons server, used with a free API key, serving Census, World Bank, BLS, and WHO statistics. ![GitHub stars](https://img.shields.io/github/stars/datacommonsorg/mixer?style=flat-square)
- [ECB MCP Server](https://github.com/scka-de/ecb-mcp) - Community server for European Central Bank exchange rates, policy rates, yield curves, and euro-area monetary statistics; no key needed. ![GitHub stars](https://img.shields.io/github/stars/scka-de/ecb-mcp?style=flat-square)
- [Equibles MCP](https://github.com/daniel3303/Equibles) - Self-hosted, open-source server for SEC filings, XBRL financials, 13F holdings, insider trades, short interest, CFTC positioning, and federal contracts. ![GitHub stars](https://img.shields.io/github/stars/daniel3303/Equibles?style=flat-square)
- [Eurostat MCP Server](https://github.com/cyanheads/eurostat-mcp-server) - Community server, hosted or local, for Eurostat datasets, including Comext detailed trade, PRODCOM, and NUTS regional data. ![GitHub stars](https://img.shields.io/github/stars/cyanheads/eurostat-mcp-server?style=flat-square)
- [FRED MCP Connector](https://fred.stlouisfed.org/help/data/connecting-fred-to-ai-services/fred-mcp-connector) - St. Louis Fed's official connector letting AI assistants search, fetch, and chart FRED series; requires only a free account.
- [FRED MCP Server](https://github.com/stefanoamorelli/fred-mcp-server) - Community open-source FRED server run with your own free API key; a self-hostable alternative to the official connector. ![GitHub stars](https://img.shields.io/github/stars/stefanoamorelli/fred-mcp-server?style=flat-square)
- [Global Trade Alert MCP](https://globaltradealert.org/mcp) - Official server for trade-policy changes since 2008, including tariffs, subsidies, and export controls; academics can request a fee waiver.
- [IMF MCP Server](https://github.com/cyanheads/imf-mcp-server) - Community server, hosted or self-run, for IMF data including WEO projections, balance of payments, CPI, and exchange rates. ![GitHub stars](https://img.shields.io/github/stars/cyanheads/imf-mcp-server?style=flat-square)
- [Invokely](https://invokely.ai/docs) - Hosted server for official U.S., EU, UK, Canadian, and Australian statistics, down to U.S. counties and Spanish municipalities.
- [MoSPI eSankhyiki MCP](https://github.com/nso-india/esankhyiki-mcp) - Official Indian statistics ministry server for PLFS, CPI, national accounts, NSS surveys, and more. ![GitHub stars](https://img.shields.io/github/stars/nso-india/esankhyiki-mcp?style=flat-square)
- [OECD MCP Server](https://github.com/isakskogstad/OECD-MCP) - Community server that searches and queries the full live OECD catalog; build from source, because the npm package is outdated. ![GitHub stars](https://img.shields.io/github/stars/isakskogstad/OECD-MCP?style=flat-square)
- [**OpenEcon Data**](https://github.com/hanlulong/openecon-data) - MCP server and web app for plain-English queries over 330,000+ indicators from FRED, World Bank, IMF, Eurostat, and more. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/openecon-data?style=flat-square)
- [SEC EDGAR MCP](https://github.com/stefanoamorelli/sec-edgar-mcp) - Community server for U.S. SEC EDGAR filings, financial statements, and insider-trading data. ![GitHub stars](https://img.shields.io/github/stars/stefanoamorelli/sec-edgar-mcp?style=flat-square)
- [StatCite](https://statcite.com) - World Bank, IMF, and ECB statistics where every value carries a full citation, plus verification of claimed figures. ![GitHub stars](https://img.shields.io/github/stars/asokore/statcite?style=flat-square)
- [U.S. Census Bureau Data API MCP](https://github.com/uscensusbureau/us-census-bureau-data-api-mcp) - Official Census Bureau server, run locally in Docker with a free API key, for demographic, economic, and population statistics. ![GitHub stars](https://img.shields.io/github/stars/uscensusbureau/us-census-bureau-data-api-mcp?style=flat-square)
- [UN Comtrade MCP Server](https://github.com/cyanheads/un-comtrade-mcp-server) - Community server, hosted or local, for UN Comtrade trade statistics with country and HS commodity code lookup. ![GitHub stars](https://img.shields.io/github/stars/cyanheads/un-comtrade-mcp-server?style=flat-square)
- [World Bank Data360 MCP](https://github.com/worldbank/data360-mcp) - Official World Bank server with a public hosted endpoint (no key needed) for searching, fetching, and charting Data360 indicators. ![GitHub stars](https://img.shields.io/github/stars/worldbank/data360-mcp?style=flat-square)
- [World Bank MCP Server](https://github.com/cyanheads/worldbank-mcp-server) - Community server for World Bank Open Data indicators, lending projects, and poverty estimates at any poverty line. ![GitHub stars](https://img.shields.io/github/stars/cyanheads/worldbank-mcp-server?style=flat-square)

> **More national servers:** [data.gouv.fr MCP Server](https://github.com/datagouv/datagouv-mcp) (France, official open-data platform) | [EVDS-MCP](https://evds3.tcmb.gov.tr/igmevdsms-dis/documents/showDocument?docId=28) (Türkiye, official central bank server; free key) | [INE MCP](https://github.com/es-ine/mcp) (Spain, official statistics; runs locally) | [mcp-brasil](https://github.com/Mcp-Brasil/mcp-brasil) (Brazil, community server for IBGE, central bank, and fiscal data; in Portuguese) | [SingStat MCP](https://www.singstat.gov.sg/data-tools-services/singstat-mcp) (Singapore, official statistics; no key).
>
> Browse the [MCP Registry](https://registry.modelcontextprotocol.io/) to discover more servers.

## Agent Skills for Economists

[Agent Skills](https://agentskills.io/) are folders that an AI agent loads when a task needs them: a `SKILL.md` file of instructions, plus optional scripts and reference files. The open format works in Claude, Claude Code, OpenAI Codex, GitHub Copilot, Cursor (now Grok Build), and other agents.

- [AI Research Feedback](https://github.com/claesbackman/AI-research-feedback) - Claes Bäckman's (SAFE Frankfurt) skills for multi-agent referee reports plus pre-analysis-plan, grant, and replication-code reviews. ![GitHub stars](https://img.shields.io/github/stars/claesbackman/AI-research-feedback?style=flat-square)
- [Awesome Journal Skills](https://github.com/brycewang-stanford/Awesome-Journal-Skills) - Per-journal skill packs for AER, QJE, the AEJs, and hundreds of other venues, from topic choice to referee response. ![GitHub stars](https://img.shields.io/github/stars/brycewang-stanford/Awesome-Journal-Skills?style=flat-square)
- [awesome-econ-ai-stuff](https://github.com/meleantonio/awesome-econ-ai-stuff) - Antonio Mele's (LSE) SKILL.md collection for Stata, R, and Python econometrics, data fetching, LaTeX tables, literature review, and modeling. ![GitHub stars](https://img.shields.io/github/stars/meleantonio/awesome-econ-ai-stuff?style=flat-square)
- [Claude Code Academic Workflow](https://github.com/pedrohcgs/claude-code-my-workflow) - Pedro Sant'Anna's (Emory) ready-to-fork template with 60+ skills, multi-agent review, quality gates, and replication protocols. ![GitHub stars](https://img.shields.io/github/stars/pedrohcgs/claude-code-my-workflow?style=flat-square)
- [dynare-copilot](https://github.com/EconSolider/dynare-copilot) - Skill turning macro model ideas into validated Dynare .mod files, drawing on 149 Macroeconomic Model Data Base models. ![GitHub stars](https://img.shields.io/github/stars/EconSolider/dynare-copilot?style=flat-square)
- [**Econ Paper Review Skill**](https://github.com/hanlulong/econ-paper-review-skill) - Writes referee reports on economics papers with verified comments, editing notes, and a step-by-step revision plan; free for non-commercial use. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/econ-paper-review-skill?style=flat-square)
- [**Econ Slides Skill**](https://github.com/hanlulong/econ-slides-skill) - Turns a paper into a Beamer talk with a timed speaker script, including job-market and discussant decks. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/econ-slides-skill?style=flat-square)
- [**Econ Writing Skill**](https://github.com/hanlulong/econ-writing-skill) - Economics paper-writing skill synthesizing 50+ guides by Cochrane, McCloskey, Shapiro, Head, and others. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/econ-writing-skill?style=flat-square)
- [MaRCo@BIS](https://github.com/bis-med-it/marco-BIS) - BIS economists' skills and Python library for VAR, local-projection, and factor-model analysis, with step-by-step confirmation and paper-based examples; not maintained. ![GitHub stars](https://img.shields.io/github/stars/bis-med-it/marco-BIS?style=flat-square)
- [MixtapeTools](https://github.com/scunning1975/MixtapeTools) - Scott Cunningham's (Baylor) skills for independent code audits, cross-language replication, bibliography checks, and Beamer decks. ![GitHub stars](https://img.shields.io/github/stars/scunning1975/MixtapeTools?style=flat-square)
- [Stata Research Guard](https://github.com/Plokies-2/stata-research-guard/tree/main/plugins/stata-research-guard/skills/stata-replication-workflow) - Helps researchers write readable Stata do-files, consult official documentation, preserve model specifications, and verify results after edits. ![GitHub stars](https://img.shields.io/github/stars/Plokies-2/stata-research-guard?style=flat-square)
- [Stata Skill](https://github.com/dylantmoore/stata-skill) - Dylan Moore's (Hawaii) Stata reference skill covering econometrics, causal inference, Mata, and 20+ community packages such as reghdfe. ![GitHub stars](https://img.shields.io/github/stars/dylantmoore/stata-skill?style=flat-square)
- [World Bank Reproducibility Skill](https://github.com/worldbank/wb-reproducible-research-repository/tree/main/ai-skills/reproducibility-skill) - Official World Bank skill that audits and assembles replication packages, starting with a data-privacy check. ![GitHub stars](https://img.shields.io/github/stars/worldbank/wb-reproducible-research-repository?style=flat-square)

> **More skills:** [Academic Research Skills](https://github.com/Imbad0202/academic-research-skills) (research-to-publication pipeline, CC BY-NC) | [Anthropic Skills](https://github.com/anthropics/skills) (Word, Excel, PowerPoint, PDF) | [Our World in Data Skill](https://github.com/owid/skills) (cross-country charts, data, and source citations) | [Posit Skills](https://github.com/posit-dev/skills) (Quarto, Shiny, R package development) | [Scientific Agent Skills](https://github.com/K-Dense-AI/scientific-agent-skills) (statistics, FRED and World Bank lookups). Browse [skills.sh](https://skills.sh/) for more. Skills can run code on your computer, so read a third-party skill's `SKILL.md` and scripts before installing it.

## Coding Tools for Economists

_AI assistants, agent connectors, LLM packages, and setup guides for Stata, R, MATLAB, Python, and notebooks. General-purpose coding agents are in the Appendix._

- [**AI-research-setup**](https://github.com/hanlulong/AI-research-setup) - Step-by-step guide to setting up Claude Code and Codex for economics research on macOS and Windows. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/AI-research-setup?style=flat-square)
- [chatlas](https://posit-dev.github.io/chatlas/) - Posit's Python interface for LLMs with streaming, tool calling, and structured output. ![GitHub stars](https://img.shields.io/github/stars/posit-dev/chatlas?style=flat-square)
- [ellmer](https://ellmer.tidyverse.org) - Tidyverse R package for calling LLM APIs with tool calling and structured data extraction. ![GitHub stars](https://img.shields.io/github/stars/tidyverse/ellmer?style=flat-square)
- [Jupyter AI](https://github.com/jupyterlab/jupyter-ai) - Official JupyterLab extension bringing Claude, Codex, Gemini, and other agents into notebooks through a chat panel. ![GitHub stars](https://img.shields.io/github/stars/jupyterlab/jupyter-ai?style=flat-square)
- [Jupyter MCP Server](https://github.com/datalayer/jupyter-mcp-server) - MCP server letting AI agents edit and run live notebooks on local Jupyter, JupyterHub, or Datalayer's hosted service. ![GitHub stars](https://img.shields.io/github/stars/datalayer/jupyter-mcp-server?style=flat-square)
- [marimo](https://github.com/marimo-team/marimo) - Reactive Python notebook stored as .py files, with an AI assistant and a skill letting coding agents edit running notebooks. ![GitHub stars](https://img.shields.io/github/stars/marimo-team/marimo?style=flat-square)
- [MATLAB MCP Server](https://github.com/matlab/matlab-mcp-server) - Official MathWorks server letting Claude Code, Codex, and Copilot run, lint, and test code in your local MATLAB. ![GitHub stars](https://img.shields.io/github/stars/matlab/matlab-mcp-server?style=flat-square)
- [MCP-for-Stata](https://github.com/SepineTam/mcp-for-stata) - MCP server and CLI, with bundled Stata skills, letting Claude Code, Codex, and other agents run local Stata. ![GitHub stars](https://img.shields.io/github/stars/SepineTam/mcp-for-stata?style=flat-square)
- [mcptools](https://github.com/posit-dev/mcptools) - Posit's R package letting Claude Code, Copilot, and other MCP clients call R functions you expose, optionally in live sessions. ![GitHub stars](https://img.shields.io/github/stars/posit-dev/mcptools?style=flat-square)
- [Posit Assistant](https://assistant.posit.co/) - Posit's data-analysis agent for RStudio, Positron, and the terminal, working in live R and Python sessions with major model providers.
- [Positron](https://positron.posit.co/) - Free Posit data science IDE for R and Python, with the Posit Assistant agent built in. ![GitHub stars](https://img.shields.io/github/stars/posit-dev/positron?style=flat-square)
- [**Stata-MCP**](https://github.com/hanlulong/stata-mcp) - Runs Stata from VS Code, Cursor (now Grok Build), Claude Code, Codex, and Copilot with live output, data, and graphs. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/stata-mcp?style=flat-square)

## Autonomous Research Agents

_Systems that turn a research question into a cited report, an analysis, or a draft paper._

- [DeerFlow](https://github.com/bytedance/deer-flow) - ByteDance's open-source agent harness for long research and coding tasks, with subagents, memory, and sandboxed code execution. ![GitHub stars](https://img.shields.io/github/stars/bytedance/deer-flow?style=flat-square)
- [**Econ Auto Research**](https://github.com/hanlulong/econ-auto-research) - Vision-stage plan (no code yet) for an economist-directed AI pipeline from research question to working paper, with adversarial self-refereeing. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/econ-auto-research?style=flat-square)
- [GPT Researcher](https://github.com/assafelovic/gpt-researcher) - Autonomous deep research agent producing cited reports from web sources. ![GitHub stars](https://img.shields.io/github/stars/assafelovic/gpt-researcher?style=flat-square)
- [Project APE](https://ape.socialcatalystlab.org) - University of Zurich experiment with 1,000 AI-written policy-evaluation papers and a benchmark of AI verifiers that check papers for errors. ![GitHub stars](https://img.shields.io/github/stars/SocialCatalystLab/ape-papers?style=flat-square)
- [The AI Scientist](https://github.com/SakanaAI/AI-Scientist) - Sakana AI system that generates ML research ideas, runs experiments, and writes and reviews LaTeX papers (Nature 2026; template-free [v2](https://github.com/SakanaAI/AI-Scientist-v2)). ![GitHub stars](https://img.shields.io/github/stars/SakanaAI/AI-Scientist?style=flat-square)

## Causal Inference and Econometrics

### Core Libraries

- [awesome-causal-inference](https://github.com/matteocourthoud/awesome-causal-inference) - Curated list of causal inference resources, courses, and tools. ![GitHub stars](https://img.shields.io/github/stars/matteocourthoud/awesome-causal-inference?style=flat-square)
- [causal-learn](https://github.com/py-why/causal-learn) - Python library for causal discovery, inferring causal graphs from observational data with methods such as PC, FCI, and GES. ![GitHub stars](https://img.shields.io/github/stars/py-why/causal-learn?style=flat-square)
- [CausalMatch](https://github.com/bytedance/CausalMatch) - ByteDance's Python package for propensity score matching and coarsened exact matching, with machine-learning propensity models. ![GitHub stars](https://img.shields.io/github/stars/bytedance/CausalMatch?style=flat-square)
- [CausalML](https://github.com/uber/causalml) - Uber's Python package using machine learning for uplift modeling and conditional average treatment effects from experimental or observational data. ![GitHub stars](https://img.shields.io/github/stars/uber/causalml?style=flat-square)
- [CausalPy](https://github.com/pymc-labs/CausalPy) - Bayesian causal inference for quasi-experiments (DiD, synthetic control, RDD) powered by PyMC, with bundled agent skills. ![GitHub stars](https://img.shields.io/github/stars/pymc-labs/CausalPy?style=flat-square)
- [ddml](https://github.com/aahrens1/ddml) - Double/debiased ML with stacked learners for Stata (Ahrens, Hansen, Schaffer, Wiemann), with a sister [R package](https://thomaswiemann.com/ddml/). ![GitHub stars](https://img.shields.io/github/stars/aahrens1/ddml?style=flat-square)
- [DoubleML](https://docs.doubleml.org/) - Double/debiased ML (Chernozhukov et al., 2018) in Python and R; the Python package adds DiD, RDD, and panel fixed-effects models. ![GitHub stars](https://img.shields.io/github/stars/DoubleML/doubleml-for-py?style=flat-square)
- [DoWhy](https://github.com/py-why/dowhy) - PyWhy's Python library that makes causal assumptions explicit, identifies and estimates effects, and tests the estimates with refutation checks. ![GitHub stars](https://img.shields.io/github/stars/py-why/dowhy?style=flat-square)
- [EconML](https://github.com/py-why/EconML) - Microsoft/PyWhy Python library for heterogeneous treatment effects via Double ML and causal forests. ![GitHub stars](https://img.shields.io/github/stars/py-why/EconML?style=flat-square)
- [fixest](https://lrberge.github.io/fixest/) - Laurent Bergé's R package for OLS, IV, and nonlinear models with multiple fixed effects, whose syntax pyfixest follows. ![GitHub stars](https://img.shields.io/github/stars/lrberge/fixest?style=flat-square)
- [grf](https://github.com/grf-labs/grf) - R package for generalized random forests, used for heterogeneous treatment effects (Athey, Tibshirani, Wager). ![GitHub stars](https://img.shields.io/github/stars/grf-labs/grf?style=flat-square)
- [marginaleffects](https://github.com/vincentarelbundock/marginaleffects) - Predictions, slopes, marginal means, and contrasts for 100+ model classes in R and Python, with an official agent skill. ![GitHub stars](https://img.shields.io/github/stars/vincentarelbundock/marginaleffects?style=flat-square)
- [policytree](https://github.com/grf-labs/policytree) - R package for learning shallow-tree treatment-assignment rules via doubly robust empirical welfare maximization (Athey and Wager). ![GitHub stars](https://img.shields.io/github/stars/grf-labs/policytree?style=flat-square)
- [pyfixest](https://github.com/py-econometrics/pyfixest) - Fast high-dimensional fixed-effects regression in Python with IV, Poisson, and modern difference-in-differences estimators, plus a bundled agent skill. ![GitHub stars](https://img.shields.io/github/stars/py-econometrics/pyfixest?style=flat-square)
- [rdrobust](https://github.com/rdpackages/rdrobust) - Regression discontinuity estimation, bandwidth selection, and plots with robust bias-corrected inference, in R, Python, and Stata. ![GitHub stars](https://img.shields.io/github/stars/rdpackages/rdrobust?style=flat-square)
- [StatsPAI](https://github.com/brycewang-stanford/StatsPAI) - Python econometrics library with MCP server, agent skill, and study protocols that record estimates; validation against R/Stata varies by function. ![GitHub stars](https://img.shields.io/github/stars/brycewang-stanford/StatsPAI?style=flat-square)
- [xtdml](https://github.com/POLSEAN/xtdml) - R package for double machine learning in static panel models with fixed effects (Clarke and Polselli, Econometrics Journal, 2026). ![GitHub stars](https://img.shields.io/github/stars/POLSEAN/xtdml?style=flat-square)

### Difference-in-Differences and Synthetic Control

- [CausalImpact](https://google.github.io/CausalImpact/) - Google's R package for Bayesian structural time-series estimates of an intervention's effect on a time series. ![GitHub stars](https://img.shields.io/github/stars/google/CausalImpact?style=flat-square)
- [CImpact](https://github.com/Sanofi-Public/CImpact) - Sanofi's Python library for causal impact analysis of time series using TensorFlow Probability, Prophet, or Pyro models (academic, non-commercial license). ![GitHub stars](https://img.shields.io/github/stars/Sanofi-Public/CImpact?style=flat-square)
- [contdid](https://github.com/bcallaway11/contdid) - R package for difference-in-differences with continuous treatments and staggered adoption, by Callaway, Goodman-Bacon, and Sant'Anna. ![GitHub stars](https://img.shields.io/github/stars/bcallaway11/contdid?style=flat-square)
- [did](https://bcallaway11.github.io/did/) - Callaway and Sant'Anna's R package for staggered difference-in-differences with multiple periods. ![GitHub stars](https://img.shields.io/github/stars/bcallaway11/did?style=flat-square)
- [did_multiplegt_dyn](https://github.com/Credible-Answers/did_multiplegt_dyn) - De Chaisemartin and D'Haultfœuille's Stata and R event-study DiD estimators for staggered first-switch designs, including non-binary or repeatedly changing treatments. ![GitHub stars](https://img.shields.io/github/stars/Credible-Answers/did_multiplegt_dyn?style=flat-square)
- [diff-diff](https://github.com/igerber/diff-diff) - Python DiD library with Callaway-Sant'Anna, imputation, synthetic DiD, continuous treatment, and Honest DiD, benchmarked against R. ![GitHub stars](https://img.shields.io/github/stars/igerber/diff-diff?style=flat-square)
- [differences](https://github.com/bernardodionisi/differences) - Python implementation of Callaway and Sant'Anna staggered difference-in-differences with multiple periods and triple differences. ![GitHub stars](https://img.shields.io/github/stars/bernardodionisi/differences?style=flat-square)
- [HonestDiD](https://github.com/asheshrambachan/HonestDiD) - Rambachan and Roth's R package for sensitivity analysis to parallel-trends violations (Review of Economic Studies, 2023). ![GitHub stars](https://img.shields.io/github/stars/asheshrambachan/HonestDiD?style=flat-square)
- [mlsynth](https://github.com/jgreathouse9/mlsynth) - Python library bundling dozens of synthetic control estimators under one API, cross-checked against original implementations. ![GitHub stars](https://img.shields.io/github/stars/jgreathouse9/mlsynth?style=flat-square)
- [moderndid](https://github.com/jordandeklerk/moderndid) - Modern DiD estimators (staggered, continuous, triple, Honest DiD) under one Python API, with GPU support, plus Spark for staggered DiD. ![GitHub stars](https://img.shields.io/github/stars/jordandeklerk/moderndid?style=flat-square)
- [pysyncon](https://github.com/sdfordham/pysyncon) - Python synthetic control suite with classic, augmented, penalized, and robust estimators plus placebo inference. ![GitHub stars](https://img.shields.io/github/stars/sdfordham/pysyncon?style=flat-square)
- [scpi](https://nppackages.github.io/scpi/) - Synthetic control with prediction intervals for single, multiple, and staggered-adoption units, in R, Python, and Stata. ![GitHub stars](https://img.shields.io/github/stars/nppackages/scpi?style=flat-square)

### Inference with AI-Generated Data

_Valid estimates and standard errors when regression variables come from LLM or ML predictions._

- [dsl](https://naokiegami.com/dsl/) - Egami, Hinck, Stewart, and Wei's R package for valid regression inference using LLM-annotated variables plus a small expert-coded sample. ![GitHub stars](https://img.shields.io/github/stars/naoki-egami/dsl?style=flat-square)
- [ppi_py](https://github.com/aangelopoulos/ppi_py) - Python package for prediction-powered inference (Science 2023): valid confidence intervals from small labeled samples plus many ML or LLM predictions. ![GitHub stars](https://img.shields.io/github/stars/aangelopoulos/ppi_py?style=flat-square)
- [ValidMLInference](https://github.com/timothymchristensen/ValidMLInference) - Python package for bias-corrected inference with AI/ML-generated covariates (Battaglia, Christensen, Hansen, Sacher); the R port is MLBC on CRAN. ![GitHub stars](https://img.shields.io/github/stars/timothymchristensen/ValidMLInference?style=flat-square)

### LLM and Foundation-Model Causal Tools

- [Causal AI Scientist](https://github.com/causalNLP/causal-agent) - LLM agent that answers causal questions by choosing and running DiD, IV, RDD, or adjustment estimators, with assumption checks. ![GitHub stars](https://img.shields.io/github/stars/causalNLP/causal-agent?style=flat-square)
- [Causal-Copilot](https://github.com/Lancelot39/Causal-Copilot) - LLM agent automating end-to-end causal discovery, inference, and reporting from natural-language queries. ![GitHub stars](https://img.shields.io/github/stars/Lancelot39/Causal-Copilot?style=flat-square)
- [CausalFM](https://github.com/yccm/CausalFM) - Foundation models for CATE estimation under back-door, front-door, or instrumental-variable adjustment (ICLR 2026); pretrained weights in [CausalFM-toolkit](https://github.com/yccm/CausalFM-toolkit). ![GitHub stars](https://img.shields.io/github/stars/yccm/CausalFM?style=flat-square)
- [CausalPFN](https://github.com/vdblm/CausalPFN) - Python library whose pretrained transformer estimates average and conditional treatment effects under unconfoundedness, without retraining on each dataset. ![GitHub stars](https://img.shields.io/github/stars/vdblm/CausalPFN?style=flat-square)

## Simulation, Forecasting and Macro Modeling

### Agent-Based Models and LLM Simulation

- [AgentSociety](https://github.com/tsinghua-fib-lab/AgentSociety) - Tsinghua's LLM-agent platform for social-science experiments (AgentSociety 2, 2026), plus the legacy city simulator with economic modules. ![GitHub stars](https://img.shields.io/github/stars/tsinghua-fib-lab/AgentSociety?style=flat-square)
- [BeforeIT.jl](https://github.com/bancaditalia/BeforeIT.jl) - Bank of Italy's agent-based macroeconomic model in Julia. ![GitHub stars](https://img.shields.io/github/stars/bancaditalia/BeforeIT.jl?style=flat-square)
- [Concordia](https://github.com/google-deepmind/concordia) - Google DeepMind library for generative agent-based modeling of social, economic, and market interactions. ![GitHub stars](https://img.shields.io/github/stars/google-deepmind/concordia?style=flat-square)
- [EconAgent](https://github.com/tsinghua-fib-lab/ACL24-EconAgent) - Replication code for LLM agents making work and consumption decisions in a simulated macroeconomy (ACL 2024). ![GitHub stars](https://img.shields.io/github/stars/tsinghua-fib-lab/ACL24-EconAgent?style=flat-square)
- [LLM-ABM Survey](https://github.com/tsinghua-fib-lab/LLM-Agent-Based-Modeling-and-Simulation) - Tsinghua's paper list accompanying its LLM agent-based modeling survey (Humanities and Social Sciences Communications, 2024). ![GitHub stars](https://img.shields.io/github/stars/tsinghua-fib-lab/LLM-Agent-Based-Modeling-and-Simulation?style=flat-square)
- [LLM-Economist](https://github.com/sethkarten/LLM-Economist) - Mechanism design with 3–1,000+ LLM agents for optimal taxation research. ![GitHub stars](https://img.shields.io/github/stars/sethkarten/LLM-Economist?style=flat-square)
- [Magentic Marketplace](https://github.com/microsoft/multi-agent-marketplace) - Microsoft Research environment simulating two-sided markets of LLM buyer and seller agents to study welfare and manipulation. ![GitHub stars](https://img.shields.io/github/stars/microsoft/multi-agent-marketplace?style=flat-square)
- [MarS](https://github.com/microsoft/MarS) - Microsoft engine simulating financial markets via a generative Large Market Model of order flow. ![GitHub stars](https://img.shields.io/github/stars/microsoft/MarS?style=flat-square)
- [Mesa](https://github.com/mesa/mesa) - Python agent-based modeling framework; its Mesa-LLM extension adds language-model decision-making to agents. ![GitHub stars](https://img.shields.io/github/stars/mesa/mesa?style=flat-square)

### Forecasting and Nowcasting

- [Durbyn.jl](https://github.com/taf-society/Durbyn.jl) - Native Julia forecasting package (ARIMA, ETS, Theta, TBATS) with a formula interface and panel-data support. ![GitHub stars](https://img.shields.io/github/stars/taf-society/Durbyn.jl?style=flat-square)
- [neuralforecast](https://github.com/Nixtla/neuralforecast) - Python library of neural forecasting models (N-BEATS, NHITS, Transformers) that you train on your own series. ![GitHub stars](https://img.shields.io/github/stars/Nixtla/neuralforecast?style=flat-square)
- [OPERA](https://bank-of-england.github.io/opera-eco/) - Bank of England's Python packages for real-time forecasting, forecast evaluation, combination, and nowcast news decomposition, with bundled AI skills. ![GitHub stars](https://img.shields.io/github/stars/bank-of-england/opera-eco?style=flat-square)
- [Project Spectrum](https://www.bis.org/project/spectrum) - BIS/ECB/Bundesbank project using GenAI embeddings to classify 34M products for inflation nowcasting (2026 report).
- [statsforecast](https://github.com/Nixtla/statsforecast) - Python library of univariate forecasting models (AutoARIMA, AutoETS, AutoTheta, GARCH) with Spark, Dask, and Ray support. ![GitHub stars](https://img.shields.io/github/stars/Nixtla/statsforecast?style=flat-square)

### Time-Series Foundation Models

_Pretrained models that forecast a new series without task-specific training. Check each model's license, since some weights bar commercial or production use. For classical benchmarks, see statsforecast and Durbyn.jl above._

- [Chronos](https://github.com/amazon-science/chronos-forecasting) - Amazon's Apache-2.0 time-series foundation models; Chronos-3 (2026) adds natural-language steering to zero-shot multivariate and covariate-informed forecasting. ![GitHub stars](https://img.shields.io/github/stars/amazon-science/chronos-forecasting?style=flat-square)
- [Moirai (uni2ts)](https://github.com/SalesforceAIResearch/uni2ts) - Salesforce's library for Moirai time-series foundation models (latest Moirai 2.0, non-commercial weights), with pre-training, fine-tuning, and evaluation code. ![GitHub stars](https://img.shields.io/github/stars/SalesforceAIResearch/uni2ts?style=flat-square)
- [Sundial](https://github.com/thuml/Sundial) - Apache-2.0 generative time-series foundation models giving probabilistic forecasts via flow matching without discrete tokenization. ![GitHub stars](https://img.shields.io/github/stars/thuml/Sundial?style=flat-square)
- [tabpfn-time-series](https://github.com/PriorLabs/tabpfn-time-series) - Zero-shot time-series forecasting that repurposes TabPFN tabular foundation models, through the Prior Labs API or local non-commercial weights. ![GitHub stars](https://img.shields.io/github/stars/PriorLabs/tabpfn-time-series?style=flat-square)
- [TimeGPT](https://github.com/Nixtla/nixtla) - Nixtla's closed-source, API-based time-series foundation model with time-limited free academic access; TimeGPT-2.1 adds multivariate forecasting. ![GitHub stars](https://img.shields.io/github/stars/Nixtla/nixtla?style=flat-square)
- [TimesFM](https://github.com/google-research/timesfm) - Google's time-series foundation model; TimesFM 3.0 (2026) adds zero-shot multivariate forecasting with covariates (self-hosted weights are non-commercial). ![GitHub stars](https://img.shields.io/github/stars/google-research/timesfm?style=flat-square)
- [TiRex-2](https://github.com/NX-AI/tirex-2) - NX-AI's zero-shot forecaster extending TiRex to multivariate series with past and future-known covariates (NeurIPS 2026, Apache-2.0). ![GitHub stars](https://img.shields.io/github/stars/NX-AI/tirex-2?style=flat-square)
- [Toto](https://github.com/DataDog/toto) - Datadog's Apache-2.0 time-series foundation models; Toto 2.0 (2026) spans 4M to 2.5B parameters. ![GitHub stars](https://img.shields.io/github/stars/DataDog/toto?style=flat-square)

### Game Theory and Mechanism Design

- [Axelrod](https://github.com/Axelrod-Python/Axelrod) - Iterated Prisoner's Dilemma research with 200+ strategies and tournament simulations. ![GitHub stars](https://img.shields.io/github/stars/Axelrod-Python/Axelrod?style=flat-square)
- [Gambit](https://www.gambit-project.org/) - Package for computing Nash and quantal response equilibria of extensive and strategic form games, with the pygambit Python API. ![GitHub stars](https://img.shields.io/github/stars/gambitproject/gambit?style=flat-square)
- [Nashpy](https://nashpy.readthedocs.io/) - Two-player game solver with support enumeration, vertex enumeration, and Lemke-Howson. ![GitHub stars](https://img.shields.io/github/stars/drvinceknight/Nashpy?style=flat-square)
- [OpenSpiel](https://github.com/google-deepmind/open_spiel) - Google DeepMind library of games with equilibrium-finding and multi-agent learning algorithms such as CFR and PSRO. ![GitHub stars](https://img.shields.io/github/stars/google-deepmind/open_spiel?style=flat-square)

### DSGE and Structural Models

- [Deep Learning for Solving and Estimating Dynamic Models in Economics and Finance](https://github.com/sischei/Deep_Learning_for_Solving_And_Estimating_Dynamic_Economic_Models) - Simon Scheidegger's (Lausanne) open course with runnable notebooks applying deep equilibrium nets and PINNs to DSGE, OLG, and heterogeneous-agent models. ![GitHub stars](https://img.shields.io/github/stars/sischei/Deep_Learning_for_Solving_And_Estimating_Dynamic_Economic_Models?style=flat-square)
- [Dynare](https://www.dynare.org/) - CEPREMAP-hosted open-source platform for solving, simulating, and estimating DSGE and other macroeconomic models in MATLAB or Octave.
- [econpizza](https://github.com/gboehl/econpizza) - JAX-based solver for fully nonlinear heterogeneous-agent (HANK) macroeconomic models via automatic differentiation. ![GitHub stars](https://img.shields.io/github/stars/gboehl/econpizza?style=flat-square)
- [gEconpy](https://github.com/jessegrabowski/gEconpy) - Python DSGE toolkit that derives first-order conditions from agents' optimization problems and supports Bayesian estimation with PyMC. ![GitHub stars](https://img.shields.io/github/stars/jessegrabowski/gEconpy?style=flat-square)
- [MacroModelling.jl](https://github.com/thorek1/MacroModelling.jl) - Julia package for solving and estimating DSGE models with up to third-order perturbation, occasionally binding constraints, and gradient-based samplers. ![GitHub stars](https://img.shields.io/github/stars/thorek1/MacroModelling.jl?style=flat-square)
- [OpenSourceEconomics](https://github.com/OpenSourceEconomics) - JAX-based Python packages for life-cycle (pylcm), discrete-continuous choice (dcegm), and skill-formation (skillmodels) modeling, plus econ-project-templates for reproducible research.
- [optimagic](https://github.com/optimagic-dev/optimagic) - Unified Python interface to many optimizers, plus maximum likelihood and simulated-moments estimation with standard errors (formerly estimagic). ![GitHub stars](https://img.shields.io/github/stars/optimagic-dev/optimagic?style=flat-square)
- [PyBLP](https://github.com/jeffgortmaker/pyblp) - Gortmaker and Conlon's Python package for Berry-Levinsohn-Pakes (BLP) demand estimation with micro moments, optimal instruments, and merger simulation. ![GitHub stars](https://img.shields.io/github/stars/jeffgortmaker/pyblp?style=flat-square)
- [QuantEcon.py](https://github.com/QuantEcon/QuantEcon.py) - Python library for dynamic programming, Markov chains, Kalman filtering, linear-quadratic control, and game theory, used in the QuantEcon lectures. ![GitHub stars](https://img.shields.io/github/stars/QuantEcon/QuantEcon.py?style=flat-square)
- [Structural Reinforcement Learning](https://github.com/StructuralRL/SRL) - JAX tutorials by Yang, Wang, Schaab, and Moll solving heterogeneous-agent models with aggregate risk via policy gradients. ![GitHub stars](https://img.shields.io/github/stars/StructuralRL/SRL?style=flat-square)

## Literature Review and Research Discovery

### Paper Search and Literature Reports

- [Asta](https://asta.allen.ai/) - Ai2's agentic-science assistant for paper finding, cited literature reports, and data analysis; successor to the OpenScholar demo. ![GitHub stars](https://img.shields.io/github/stars/allenai/ai2-scholarqa-lib?style=flat-square)
- [Consensus](https://consensus.app/) - AI academic search with quote-linked citations, a multi-step research agent, and API and MCP access.
- [Economics Literature Search](https://paulgp.com/econlit-pipeline/) - Paul Goldsmith-Pinkham's (Yale) full-text search and term-trend charts over economics and finance journals and NBER working papers, with MCP access.
- [Google Scholar Labs](https://scholar.google.com/scholar_labs/search) - Free AI mode in Google Scholar that breaks down research questions and explains how each paper addresses them; sign-in required.
- [OpenAlex](https://openalex.org/) - Fully open catalog of scholarly works with semantic search, free bulk downloads, and an API with a free daily allowance.
- [SciSpace](https://scispace.com/) - AI literature search, PDF chat, and data extraction, plus a research agent that works from Zotero collections; limited free tier.
- [Scite](https://scite.ai/) - Classifies citations as supporting or contrasting; free Zotero and browser plugins show tallies, while search and MCP need a subscription.
- [Semantic Scholar](https://www.semanticscholar.org/) - AI-powered academic search with citation analysis, TLDR summaries, and free API across 220M+ papers.
- [Suppr](https://suppr.wilddata.cn/) - Chinese-language interface for AI search of PubMed and OpenAlex, document translation, and deep-research reports, with a Zotero plugin.
- [Undermind](https://www.undermind.ai/) - Autonomously reads hundreds of papers and produces structured reports with timelines and categories.

### Citation Maps

- [Connected Papers](https://www.connectedpapers.com/) - Visual graphs of related papers from a seed paper.
- [Inciteful](https://incitefulmed.com/academic/) - Free citation network analysis using graph algorithms to find key papers and connections.
- [Litmaps](https://www.litmaps.com/) - Citation maps built from multiple seed papers, with automatic alerts for new papers on a topic.
- [ResearchRabbit](https://www.researchrabbit.ai/) - Recommends related papers from seed papers using citation links and text similarity; run by Litmaps, with a free tier.

### Systematic Reviews and Meta-Analysis

- [ASReview](https://github.com/asreview/asreview) - Active learning for systematic reviews that ranks likely relevant records first for screening (Nature Machine Intelligence). ![GitHub stars](https://img.shields.io/github/stars/asreview/asreview?style=flat-square)
- [Elicit](https://elicit.com/) - Research agent and PRISMA 2020-aligned systematic reviews over 138M papers, with data extraction and an API and MCP server.
- [Meta-Mar](https://www.meta-mar.com/) - Free browser-based meta-analysis with forest and funnel plots, publication-bias tests, meta-regression, and optional AI-written reports. ![GitHub stars](https://img.shields.io/github/stars/mirzafarangi/meta-mar0.4.0.2?style=flat-square)
- [Rayyan](https://www.rayyan.ai/) - AI relevance predictions, duplicate detection, and team screening for systematic reviews; PRISMA diagrams and data extraction need a paid plan.

### Reading and Zotero Tools

- [alphaXiv](https://www.alphaxiv.org/) - Line-by-line discussion on arXiv papers with AI-powered analysis.
- [MindMap AI](https://mindmapai.app/) - Turns research papers, PDFs, and notes into structured visual mind maps for literature synthesis.
- [PaperQA2](https://github.com/Future-House/paper-qa) - Python package that answers questions and writes summaries from your own collection of papers, with citations. ![GitHub stars](https://img.shields.io/github/stars/Future-House/paper-qa?style=flat-square)
- [PapersGPT](https://github.com/papersgpt/papersgpt-for-zotero) - Zotero AI plugin for PDF chat, whole-library search, and cited deep-research reports, using cloud or local models. ![GitHub stars](https://img.shields.io/github/stars/papersgpt/papersgpt-for-zotero?style=flat-square)
- [Zotero MCP](https://github.com/54yyyu/zotero-mcp) - Connects your Zotero library to Claude, ChatGPT, Codex, and Cursor (now Grok Build) to search, read, annotate, and cite papers. ![GitHub stars](https://img.shields.io/github/stars/54yyyu/zotero-mcp?style=flat-square)

## Economic Data and Analysis

### AI Data Analysis Platforms

- [Data Formulator](https://github.com/microsoft/data-formulator) - Microsoft Research tool where AI agents load files and databases, build editable charts, and explore branching lines of analysis. ![GitHub stars](https://img.shields.io/github/stars/microsoft/data-formulator?style=flat-square)
- [Julius AI](https://julius.ai/) - Upload datasets and ask questions in natural language; returns charts, regressions, and reports.

### Economic Data Sources

- [AI-GPR Index](https://www.matteoiacoviello.com/ai_gpr.html) - Iacoviello and Tong's geopolitical risk series since 1960, daily overall and monthly by country pair, from LLM-scored U.S. newspaper articles.
- [FRED API v2](https://fred.stlouisfed.org/docs/api/fred/v2/index.html) - Bulk retrieval of the full history of every series in any FRED release; requires an account and API key.
- [Global Fiscal Actions Dataset](https://data.imf.org/en/datasets/IMF:WP_GFA/IMF:GFA) - IMF quarterly narrative database of tax and spending actions in 142 countries since 1990, LLM-extracted from Economist Intelligence Unit reports.
- [Global Macro Database](https://www.globalmacrodata.com/) - Macroeconomic dataset, free for academic use, covering 239 countries from 1086 to 2025 with forecasts to 2031, plus MCP access. ![GitHub stars](https://img.shields.io/github/stars/KMueller-Lab/Global-Macro-Database?style=flat-square)
- [Open Source Asset Pricing](https://www.openassetpricing.com/) - Chen and Zimmermann's firm-level signals and portfolio returns replicating 200+ published stock return predictors (Critical Finance Review, 2022). ![GitHub stars](https://img.shields.io/github/stars/OpenSourceAP/CrossSection?style=flat-square)
- [UN System Data Commons](https://data.un.org/) - Official UN statistics portal (successor to UNdata) built on Data Commons, with natural-language search and MCP access.

## Academic Writing and LaTeX

_Agent skills for paper writing, refereeing, and slides are listed under Agent Skills for Economists above._

- [bibverify](https://github.com/Hylouis233/bibverify) - Verifies BibTeX entries against Crossref, OpenAlex, Semantic Scholar, and arXiv via CLI, MCP server, or agent skill. ![GitHub stars](https://img.shields.io/github/stars/Hylouis233/bibverify?style=flat-square)
- [Overleaf AI](https://www.overleaf.com/about/ai-features) - LaTeX error fixing, table and equation generation, and writing feedback, with free daily uses; individual paid plans add MCP access.
- [**overleaf-sync-now**](https://github.com/hanlulong/overleaf-sync-now) - Agent skill and CLI that pull recent Overleaf web edits into a Dropbox-synced copy before AI agents edit it. ![GitHub stars](https://img.shields.io/github/stars/hanlulong/overleaf-sync-now?style=flat-square)
- [Paperpal](https://paperpal.com/) - Academic writing assistant for grammar, paraphrasing, and citations in Word, Google Docs, and Overleaf, with a free plan.
- [Refine](https://www.refine.ink/) - AI review flagging errors in reasoning, calculations, and references; first document free, then paid, with free access for partner journals.
- [Reviewer](https://github.com/Ingar30/reviewer) - Ingar Haaland's (NTNU) pipeline and skill running up to 19 reviewer agents on economics PDFs with Codex or Claude Code. ![GitHub stars](https://img.shields.io/github/stars/Ingar30/reviewer?style=flat-square)
- [Typst](https://typst.app/) - Markup-based typesetting system and LaTeX alternative with simpler syntax, incremental compilation, and a collaborative web editor. ![GitHub stars](https://img.shields.io/github/stars/typst/typst?style=flat-square)
- [Underleaf](https://www.underleaf.ai/) - Converts images, handwriting, and PDFs to LaTeX; its Chrome extension adds citation search and a free daily allowance.

## Document Processing and OCR

- [Chandra](https://github.com/datalab-to/chandra) - Datalab's open-weight OCR model converting images and PDFs to Markdown or JSON, handling handwriting, forms, and complex tables. ![GitHub stars](https://img.shields.io/github/stars/datalab-to/chandra?style=flat-square)
- [CHURRO](https://github.com/stanford-oval/Churro) - Stanford's OCR toolkit and open-weight model (non-commercial weights) for handwritten and printed historical documents across 46 language clusters (EMNLP 2025). ![GitHub stars](https://img.shields.io/github/stars/stanford-oval/Churro?style=flat-square)
- [DeepSeek-OCR 2](https://github.com/deepseek-ai/DeepSeek-OCR-2) - DeepSeek's open-weight vision-language model converting document images and PDFs to Markdown with formula and table recognition, succeeding DeepSeek-OCR. ![GitHub stars](https://img.shields.io/github/stars/deepseek-ai/DeepSeek-OCR-2?style=flat-square)
- [Docling](https://github.com/docling-project/docling) - Open-source parser, created at IBM, converting PDFs, Office files, scans, and XBRL financial reports into Markdown or JSON. ![GitHub stars](https://img.shields.io/github/stars/docling-project/docling?style=flat-square)
- [eScriptorium](https://gitlab.com/scripta/escriptorium) - Open-source platform for segmenting, transcribing, and annotating historical and handwritten documents, with trainable recognition models.
- [Marker](https://github.com/datalab-to/marker) - Converts PDFs, Office files, and images to Markdown or JSON with tables, equations, and forms; LLM mode merges cross-page tables. ![GitHub stars](https://img.shields.io/github/stars/datalab-to/marker?style=flat-square)
- [Mathpix](https://mathpix.com/) - Screenshot-to-LaTeX OCR for equations, tables, and text, with PDF-to-Overleaf conversion and a small free monthly allowance.
- [MinerU](https://github.com/opendatalab/MinerU) - Converts PDFs, scans, Office files, and e-books into Markdown or JSON with tiered local parsing and a bundled agent skill. ![GitHub stars](https://img.shields.io/github/stars/opendatalab/MinerU?style=flat-square)
- [Mistral OCR](https://docs.mistral.ai/studio/document-processing) - Document OCR returning Markdown with bounding boxes, block labels, and confidence scores, through a no-code Studio playground or pay-per-page API.
- [olmOCR](https://github.com/allenai/olmocr) - Ai2's fully open OCR toolkit and model (olmOCR 2) for tables, equations, and handwriting, plus the olmOCR-Bench benchmark. ![GitHub stars](https://img.shields.io/github/stars/allenai/olmocr?style=flat-square)
- [PaddleOCR-VL](https://github.com/PaddlePaddle/PaddleOCR) - Compact 0.9B vision-language OCR model extracting layout, formulas, tables, and charts as Markdown or JSON, including from historical documents. ![GitHub stars](https://img.shields.io/github/stars/PaddlePaddle/PaddleOCR?style=flat-square)
- [Pix2Text](https://github.com/breezedeus/Pix2Text) - Open-source tool recognizing layouts, tables, and math formulas in images, exporting LaTeX and Markdown. ![GitHub stars](https://img.shields.io/github/stars/breezedeus/Pix2Text?style=flat-square)
- [Surya](https://github.com/datalab-to/surya) - Open-source OCR toolkit for 90+ languages with layout, reading-order, and table recognition. ![GitHub stars](https://img.shields.io/github/stars/datalab-to/surya?style=flat-square)
- [Transkribus](https://www.transkribus.org/) - Cooperative-run platform transcribing handwritten and printed historical documents with 300+ community AI models; 50 free credits monthly.

## NLP and Text as Data

- [American Stories](https://huggingface.co/datasets/dell-research-harvard/AmericanStories) - CC BY article texts from nearly 20 million Chronicling America newspaper scans, by Melissa Dell's lab at Harvard. ![GitHub stars](https://img.shields.io/github/stars/dell-research-harvard/AmericanStories?style=flat-square)
- [BIS Central Bankers' Speeches](https://www.bis.org/speeches/central-bank/download) - Full texts of selected central bankers' speeches since 1996, downloadable in bulk or through the gingado Python library (non-commercial use).
- [CentralBankRoBERTa](https://github.com/Moritz-Pfeifer/CentralBankRoBERTa) - Fine-tuned RoBERTa models classifying sentiment and the economic agent discussed (such as households or firms) in central bank communications. ![GitHub stars](https://img.shields.io/github/stars/Moritz-Pfeifer/CentralBankRoBERTa?style=flat-square)
- [ChronoGPT](https://huggingface.co/manelalab) - Open language models with yearly checkpoints (1999–2024), each trained only on text available through that year to avoid lookahead bias.
- [EconBERTa](https://github.com/worldbank/econberta-econie) - World Bank's DeBERTa model pretrained on 1.5M economics papers and abstracts, with an impact-evaluation NER dataset (EMNLP Findings 2023). ![GitHub stars](https://img.shields.io/github/stars/worldbank/econberta-econie?style=flat-square)
- [FinBERT](https://huggingface.co/ProsusAI/finbert) - Fine-tuned BERT for financial sentiment analysis (non-commercial weights). ![GitHub stars](https://img.shields.io/github/stars/ProsusAI/finBERT?style=flat-square)
- [GABRIEL](https://github.com/openai/GABRIEL) - OpenAI toolkit turning text, images, or audio into quantitative measures for social scientists. ![GitHub stars](https://img.shields.io/github/stars/openai/GABRIEL?style=flat-square)
- [Hoberg-Phillips Data Library](https://hobergphillips.tuck.dartmouth.edu/) - Text-based industry classifications, competition, and firm-scope measures from U.S. 10-K filings (1989–2023), with embedding-based versions and Compustat gvkey identifiers.
- [LinkTransformer](https://github.com/dell-research-harvard/linktransformer) - Arora and Dell's (Harvard) Python package for transformer-based record linkage, deduplication, and classification of messy text in dataframes. ![GitHub stars](https://img.shields.io/github/stars/dell-research-harvard/linktransformer?style=flat-square)
- [OccCANINE](https://github.com/christianvedels/OccCANINE) - Model converting free-text occupational descriptions in 13 languages into HISCO codes, with English-only variants for OCC1950, OCCICEM, and ISCO-68. ![GitHub stars](https://img.shields.io/github/stars/christianvedels/OccCANINE?style=flat-square)
- [Point-In-Time-LLM](https://github.com/DjoFE2021/Point-In-Time-LLM) - Kelly, Malamud, Schwab, and Xu's open 1.5B–4B-parameter language models with yearly 2013–2024 training cutoffs to limit lookahead bias (NeurIPS 2026). ![GitHub stars](https://img.shields.io/github/stars/DjoFE2021/Point-In-Time-LLM?style=flat-square)
- [Splink](https://moj-analytical-services.github.io/splink/) - UK Ministry of Justice's Python package for probabilistic record linkage across structured fields without labeled data, using DuckDB or Spark. ![GitHub stars](https://img.shields.io/github/stars/moj-analytical-services/splink?style=flat-square)
- [WorldCentralBanks](https://github.com/gtfintechlab/WorldCentralBanks) - Annotated corpus and per-bank models (non-commercial licenses) classifying monetary policy stance, time orientation, and uncertainty in 25 central banks' communications. ![GitHub stars](https://img.shields.io/github/stars/gtfintechlab/WorldCentralBanks?style=flat-square)

## Policy, Labor and Alternative Data

### Policy and Evidence Synthesis

- [EUROMOD](https://euromod-web.jrc.ec.europa.eu/) - EU tax-benefit microsimulation covering all 27 member states (open-source, EUPL-1.2). ![GitHub stars](https://img.shields.io/github/stars/ec-jrc/JRC-EUROMOD-software-source-code?style=flat-square)
- [ImpactAI](https://impactai.worldbank.org/) - World Bank DIME tool synthesizing RCT evidence with effect sizes across interventions.
- [OpenFisca](https://openfisca.org/en/) - Open-source microsimulation engine for computing taxes and benefits on population data. ![GitHub stars](https://img.shields.io/github/stars/openfisca/openfisca-core?style=flat-square)
- [PolicyEngine](https://www.policyengine.org/) - Open-source tax-benefit microsimulation for the U.S. and UK with a free web app, API, Python package, and Claude Code plugin. ![GitHub stars](https://img.shields.io/github/stars/PolicyEngine/policyengine-us?style=flat-square)
- [RIAPA.ai](https://riapa.ai/) - IFPRI's AI assistant for computable general equilibrium (CGE) simulations on developing-country and global models; free account required, no model-file downloads.

### Labor Market Data

- [Lightcast](https://lightcast.io/) - Global job-postings and skills data across 165 countries, plus the free-to-browse Lightcast Skills Taxonomy of 34,000+ skills (formerly Open Skills).
- [LinkedIn Pulse](https://pulse.linkedin.com/) - Formerly LinkedIn Economic Graph: research and interactive data on hiring, skills, and AI's effect on work, plus regular Workforce Reports.
- [Revelio Labs](https://www.reveliolabs.com/) - Workforce data with free monthly U.S. and global labor statistics (RPLS), an AI Labor Market Tracker, and WRDS academic access.

### Spatial, Satellite and Alternative Data

- [AlphaEarth Satellite Embeddings](https://developers.google.com/earth-engine/datasets/catalog/GOOGLE_SATELLITE_EMBEDDING_V1_ANNUAL) - Google DeepMind's annual global 10-meter, 64-dimension satellite embeddings since 2017 on Earth Engine.
- [Clay Foundation Model](https://madewithclay.org) - Open foundation model for Earth observation generating embeddings from global multi-sensor satellite imagery. ![GitHub stars](https://img.shields.io/github/stars/Clay-foundation/model?style=flat-square)
- [Local GDP Estimates Around the World](https://bfidatastudio.org/project/local-economies-global-perspective-illuminating-subnational-gdp-worldwide/) - Rossi-Hansberg and Zhang's machine-learning estimates of annual GDP, 2012–2022, on 0.25- to 1-degree global grids (Journal of Urban Economics, 2026). ![GitHub stars](https://img.shields.io/github/stars/jialingzhang0730/Local_GDP_Estimates_Around_the_World?style=flat-square)
- [MOSAIKS](https://www.mosaiks.org/) - Precomputed 2019 satellite-imagery features (CC BY-NC-SA) for predicting socioeconomic outcomes, plus HDI estimates for 61,530 municipalities (Nature Communications, 2026).
- [Overture Maps](https://overturemaps.org) - Open global geospatial data of places, buildings, addresses, and transportation, released monthly.

## Finance-Specific AI

- [awesome-quant](https://github.com/wilsonfreitas/awesome-quant) - Curated list of quantitative finance libraries in Python, R, Julia, and other languages, plus data sources and books. ![GitHub stars](https://img.shields.io/github/stars/wilsonfreitas/awesome-quant?style=flat-square)
- [EdgarTools](https://github.com/dgunning/edgartools) - Python library turning SEC EDGAR filings and XBRL financials into DataFrames and LLM-ready text, with a built-in MCP server. ![GitHub stars](https://img.shields.io/github/stars/dgunning/edgartools?style=flat-square)
- [Fin-R1](https://github.com/SUFE-AIFLM-Lab/Fin-R1) - Financial reasoning LLM by Shanghai University of Finance and Economics. ![GitHub stars](https://img.shields.io/github/stars/SUFE-AIFLM-Lab/Fin-R1?style=flat-square)
- [FinGPT](https://github.com/AI4Finance-Foundation/FinGPT) - Open-source financial LLMs for sentiment, forecasting, and reports. ![GitHub stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinGPT?style=flat-square)
- [FinRobot](https://github.com/AI4Finance-Foundation/FinRobot) - Multi-agent equity research platform that computes valuations in Python code and uses LLMs for reasoning and report writing. ![GitHub stars](https://img.shields.io/github/stars/AI4Finance-Foundation/FinRobot?style=flat-square)
- [OpenBB](https://github.com/openbq-org/OpenBB) - Open-source data platform connecting financial and economic data to Python and AI agents via MCP, stewarded by the non-profit OpenBQ. ![GitHub stars](https://img.shields.io/github/stars/openbq-org/OpenBB?style=flat-square)
- [TradingAgents](https://github.com/TauricResearch/TradingAgents) - Command-line financial research agent; its equity, macro, quant, and risk specialists and most data need a Tauric API key. ![GitHub stars](https://img.shields.io/github/stars/TauricResearch/TradingAgents?style=flat-square)

## Data Collection Tools

### Web Scraping

- [Crawl4AI](https://github.com/unclecode/crawl4ai) - Open-source web crawler producing LLM-ready Markdown for RAG and data pipelines. ![GitHub stars](https://img.shields.io/github/stars/unclecode/crawl4ai?style=flat-square)
- [Crawlee](https://crawlee.dev) - Open-source crawling and scraping library for JavaScript and Python that extracts web data for LLM and RAG pipelines. ![GitHub stars](https://img.shields.io/github/stars/apify/crawlee?style=flat-square)
- [Firecrawl](https://www.firecrawl.dev/) - Open-source API for web search and scraping that returns Markdown or structured JSON, with an MCP server and agent skills. ![GitHub stars](https://img.shields.io/github/stars/firecrawl/firecrawl?style=flat-square)
- [ScrapeGraphAI](https://github.com/ScrapeGraphAI/Scrapegraph-ai) - Python library that uses LLMs and graph logic to build scraping pipelines for websites and local documents. ![GitHub stars](https://img.shields.io/github/stars/ScrapeGraphAI/Scrapegraph-ai?style=flat-square)

### Survey and Qualitative Research

- [aTrain](https://github.com/aTrainTranscription/aTrain) - Whisper-based offline interview transcription app by University of Graz researchers, with speaker detection and export to ATLAS.ti, MAXQDA, and NVivo. ![GitHub stars](https://img.shields.io/github/stars/aTrainTranscription/aTrain?style=flat-square)
- [Conversations at Scale](https://github.com/friedrichgeiecke/interviews) - Geiecke and Jaravel's (LSE) platform for AI-led qualitative interviews, free for non-commercial research (Review of Economic Studies, 2026). ![GitHub stars](https://img.shields.io/github/stars/friedrichgeiecke/interviews?style=flat-square)
- [EDSL](https://github.com/expectedparrot/edsl) - Open-source Python library from Expected Parrot (co-founded by economist John Horton) for surveys and experiments with LLM agents. ![GitHub stars](https://img.shields.io/github/stars/expectedparrot/edsl?style=flat-square)
- [QualCoder](https://github.com/ccbogel/QualCoder) - Open-source qualitative coding app for text, images, audio, and video, with an AI agent that searches data and proposes codes. ![GitHub stars](https://img.shields.io/github/stars/ccbogel/QualCoder?style=flat-square)
- [Twin-2K-500](https://huggingface.co/datasets/LLM-Digital-Twin/Twin-2K-500) - Columbia dataset of 2,058 U.S. respondents answering about 500 survey and behavioral-economics questions, for LLM digital twins (Marketing Science, 2025). ![GitHub stars](https://img.shields.io/github/stars/tianyipeng-lab/Digital-Twin-Simulation?style=flat-square)

> **Warning:** A 2026 [PNAS study](https://doi.org/10.1073/pnas.2606460123) flagged 6–20% of respondents on six online survey platforms as possible AI agents, and 41% on now-closed MTurk, versus 2.4% of verified humans. Build detection checks into online studies.

### Synthetic Data

- [MOSTLY AI](https://github.com/mostly-ai/mostlyai) - Open-source SDK generating synthetic tabular, multi-table, and time-series data locally, with optional differential privacy. ![GitHub stars](https://img.shields.io/github/stars/mostly-ai/mostlyai?style=flat-square)
- [REaLTabFormer](https://github.com/worldbank/REaLTabFormer) - World Bank library using transformers to generate synthetic single-table and relational data. ![GitHub stars](https://img.shields.io/github/stars/worldbank/REaLTabFormer?style=flat-square)
- [SDV](https://github.com/sdv-dev/SDV) - Source-available Python library (Business Source License) for synthetic single-table, relational, and sequential data, with GaussianCopula, CTGAN, and other models. ![GitHub stars](https://img.shields.io/github/stars/sdv-dev/SDV?style=flat-square)
- [Synthcity](https://github.com/vanderschaarlab/synthcity) - Generates and benchmarks synthetic tabular, time-series, and survival data with privacy and fairness metrics. ![GitHub stars](https://img.shields.io/github/stars/vanderschaarlab/synthcity?style=flat-square)

## AI Adoption and Exposure Trackers

### Occupation and Industry Exposure Measures

_Scores to merge with employment or wage data by occupation or industry code. Some trackers below also report AI use by occupation._

- [AIOE](https://github.com/AIOE-Data/AIOE) - Felten, Raj, and Seamans's AI exposure measures by occupation (2010 SOC), industry, and U.S. county (Strategic Management Journal, 2021). ![GitHub stars](https://img.shields.io/github/stars/AIOE-Data/AIOE?style=flat-square)
- [GPTs are GPTs](https://github.com/openai/GPTs-are-GPTs) - Task- and occupation-level LLM exposure scores for O*NET from Eloundou et al. (Science, 2024). ![GitHub stars](https://img.shields.io/github/stars/openai/GPTs-are-GPTs?style=flat-square)
- [ILO–NASK Global AI Exposure Index](https://github.com/pgmyrek/2025_GenAI_scores_ISCO08) - Task- and occupation-level generative AI exposure scores for the international ISCO-08 classification from Gmyrek et al. (ILO Working Paper, 2025). ![GitHub stars](https://img.shields.io/github/stars/pgmyrek/2025_GenAI_scores_ISCO08?style=flat-square)
- [Working with AI](https://github.com/microsoft/working-with-ai) - Microsoft Research's occupation-level AI applicability scores from Bing Copilot conversations (NeurIPS 2026). ![GitHub stars](https://img.shields.io/github/stars/microsoft/working-with-ai?style=flat-square)

### Adoption and Impact Trackers

- [AI Economic Indicators](https://digitaleconomy.stanford.edu/project/indicators/) - Stanford Digital Economy Lab's monthly dashboards on AI's effects on employment, adoption, and consumer surplus.
- [AI Index](https://hai.stanford.edu/ai-index) - Stanford HAI's annual report on AI progress, adoption, and economic effects, with downloadable public data.
- [Anthropic Economic Index](https://www.anthropic.com/economic-index) - Monthly CC BY dataset plus recurring reports on Claude use by O*NET task, occupation, and region, with a Claude connector.
- [Census BTOS](https://www.census.gov/programs-surveys/btos.html) - Biweekly business survey of current and expected AI use (worded "Super Intelligence" since October 2026) by sector, state, and size.
- [Epoch AI Data](https://epoch.ai/data) - CC BY data and estimates on AI models, compute, chip sales, data centers, AI company finances, and U.S. AI use.
- [Firm Data on AI](https://www.firm-data-ai.com/) - Yotzov et al.'s multi-country executive survey of firms' AI use and reported job and productivity effects, with downloadable aggregated data.
- [GenAI Adoption Tracker](https://www.genaiadoptiontracker.com/) - Bick, Blandin, and Deming's nationally representative survey of U.S. generative AI use at work and home.
- [Global Economic Survey on AI](https://www.oecd.org/en/topics/policy-issues/productivity-and-long-term-growth/the-global-survey-on-ai-understanding-ai-adoption-and-use.html) - OECD's 2026 survey of generative AI use, barriers, and attitudes in 62 countries, with microdata on request for noncommercial use.
- [Google AI & Economy ATLAS](https://economy.ai.google/atlas/) - Google's reports and CC BY data on Gemini and AI Mode use by occupation, country, and household activity.
- [Indeed Hiring Lab AI Tracker](https://github.com/hiring-lab/ai-tracker) - Daily share of Indeed job postings mentioning AI in nine countries since 2019, under CC BY 4.0. ![GitHub stars](https://img.shields.io/github/stars/hiring-lab/ai-tracker?style=flat-square)
- [Microsoft Global AI Diffusion Report](https://www.microsoft.com/en-us/corporate-responsibility/topics/ai-economy-institute/reports/global-ai-diffusion-report/) - Telemetry-based estimates of working-age adults' generative AI use in 147 economies and U.S. states and counties, with [data on GitHub](https://github.com/microsoft/ai-diffusion-report). ![GitHub stars](https://img.shields.io/github/stars/microsoft/ai-diffusion-report?style=flat-square)
- [OpenAI Signals](https://openai.com/signals/) - OpenAI's economic research hub with quarterly downloadable data on ChatGPT adoption and use by country, age, and task.
- [Ramp AI Index](https://ramp.com/data/ai-index) - Monthly share of U.S. businesses on Ramp paying for AI tools, by industry, size, and provider; also on FRED.
- [Yale Budget Lab AI Tracker](https://budgetlab.yale.edu/research/tracking-impact-ai-labor-market) - Regularly updated CPS-based analysis, with data, of whether AI is shifting U.S. occupations and unemployment.

## Benchmarks and Evaluation

_Benchmarks and leaderboards for judging how well AI handles economic reasoning, forecasting, finance, replication, and real work tasks._

- [ForecastBench](https://www.forecastbench.org/) - Forecasting Research Institute's live benchmark of LLM vs. superforecaster accuracy, including FRED-based questions (ICLR 2025). ![GitHub stars](https://img.shields.io/github/stars/forecastingresearch/forecastbench?style=flat-square)
- [GDPval](https://huggingface.co/datasets/openai/gdpval) - OpenAI benchmark of real work tasks in 44 occupations from the top nine U.S. GDP sectors, with 220 tasks open-sourced.
- [LiveMacroEval](https://livemacroeval.github.io/) - Georgia Tech-led live benchmark of LLM agents' pre-release nowcasts for 16 U.S. macro indicators against Bloomberg consensus (EMNLP 2026). ![GitHub stars](https://img.shields.io/github/stars/LiveMacroEval/LiveMacroEval?style=flat-square)
- [Open Financial LLM Leaderboard](https://huggingface.co/spaces/TheFinAI/Open-FinLLM-Leaderboard) - The Fin AI's leaderboard of LLMs on MultiFinBen financial tasks in five languages, covering text, vision, and audio. ![GitHub stars](https://img.shields.io/github/stars/xueqingpeng/MultiFinBen?style=flat-square)
- [Remote Labor Index](https://labs.scale.com/leaderboard/rli) - Scale AI and CAIS benchmark of 240 real freelance projects, measuring the share AI agents complete at professional quality. ![GitHub stars](https://img.shields.io/github/stars/centerforaisafety/rli_evaluation_platform?style=flat-square)
- [REPRO-Bench](https://github.com/uiuc-kang-lab/REPRO-Bench) - Benchmark of 112 social-science papers, mainly economics and political science, testing whether AI agents can assess reproducibility (ACL Findings 2025). ![GitHub stars](https://img.shields.io/github/stars/uiuc-kang-lab/REPRO-Bench?style=flat-square)
- [STEER](https://github.com/narunraman/STEER) - UBC benchmarks of LLM economic rationality and microeconomic reasoning, with code to test models (ICML 2024, NeurIPS 2025). ![GitHub stars](https://img.shields.io/github/stars/narunraman/STEER?style=flat-square)

## Papers and Books

### Key Papers

_Grouped by theme, newest first._

#### Using AI in Economic Research

- [Large Language Models Can Predict the Results of Social Science Experiments](https://doi.org/10.1038/s41586-026-10742-x) - Ashokkumar et al. (2026), Nature.
- [AI-Assisted Teams Outperform AI-Led Teams but Not Human-Only Teams in Assessing Research Reproducibility in Quantitative Social Science](https://www.pnas.org/doi/10.1073/pnas.2524747123) - Brodeur et al. (2026), Proceedings of the National Academy of Sciences.
- [Teaching Economics to the Machines](https://www.nber.org/papers/w34713) - Chen et al. (2026), NBER Working Paper 34713.
- [Performing Valid Inference with AI/ML-Generated Covariates: A Guide for Empirical Practice](https://www.aeaweb.org/articles?id=10.1257/pandp.20261020) - Christensen and Hansen (2026), AEA Papers and Proceedings.
- [The Measurement Revolution? Credible Measurement and Inference in the Age of AI](https://www.nber.org/papers/w35744) - Dell and Rambachan (2026), NBER Working Paper 35744.
- [Deep Learning for Solving Economic Models](https://www.aeaweb.org/articles?id=10.1257/jel.20261794) - Fernández-Villaverde (2026), Journal of Economic Literature.
- [A Practitioner's Guide to Using Large Language Models and Generative AI in Economic History](https://doi.org/10.1016/j.eeh.2026.101790) - Ferrara (2026), Explorations in Economic History.
- [AI Agents and Prompt Engineering in Econometric Coding](https://www.nber.org/papers/w35588) - Galiani, López, and Sosa (2026), NBER Working Paper 35588.
- [The Limits of Behavioral Simulation with AI](https://thomasgraeber.com/assets/papers/GraeberRoth_LimitsBehavioralSimulation.pdf) - Graeber and Roth (2026), CEPR Discussion Paper 22205.
- [Large Language Models: An Applied Econometric Framework](https://doi.org/10.1146/annurev-economics-120925-105620) - Ludwig, Mullainathan, and Rambachan (2026), Annual Review of Economics.
- [An LLM Workflow That Reproduces, Improves, and Extends Published Economics Research](https://www.nber.org/papers/w35782) - Schwartz, Andrews, and Shapiro (2026), NBER Working Paper 35782.
- [Machine Learning Who to Nudge: Causal vs Predictive Targeting in a Field Experiment on Student Financial Aid Renewal](https://doi.org/10.1016/j.jeconom.2024.105945) - Athey, Keleher, and Spiess (2025), Journal of Econometrics.
- [Artificial Intelligence in Economics Research: What Have We Learned? What Do We Need to Learn?](https://onlinelibrary.wiley.com/doi/10.1111/joes.12694) - Bahoo et al. (2025), Journal of Economic Surveys.
- [Deep Learning for Economists](https://www.aeaweb.org/articles?id=10.1257/jel.20241733) - Dell (2025), Journal of Economic Literature.
- [Difference-in-Difference Causal Forests with an Application to Payroll Tax Incidence in Norway](https://onlinelibrary.wiley.com/doi/10.1002/jae.70001) - Gavrilova, Langørgen, and Zoutman (2025), Journal of Applied Econometrics.
- [AI Agents for Economic Research](https://www.nber.org/papers/w34202) - Korinek (2025), NBER Working Paper 34202.
- [Economics in the Age of Algorithms](https://www.aeaweb.org/articles?id=10.1257/pandp.20251118) - Mullainathan (2025), AEA Papers and Proceedings.
- [Machine Learning as a Tool for Hypothesis Generation](https://academic.oup.com/qje/article/139/2/751/7515309) - Ludwig and Mullainathan (2024), Quarterly Journal of Economics.
- [Large Language Models as Simulated Economic Agents: What Can We Learn from Homo Silicus?](https://www.nber.org/papers/w31122) - Horton, Filippas, and Manning (2023), NBER Working Paper 31122.
- [Generative AI for Economic Research: Use Cases and Implications for Economists](https://www.aeaweb.org/articles?id=10.1257/jel.20231736) - Korinek (2023), Journal of Economic Literature.
- [Machine Learning Methods That Economists Should Know About](https://doi.org/10.1146/annurev-economics-080217-053433) - Athey and Imbens (2019), Annual Review of Economics.
- [Text as Data](https://www.aeaweb.org/articles?id=10.1257/jel.20181020) - Gentzkow, Kelly, and Taddy (2019), Journal of Economic Literature.
- [Machine Learning: An Applied Econometric Approach](https://www.aeaweb.org/articles?id=10.1257/jep.31.2.87) - Mullainathan and Spiess (2017), Journal of Economic Perspectives.

#### Economics of AI

- [A Research Agenda for the Economics of Transformative AI](https://doi.org/10.1145/3769433) - Brynjolfsson, Korinek, and Agrawal (2026), Communications of the ACM.
- [Navigating the Jagged Technological Frontier: Field Experimental Evidence of the Effects of Artificial Intelligence on Knowledge Worker Productivity and Quality](https://doi.org/10.1287/orsc.2025.21838) - Dell'Acqua et al. (2026), Organization Science.
- [The Emerging Market for Intelligence: How Firms Buy and Sell AI](https://www.aeaweb.org/articles?id=10.1257/jep.20261506) - Demirer, Fradkin, and Tadelis (2026), Journal of Economic Perspectives.
- [Algorithmic Collusion by Large Language Models](https://arxiv.org/abs/2404.00806) - Fish, Gonczarowski, and Shorrer (2026), ACM Conference on Economics and Computation.
- [AI and Our Economic Future](https://www.aeaweb.org/articles?id=10.1257/jep.20261505) - Jones (2026), Journal of Economic Perspectives.
- [Economic Scenarios for Transformative AI](https://web.stanford.edu/~chadj/econscenarios.pdf) - Korinek et al. (2026), CEPR Discussion Paper 21939 and Anthropic Institute Working Paper 2026-02.
- [The Simple Macroeconomics of AI](https://academic.oup.com/economicpolicy/article/40/121/13/7728473) - Acemoglu (2025), Economic Policy.
- [Generative AI Without Guardrails Can Harm Learning: Evidence from High School Mathematics](https://www.pnas.org/doi/10.1073/pnas.2422633122) - Bastani et al. (2025), Proceedings of the National Academy of Sciences.
- [Canaries in the Coal Mine? Six Facts about the Recent Employment Effects of Artificial Intelligence](https://digitaleconomy.stanford.edu/publication/canaries-in-the-coal-mine-six-facts-about-the-recent-employment-effects-of-artificial-intelligence/) - Brynjolfsson, Chandar, and Chen (2025), Stanford Digital Economy Lab working paper.
- [Generative AI at Work](https://academic.oup.com/qje/article/140/2/889/7990658) - Brynjolfsson, Li, and Raymond (2025), Quarterly Journal of Economics.
- [How People Use ChatGPT](https://www.nber.org/papers/w34255) - Chatterji et al. (2025), NBER Working Paper 34255.
- [Still Waters, Rapid Currents: Early Labor Market Transformation under Generative AI](https://www.nber.org/papers/w33777) - Humlum and Vestergaard (2025), NBER Working Paper 33777.
- [GPTs Are GPTs: Labor Market Impact Potential of LLMs](https://doi.org/10.1126/science.adj0998) - Eloundou et al. (2024), Science.
- [Experimental Evidence on the Productivity Effects of Generative Artificial Intelligence](https://doi.org/10.1126/science.adh2586) - Noy and Zhang (2023), Science.
- [Artificial Intelligence and Jobs: Evidence from Online Vacancies](https://doi.org/10.1086/718327) - Acemoglu et al. (2022), Journal of Labor Economics.

### Books

- [Applied Causal Inference Powered by ML and AI](https://causalml-book.org/) - Free textbook by Chernozhukov, Hansen, Kallus, Spindler, and Syrgkanis on double/debiased ML, with R and Python notebooks.
- [The Economics of Transformative AI](https://www.nber.org/books-and-chapters/economics-transformative-ai) - Agrawal, Brynjolfsson, and Korinek's NBER volume of 16 studies on AI agents, labor, growth, and risk (UChicago Press, 2026).
- [The Means of Prediction](https://press.uchicago.edu/ucp/books/book/chicago/M/bo255887145.html) - Maximilian Kasy on how AI works and who benefits (UChicago Press, 2025).
- [The Microeconomics of Artificial Intelligence](https://doi.org/10.7551/mitpress/15248.001.0001) - Joshua Gans's open-access textbook modeling AI as prediction, from firm decisions to data, pricing, and market competition (MIT Press, 2025).
- [The Scaling Era](https://stripe.press/book/scaling) - Dwarkesh Patel and Gavin Leech's oral history of AI from interviews with Amodei, Hassabis, Zuckerberg, and others (Stripe Press, 2025).
- [World Development Report 2026: The Promise of Artificial Intelligence](https://www.worldbank.org/en/publication/wdr2026) - World Bank's free report on AI in developing economies, covering jobs, productivity, public services, and policy (World Bank, 2026).

## Courses, Conferences and Community

### Guides to Using AI in Research

_New to AI tools? Claude Blattman (Claude Code or Codex) and the mini course on the Data Analysis with AI site (Claude) need no coding._

- [A Note for PhD Students About AI](https://economics.mit.edu/people/faculty/isaiah-andrews/notes) - Isaiah Andrews's (MIT) advice on what to learn, posted with his LLM Advisor feedback skill and an AI-written econometrics proof.
- [AI for Economic Theorists and Mathematicians](https://markusacademy.substack.com/p/ai-for-economic-theorists-and-mathematicians) - Markus' Academy series by Pietro Ortoleva and Fedor Sandomirskiy (Princeton) on AI for modeling and proofs.
- [AI for Economists](https://policy.fi/ai-econ/) - Jesse Lastunen's curated, filterable directory of papers, courses, tools, and talks on AI in economics.
- [AI Tools for Economists and Policy Analysts](https://www.aei.org/domestic-policy/technology-and-innovation/ai-tools-for-economists-and-policy-analysts/) - Will Rinehart's (AEI) August 2025 post on AI tools, prompts, and example uses in economics and policy analysis.
- [Claude Blattman](https://claudeblattman.com/) - Chris Blattman's (UChicago) open-source, no-coding guide to AI agents for research and project management, with Claude Code and Codex skills. ![GitHub stars](https://img.shields.io/github/stars/chrisblattman/claudeblattman?style=flat-square)
- [Claude Code for Applied Economists](https://markusacademy.substack.com/p/claude-code-for-applied-economists) - Paul Goldsmith-Pinkham's (Yale) eight-episode video series on data work, scraping, skills, sandboxing, and Overleaf.
- [Data Analysis with AI](https://gabors-data-analysis.com/ai-course/) - Gábor Békés's (CEU) eight-session open course on AI agents for data wrangling, econometrics, and text, plus a no-coding mini course. ![GitHub stars](https://img.shields.io/github/stars/gabors-data-analysis/da-w-ai?style=flat-square)
- [DECDI AI for Research](https://dime-worldbank.github.io/ai-research-training/) - World Bank training slides, demos, and skills on coding agents for code review, surveys, and reproducibility; some materials are internal. ![GitHub stars](https://img.shields.io/github/stars/dime-worldbank/ai-research-training?style=flat-square)
- [genaiforecon.org](https://www.genaiforecon.org/) - Anton Korinek's (UVA) companion site to his JEL survey, with 2024–2025 follow-up papers on LLM advances, reasoning, and AI agents.
- [How to Learn and Teach Economics with Large Language Models, Including GPT](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=4391863) - Cowen and Tabarrok's (GMU) 2023 guide to using LLMs for learning and teaching economics.
- [Modern AI for Economics Research](https://markusacademy.substack.com/p/modern-ai-for-economics-research) - Markus' Academy talk by Benjamin Golub on Cursor, AI refereeing, and prompting for research.
- [My ongoing experiment in accelerating research with AI](https://joshuagans.substack.com/p/my-ongoing-experiment-in-accelerating) - Joshua Gans (Toronto) on two years of AI-first theory research, with lessons on paper quality, writing, refereeing, and publication speed.
- [Research in the Time of AI](https://paulgp.substack.com/p/research-in-the-time-of-ai) - Paul Goldsmith-Pinkham (Yale) on where AI compresses the research timeline and where taste matters.
- [Using AI in Research](https://paulgp.substack.com/p/using-ai-in-research) - Paul Goldsmith-Pinkham's (Yale) 2026 NBER Summer Institute talk on agentic AI for research, with slides and recorded Claude Code sessions. ![GitHub stars](https://img.shields.io/github/stars/paulgp/nber_hf_2026?style=flat-square)

### Courses on Machine Learning and the Economics of AI

- [EconDL](https://econdl.github.io/) - Melissa Dell's companion site to Deep Learning for Economists, with demo notebooks, software resources, and lectures.
- [Economics of Transformative AI](https://digitaleconomy.stanford.edu/about/education/the-economics-of-transformative-ai/) - Stanford Digital Economy Lab summer course (2025) with open slides, exercises, and recorded lectures.
- [Machine Learning and Causal Inference](https://www.gsb.stanford.edu/faculty-research/labs-initiatives/sil/research/methods/ai-machine-learning/short-course) - Video course from Susan Athey's Stanford GSB lab on ML for treatment effects, heterogeneous impacts, and targeting, with R tutorials.
- [ML and Economics at Oxford](https://maxkasy.github.io/home/ML_Econ_Oxford/) - Maximilian Kasy's (Oxford) reading group on ML and economics, with public reading lists, slides, and recorded workshop talks.
- [NBER Methods Lecture: AI-Generated Data](https://www.nber.org/research/videos/2026-methods-lecture-melissa-dell-and-ashesh-rambachan-estimation-and-inference-ai-generated-data) - Melissa Dell and Ashesh Rambachan's 2026 Summer Institute lectures on estimation and inference with AI-generated data.
- [The Economics of AI](https://www.coursera.org/learn/economics-of-ai) - Anton Korinek's (UVA) Coursera course on AI's implications for economic growth, labor markets, inequality, and policy.

### Conferences

- [ECONDAT Spring Meeting](https://www.bankofengland.co.uk/events/2027/may/econdat-spring-2027-economics-with-nontraditional-data-and-analytical-tools) - Annual meeting on AI and nontraditional data in economics, organized by European central banks (next: London, May 17–18, 2027).
- [ESIF Economics and AI+ML Meeting](https://www.econometricsociety.org/regional-activities/schedule/2026/06/16/2026-ESIFEconomics-and-AIML-Meeting) - Econometric Society's biennial interdisciplinary meeting on economics and AI/ML (latest: Cornell, June 16–17, 2026).
- [NBER Digital Economics and AI Meeting](https://www.nber.org/conferences/digital-economics-and-ai-meeting-spring-2027) - Meeting organized by Goldfarb, Reimers, Simonov, and Tucker (next: Stanford, January 21–22, 2027).
- [NBER Economics of AI Conference](https://www.nber.org/conferences/economics-artificial-intelligence-fall-2026) - Annual fall conference in Toronto organized by Agrawal, Gans, Goldfarb, and Tucker (latest: September 23–24, 2026).

### Community

**Newsletters:** [A Causal Affair](https://paulgp.substack.com/) (Goldsmith-Pinkham) | [Autonomous Econ](https://autonomousecon.substack.com/) (Wong) | [Frankly, the Counterfactual Was Worse](https://franklythecounterfactual.substack.com/) (IU O'Neill) | [NEP: Artificial Intelligence](https://nep.repec.org/nep-ain/) (Greiner, RePEc) | [One Useful Thing](https://www.oneusefulthing.org/) (Mollick) | [Scott's Mixtape](https://causalinf.substack.com/) (Cunningham)

**Podcasts:** [Dwarkesh Podcast](https://www.dwarkesh.com/podcast) | [Exponential View](https://podcasts.apple.com/us/podcast/azeem-azhars-exponential-view/id1172218725) | [Justified Posteriors](https://empiricrafting.substack.com/) (Benzell and Fradkin)

**People:** [Erik Brynjolfsson](https://www.brynjolfsson.com/) | [Scott Cunningham](https://www.scunning.com/) | [Melissa Dell](https://dell-research-harvard.github.io/) | [Anton Korinek](https://www.korinek.com/) | [Antonio Mele](https://www.lse.ac.uk/people/antonio-mele) | [Sendhil Mullainathan](https://sendhil.org/)

**Institutions:** [EconTAI](https://www.econtai.org/) | [NBER Digital Economics and AI](https://www.nber.org/digitization) | [OECD.AI](https://oecd.ai/) | [Stanford DEL](https://digitaleconomy.stanford.edu/)

## Appendix: General-Purpose AI

### Assistants and Coding Agents

_Widely known tools listed for completeness with notes on what economists specifically value._

- [ChatGPT](https://chatgpt.com/) - Deep research that can focus on sites you trust, spreadsheet and slide creation, and add-ins for Excel and Google Sheets.
- [Claude](https://claude.ai/) - Coding help for Stata, R, and Python, 1M-token context for long documents, Research mode, and Claude for Excel.
- [Claude Code](https://code.claude.com/docs) - Anthropic's agentic coding tool for the terminal, IDE, desktop app, and browser, extensible with MCP servers and agent skills.
- [Cline](https://github.com/cline/cline) - Open-source coding agent for VS Code, the desktop, and the terminal, using your own model provider or local models. ![GitHub stars](https://img.shields.io/github/stars/cline/cline?style=flat-square)
- [DeepSeek](https://huggingface.co/deepseek-ai) - MIT-licensed open-weight models with 1M-token context, plus a low-cost API for large-scale text classification.
- [Gemini](https://gemini.google.com/) - Deep Research reports from hundreds of sites (optionally your Gmail and Drive), with Canvas for drafts and visuals.
- [Gemini Notebook](https://notebook.google.com/) - Formerly NotebookLM: cited Q&A over your papers, Audio and Video Overviews, and code execution for data analysis on paid tiers.
- [GitHub Copilot](https://github.com/features/copilot) - Free and Student plans, agent mode in VS Code, a cloud coding agent, and completions-only support in [RStudio](https://docs.posit.co/ide/user/ide/guide/tools/copilot.html).
- [Grok Build](https://grok.com/product/build) - Formerly Cursor: AI code editor and terminal agent, with a limited free plan covering only Grok Build's own models.
- [Ollama](https://ollama.com/) - Free runner for open-weight models (gpt-oss, Qwen, Gemma), keeping confidential microdata on your machine when its cloud features are off. ![GitHub stars](https://img.shields.io/github/stars/ollama/ollama?style=flat-square)
- [OpenAI Codex](https://openai.com/codex/) - Coding agent in the ChatGPT desktop app, open-source CLI, and IDE, running parallel local and cloud tasks with reusable skills. ![GitHub stars](https://img.shields.io/github/stars/openai/codex?style=flat-square)
- [OpenCode](https://github.com/anomalyco/opencode) - Open-source coding agent for the terminal and desktop that works with many model providers, including local models. ![GitHub stars](https://img.shields.io/github/stars/anomalyco/opencode?style=flat-square)
- [Perplexity](https://www.perplexity.ai/) - Cited web answers, a dedicated Academic search for scholarly sources, and multi-step Deep Research reports (mainly on paid plans).

### Agent Frameworks

_Libraries for building your own LLM pipelines and agents._

- [Agno](https://github.com/agno-agi/agno) - Open-source Python framework with memory, knowledge, and 100+ toolkits including MCP support. ![GitHub stars](https://img.shields.io/github/stars/agno-agi/agno?style=flat-square)
- [CrewAI](https://github.com/crewAIInc/crewAI) - Open-source Python framework for orchestrating role-based, collaborative multi-agent systems. ![GitHub stars](https://img.shields.io/github/stars/crewAIInc/crewAI?style=flat-square)
- [DSPy](https://github.com/stanfordnlp/dspy) - Stanford NLP framework for building LLM pipelines from declarative Python modules, with optimizers that tune prompts and weights. ![GitHub stars](https://img.shields.io/github/stars/stanfordnlp/dspy?style=flat-square)
- [Google ADK](https://github.com/google/adk-python) - Google's modular multi-agent framework with MCP and A2A protocol support. ![GitHub stars](https://img.shields.io/github/stars/google/adk-python?style=flat-square)
- [LangGraph](https://github.com/langchain-ai/langgraph) - LangChain's low-level framework for stateful, durable agent workflows built as graphs. ![GitHub stars](https://img.shields.io/github/stars/langchain-ai/langgraph?style=flat-square)
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) - Microsoft's successor to AutoGen and Semantic Kernel for multi-agent workflows in Python and .NET. ![GitHub stars](https://img.shields.io/github/stars/microsoft/agent-framework?style=flat-square)
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - Lightweight Python framework for multi-agent workflows with handoffs, guardrails, and tracing. ![GitHub stars](https://img.shields.io/github/stars/openai/openai-agents-python?style=flat-square)
- [Pydantic AI](https://github.com/pydantic/pydantic-ai) - Type-safe Python agent framework with validated structured outputs across all major model providers. ![GitHub stars](https://img.shields.io/github/stars/pydantic/pydantic-ai?style=flat-square)
- [smolagents](https://github.com/huggingface/smolagents) - Hugging Face's minimalist agent library where agents write actions as Python code. ![GitHub stars](https://img.shields.io/github/stars/huggingface/smolagents?style=flat-square)

## Contributing

Contributions welcome! Read the [contribution guidelines](CONTRIBUTING.md) first.
