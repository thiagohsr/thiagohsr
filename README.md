# Hi, I'm Thiago Ramos 👋

Applied AI and full-stack engineer with 15+ years building production web and mobile products. Currently a **Software Engineer** at [Constellation Automotive Group](https://www.constellationautomotive.com/), working on the React Native app of BCA Europe, and building multi-agent systems with LangGraph, FastAPI and Langfuse.

- 📍 Coimbra, Portugal
- 💼 Currently: Software Engineer @ Constellation Automotive Group Tech hub (mobile frontend)
- 🌱 Completed the [Agentic AI Nanodegree](https://www.udacity.com/certificate/e/f85dcd32-a7b0-11f0-8b24-a389817a8fa6) (Udacity): agentic workflows, multi-agent systems and LLM orchestration
- 🧭 Interested in **Applied AI / Forward Deployed Engineer** roles, where sitting close to a real problem and owning it end-to-end matters, as well as **full-stack roles building AI-driven product features**
- 🌐 Professional presentation: [thiagoramos.interfacesdigitais.com.br](https://thiagoramos.interfacesdigitais.com.br)
- 📫 thiagoramos@gmail.com · [LinkedIn](https://linkedin.com/in/thiagohsramos)

## What I'm building

**[RoleSignal](https://rolesignal.interfacesdigitais.com.br/)**: a personal project for real-time job-to-candidate fit analysis, live on AWS. A validation gate plus a 4-agent LangGraph chain handles requirements extraction, scoring, gap analysis and interview assessment, with JSON as the contract between agents, and each agent's output streams to an on-screen graph over WebRTC Data Channels. It runs self-hosted Ollama with an OpenRouter fallback, serves prompts from Langfuse's Prompt Hub, and evaluates the agents with a golden dataset, schema validation and Langfuse scores. The AWS setup is provisioned with Terraform and deployed through GitHub Actions.

I write the specs, review every change, and make the architecture calls myself, while an AI coding agent does a lot of the implementation. Knowing what to specify and what to check closely is part of what I'm working to get better at.

**[GraphCoach](https://graphcoach.interfacesdigitais.com.br/)**: a study coach built for the Graph Hacks 2026 hackathon (WeMakeDevs), whose memory is a FalkorDB knowledge graph. You play fill-in-the-blank puzzles, each answer updates your mastery of the concepts involved, and a Coach agent walks the graph from a weak concept back through its prerequisites to recommend the next puzzle. Every decision is stored with its evidence, so "Why this?" shows the exact graph path the agent followed. [Demo video](https://www.youtube.com/watch?v=__oNbtAP77M) · [Hackathon certificate](https://www.wemakedevs.org/certificates/PWV3AB56PA)

## Tech Stack

**Frontend & Mobile**
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![React Native](https://img.shields.io/badge/-React%20Native-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=next.js&logoColor=white)

**Backend & AI**
![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/-LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/-LangGraph-1C3C3C?style=flat-square&logo=langgraph&logoColor=white)
![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![NestJS](https://img.shields.io/badge/-NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**Testing**
![Jest](https://img.shields.io/badge/-Jest-C21325?style=flat-square&logo=jest&logoColor=white)
![Cypress](https://img.shields.io/badge/-Cypress-17202C?style=flat-square&logo=cypress&logoColor=white)

Also worked with AWS, Azure, Docker, GraphQL and MongoDB across various roles, with Kubernetes at Dasa, and with Terraform while building RoleSignal.

## A few things I've worked on

- **BCA Europe:** part of the team modernising the React Native auction app, with the New Architecture, Expo SDK and React Navigation v7 upgrades and React 19 readiness. Also built Claude Code agents that work with the Azure DevOps board and review pull requests
- **TeamEx / Clipboard Health:** part of the small team that built LogCare, a healthcare voice notes app. Worked on the LangGraph and FastAPI agent backend, the NestJS core and the React Native app
- **CI&T:** part of the team on the Inditex project, improving loading times on a React.js dashboard with high-density data filtering
- **Tamanna.com:** part of the e-commerce team working across React Native, a GraphQL BFF and Next.js, including AI in product search and a CDN strategy on Cloudflare and Azure
- **Present Technologies / Farfetch:** part of the team delivering luxury e-commerce, including guest checkout for Christopher Kane and features for Harrods, Mackintosh, Neil Barrett and JW Anderson
- **Dasa:** led a team of five delivering exam results to doctors. We cut list loading from 7-13 s to 500-800 ms by moving queries from Oracle to MongoDB, and hardened access control on patient results
- **Magazine Luiza:** part of the team that built the checkout in React.js in 2015, handling 2M+ daily visits
