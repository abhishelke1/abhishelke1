<p align="center">
  <img src="./assets/signal.svg" width="100%" alt="Abhishek Shelke · AI engineer, full stack developer and IoT builder" />
</p>

<p align="center">
  <a href="https://abhishelke1.github.io/Portfolio-BY-Abhishek-Shelke/"><img width="32%" src="./assets/portfolio.svg" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/abhishek-shelke-7b2830287/"><img width="32%" src="./assets/linkedin.svg" alt="LinkedIn" /></a>
  <a href="mailto:abhishelke42161@gmail.com"><img width="32%" src="./assets/email.svg" alt="Email me" /></a>
</p>

I use machine learning to estimate how many flights a jet engine has left. My latest project asks a different question. **What happens when several AI agents share one bad memory?**

## RECALL AI · A 20-second challenge

An AI agent saved the wrong vendor ID in shared memory. You’ve fixed the original record. **Which decisions would you replay?**

<img src="./assets/incident.svg" width="100%" alt="Decision A used the wrong ID directly. B used a copy of it. C retrieved it but ignored it." />

Pick an answer to see what happens.

<details>
<summary><b>A only</b></summary>

A definitely needs a replay. There’s a second trail, though. B used a copy made before the correction, so its input is still wrong.

</details>

<details>
<summary><b>A and B</b></summary>

**That’s the pair.** A used the bad ID directly and B inherited it through a copy. C saw the ID but based its decision on other evidence. You can leave C alone.

In the [full demo](https://github.com/abhishelke1/RecallAI/blob/main/DEMO_GUIDE.md), seven decisions qualify for review. Six get new versions and one stays on hold.

</details>

<details>
<summary><b>All three</b></summary>

That catches both affected decisions, but C did nothing with the bad ID. RECALL records what an agent retrieved separately from what it used, so you can skip C.

</details>

[Explore RECALL AI →](https://github.com/abhishelke1/RecallAI)

## More projects

<p align="center">
  <a href="https://github.com/abhishelke1/Predictive-Maintenance-System-for-Industrial-Equipment"><img width="32%" src="./assets/engine.svg" alt="Predictive maintenance · XGBoost and FastAPI" /></a>
  <a href="https://github.com/abhishelke1/AI-Document-Analyst"><img width="32%" src="./assets/documents.svg" alt="AI Document Analyst · LangChain and ChromaDB" /></a>
  <a href="https://github.com/abhishelke1/SkillSync-AI"><img width="32%" src="./assets/skills.svg" alt="SkillSync AI · React, FastAPI and Llama" /></a>
</p>

- [Engine Life](https://github.com/abhishelke1/Predictive-Maintenance-System-for-Industrial-Equipment) uses NASA’s simulated turbofan data to estimate how many cycles an engine has left.
- [AI Document Analyst](https://github.com/abhishelke1/AI-Document-Analyst) retrieves relevant PDF passages before answering your question.
- [SkillSync AI](https://github.com/abhishelke1/SkillSync-AI) compares a résumé with a job description and highlights missing skills.

<details>
<summary><b>Inside my toolkit</b></summary>

| What I’m building | Tools I reach for |
| --- | --- |
| Models and data pipelines | Python, pandas, scikit-learn, XGBoost, PyTorch, TensorFlow |
| AI applications | LangChain, ChromaDB, OpenCV, Streamlit |
| APIs, web and mobile | FastAPI, React, Node.js, Kotlin, MongoDB, PostgreSQL |
| Deployment | Docker, Linux, AWS, Git |

</details>

<details>
<summary><b>Watch my contribution graph come alive</b></summary>

<img src="https://raw.githubusercontent.com/abhishelke1/abhishelke1/output/github-contribution-grid-snake-dark.svg" width="100%" alt="A snake moving across my GitHub contribution history" />

</details>

---

**Working on agent memory or predictive maintenance?** [Send me a note](mailto:abhishelke42161@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/abhishek-shelke-7b2830287/).
