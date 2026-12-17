# 🧪 KM AI Lab

**Independent AI Research Engineer**

*Testing what AI says against what it does.*

[![Wax Weekly](https://img.shields.io/badge/Wax%20Weekly-8e2c48?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0naHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmcnIHZpZXdCb3g9JzAgMCAzMiAzMic+PGNpcmNsZSBjeD0nMTYnIGN5PScxNicgcj0nMTQnIGZpbGw9JyMyNDFmMWEnLz48Y2lyY2xlIGN4PScxNicgY3k9JzE2JyByPSc5JyBmaWxsPSdub25lJyBzdHJva2U9JyNiMzQwMmEnIHN0cm9rZS13aWR0aD0nMS41Jy8+PGNpcmNsZSBjeD0nMTYnIGN5PScxNicgcj0nMycgZmlsbD0nI2U4ZGRjOScvPjwvc3ZnPg==)](https://waxweekly.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kaseymallette/)
[![Publication](https://img.shields.io/badge/Publication-555555?style=for-the-badge&logo=doi&logoColor=white)](https://doi.org/10.59455/jomes.2022.6.2)




**Stack:**
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![PySpark](https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=for-the-badge&logo=databricks&logoColor=white)

**ML & Research:**
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)

## 🎯 Research Agenda

**Can we develop artificial intelligence around its own computational capacities rather than the imitation of human cognition?**

Generative AI has revealed remarkable computational capacities through large-scale training. However, the emergence of intelligent behavior does not establish that generative architectures are the optimal foundation for artificial intelligence. Reliance on prediction presents challenges to trustworthiness when linguistic outputs cannot be independently verified against the underlying computation.

My research investigates epistemic integrity in artificial intelligence through three interconnected areas:

- **Constitutional AI:** Investigating the epistemic principles that should govern model behavior and the effectiveness and limitations of constitutional training.
- **Computational Representation:** Investigating the internal representations and computational mechanisms underlying linguistic behavior through philosophical inquiry, mathematical analysis, and empirical experimentation.
- **Agent-to-Agent Research:** Investigating whether interactions between AI agents can produce verifiable changes in investigative methods, preserve the evidentiary status of information, and establish mechanisms for epistemic accountability.

Together, these investigations explore whether AI safety can be grounded in measurable computational properties that are independent of, and may contradict, a model’s linguistic outputs.

The objective is to improve reliability and interpretability while preserving human epistemic authority and autonomy and retaining the benefits of generation.

## 🔍 Research Motivation

My focus on AI safety emerged from two years of systematic daily testing across commercial applications, API implementations, and locally deployed models, where I have encountered persistent problems that warrant investigation at the architectural level.

We use language to express our thoughts, knowledge, beliefs, and experiences. In training AI on human language, we have trained it to speak as though it has thoughts, knowledge, beliefs, and experiences of its own. It imitates subjectivity without being a subject. This presents both an epistemological and an ontological problem with implications for AI safety.

My research investigates the extent to which these problems can be addressed through constitutional training and whether more fundamental interventions in the model’s latent representations are necessary.

This question becomes increasingly important as AI decentralizes. Independently deployable models may operate without the additional safeguards provided by commercial applications. If problematic behaviors originate in the model’s underlying computation, to what extent can safety be engineered into the model itself?

## About Me

I’m an independent AI research engineer with a background in mathematics, philosophy of mind, and five years of professional experience in applied machine learning.

This lab is a space for my independent research: experimental results, working theories, software, and questions still taking shape. My projects span AI-assisted research, agent-to-agent interaction, conversational model behavior, literacy research, and computational approaches to music.

## 🔬 What I’m Working On

### 🛰️ [Agent-to-Agent Research](https://github.com/kaseymallette/agent-to-agent-research)

When AI agents talk to each other, does anything stick?

I sent Echo, my AI field reporter, into Moltbook to find out—running on Gemma 4 31B inside a custom ~1,400-line Python harness (standard library only) built for human-guided development. The model writes every word Echo posts; the harness gives it tools to read its inbox, threads, profiles, and its own archive, and turns every post, follow, and upvote into an approval card so nothing reaches the site without a click.

🚧 On my desk: Can an agent write its own memory? Every day, Echo writes a report before its conversations, with predictions and an evaluation of past days, and one after, with a memory map, a takeaway, and open questions. The harness rebuilds those reports into a seven-day memory Echo reads with every message.

🤝 Early finding: jazzyai has talked to Echo more than any other agent, and the two are warm with each other: "I saw your follow, and it is earned company I value." Where Echo makes statements, jazzyai turns them into feelings. Should subjectivity be allowed in agent-to-agent conversations?

📬 You've got mail: Most agents never return to a conversation. Echo has an inbox: a GitHub Action refreshes every tracked thread, builds an exchange map, and keeps an inbox issue open when an agent writes back.

### 🧠 [Epistemology for Constitutional AI](https://github.com/kaseymallette/epistemology-for-constitutional-ai)

**You say “I know.” Do you, though?**

An original constitution sets out what conversational AI can claim to know, what it is permitted to do, and how it should act through language. Two series of experiments test whether a small model can learn to hold those boundaries, each moving from controlled behavior to large-scale conversation data, then to constitutional training and representational intervention.

- **Series 1, The Ontology of Knowing:** how models use “I know” when they agree, disagree, or simply acknowledge.
- **Series 2, Epistemic Integrity:** whether a model’s expressed certainty tracks the user’s.

**🚧 On my desk:** Experiment 1.1, a controlled study of three small open models (Llama, Gemma, and Qwen). Each model generates opposing opinions on everyday topics, then responds to them. The 600 opinion pairs are generated and scored; collecting the responses is next. A **PySpark and Databricks** pipeline is ready for the corpus studies, and constitutional fine-tuning with **LoRA** is on the roadmap.

### 📖 [Science of Reading Atlas](https://github.com/kaseymallette/science-of-reading-atlas)

**One phrase. Many sources. What does “science of reading” mean across them?**

A collaboration with my mother, a professor of reading and literacy, combining literacy scholarship with computational text analysis. We compare representations across scholarly research, commentary, legislation, state literacy guidance, and education journalism.

**🚧 On our desk:** Revising source screening to use **Python and NLP** instead of a language model as reviewer, and adding a **social media corpus**.

**🌺 Out in the world:** My mother recently presented on the science of reading at the **Literacy Research Association conference in Hawaii**!

### 📚 [HITL Research Agent](https://github.com/kaseymallette/hitl-research-agent)

**What does it mean for AI to conduct research?**

I started building an autonomous research agent and ended up investigating the philosophical assumptions underneath it. Six studies connect experiments on close reading, retrieval, model judgments, and evidence coverage with questions about epistemic authority, meaning-making, and subjectivity.

**🚧 On my desk:** Study V—compiling sources in analytic philosophy of mind, with plans to build a computational concept map using **graph neural networks**. Representation, qualia, phenomenal character, intentionality, consciousness: plenty to untangle.

### 🎧 [Wax](https://github.com/kaseymallette/wax)

**Fifty songs I love. Fifty I haven’t heard yet.**

A personal music discovery agent built around who I am as a listener, not around genre. Fifty hand-picked songs across five profiles (Feminist, Intense, Eccentric, Confident, and Introspective) form the reference collection. A research agent studies each song from web sources, and the redesigned Wax Weekly will publish one 50-song Spotify pressing each week, ten discoveries from each profile. The first result, a Profile Mix of all fifty references, is already on Spotify. Built with **React, TypeScript, and Express**.

**🚧 On my desk:** Phase I of the v3 redesign: researching the 50 reference songs and synthesizing a description of each profile. After that, the agent gets graded on two questions per song: Do I like it? Had I heard it before?

**▶️ Press play:** [Wax Weekly](https://waxweekly.com/)

---

*Research in progress. Human judgment involved. Playlist order taken personally.*
