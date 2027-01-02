# Varun Mathur

AI engineer building open-source AI: agent memory, GraphRAG, ranking, and LLM post-training.

[Portfolio](https://vrunm.github.io) · [GitHub](https://github.com/vrunm) · [@ontogr](https://github.com/ontogr) · [X / Twitter](https://x.com/vrunmnlp)

## Projects

- **[OntoGr Agentic GraphRAG](https://github.com/ontogr/agentic-graphrag)**: A Python framework that builds one graph connecting enterprise knowledge to the conversations agents have and the decisions they make. Each decision links back to the passages and task events behind it.
- **[OntoGr Agentic Med Diag](https://github.com/ontogr/agentic-med-diag)**: An Agentic GraphRAG system for medical diagnosis. It ingests medical literature, extracts clinical knowledge into a knowledge graph with hierarchical communities, and answers diagnostic questions through multi-strategy retrieval and a plan, research, and verify loop.
- **[OntoGr Agent Memory](https://github.com/ontogr/ontogr-agent-memory)**: An open source Python library that stores what an agent learned, where it learned it, and when it was true. Agents write source texts as episodes, the library stores each statement as a claim, derives facts from the claims, and returns a budgeted context block for an answering model.
- **[BioThink](https://github.com/avnlp/biothink)**: Self-reflective question answering for biomedical reasoning, with GRPO fine-tuning via QLoRA and Unsloth.
- **[RAG-Model-Training](https://github.com/avnlp/rag-model-training)**: Training code that reproduces paper methods to fine-tune LLMs via SFT and GRPO for adaptive retrieval, corrective evaluation, query refinement, self-reflection, and agentic search.
- **[GRPO](https://github.com/avnlp/grpo)**: Compared four implementations of GRPO from scratch, each demonstrating a different approach to the core algorithm while sharing common principles.
- **[LLM-Finetuning](https://github.com/avnlp/llm-finetuning)**: Advanced LLM fine-tuning techniques with composable correctness and format rewards, built on TRL, PEFT, and Unsloth.
- **[LLM Rankers](https://github.com/avnlp/rankers)**: Implemented Pairwise, Setwise and Listwise ranking techniques and released modular ranker components for the Haystack LLM framework. All rankers use Structured-Generation and Pydantic validation for robust zero-shot LLM ranking. · [Paper](https://github.com/avnlp/rankers/blob/main/paper/rankers.pdf)
- **[Pairwise Ranking Prompting (PRP)](https://github.com/avnlp/prp)**: Implemented Pairwise Ranking Prompting with three sorting strategies: all-pair, HeapSort, and sliding window.
- **[DSPy Optimization](https://github.com/avnlp/dspy-opt)**: A RAG pipeline optimization framework using DSPy.
- **[Rankers and RRF Techniques](https://github.com/avnlp/rrf)**: Evaluated ranking models in conjunction with Reciprocal Rank Fusion for fusing results from hybrid retrieval pipelines. · [Paper](https://github.com/avnlp/rrf/blob/main/paper/rankers_rrf.pdf)
- **[LLM Blender](https://github.com/avnlp/llm-blender)**: An ensembling framework that maximizes LLM performance via pairwise ranking. · [Paper](https://github.com/avnlp/llm-blender/blob/main/paper/llm_blender.pdf)
- **[Financial Dashboard](https://github.com/vrunm/Financial_Dashboard)**: A dashboard that puts market data and company filings in one place. Any company that files 10-K and 10-Q reports with the SEC can be loaded and searched. · [Live app](https://vrunm-financial-dashboard-app-05vytr.streamlit.app/)
- **[Legal GraphRAG](https://github.com/vrunm/legal-graphrag)**: A Streamlit app for a first-pass review of contracts. It compares a set of contracts, flags clauses, traces cross-references, and checks quoted sources against the contract text. It supports a lawyer's review and is not legal advice. · [Live app](https://legal-graphrag-fjtad4tfdwruyikmyze7j5.streamlit.app/)
- **[Index Paper Desk](https://github.com/vrunm/trading-desk)**: A Streamlit app for paper trading and simulation on world stock indices. It tests strategies with trading costs included, stress tests them on simulated prices, and enforces risk limits in code. · [Live app](https://trading-desk-z2ikvzfrgw8utl46bmjmhb.streamlit.app/)
- **[Bike Sharing Demand](https://github.com/vrunm/Bike_Sharing_Demand)**: Live station availability and demand estimates for docked bike sharing in 82 European cities, with an exploratory analysis of rentals in Washington, D.C. · [Live app](https://vrunm-bike-sharing-demand-europeapp-aq6xgf.streamlit.app/)
- **[Satellite Image Classification](https://github.com/vrunm/Satellite-Image-Classification)**: A web app for looking at the Earth with public satellite and environmental data: layers on a 3D globe, land cover classification at any point you click, ocean currents, and modelled wildfire risk. · [Live app](https://satellite-image-classification-lnuzthlmfe2sfygo3c8fd8.streamlit.app/)

## Open Source Contributions

- Haystack: [deepset-ai/haystack](https://github.com/deepset-ai/haystack/pulls?q=is%3Apr+is%3Aclosed+vrunm), [deepset-ai/haystack-core-integrations](https://github.com/deepset-ai/haystack-core-integrations/pulls?q=is%3Apr+author%3Avrunm+is%3Aclosed+sort%3Aupdated-desc)
