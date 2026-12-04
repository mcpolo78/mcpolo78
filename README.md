# Salut, moi c'est Marc 👋

<div align="center">

### Développeur fullstack React · Node.js · TypeScript, et agents IA

*Des interfaces React accessibles et testées, l'API et la base derrière, et des agents IA branchés sur de vraies données, évalués et sous contrôle humain (LangGraph, MCP, RAG).*

[**Portfolio**](https://marcchesnel.com) · [**LinkedIn**](https://www.linkedin.com/in/marc-che/) · [**Projets**](https://marcchesnel.com/#projets)

</div>

---

## ⭐ Projet phare : Agent de support IT

**Un agent qui traite les tickets de support de bout en bout** : il qualifie le ticket, retrouve la procédure, répond ou escalade, et attend la validation d'un technicien avant toute action sensible.

<p align="center">
  <a href="https://agent-support.marcchesnel.com">
    <img src="img/agent-support-it.webp" alt="Agent de support IT : file de tickets, étapes de l'agent, action sensible en attente de validation et banc d'évaluation" width="760">
  </a>
</p>

- ⏸️ **Validation humaine** : le graphe **LangGraph** se met en pause sur les actions sensibles, le serveur **MCP** exige un jeton de validation à usage unique
- 🔎 **RAG hybride** : pgvector + plein texte (fusion RRF), citations vérifiées ; données personnelles masquées avant le modèle, injections de prompt escaladées
- 🧪 **Évalué en continu** : banc de 50 cas dans la CI GitLab (100 % de bonnes décisions, 97 % de fidélité avec gpt-4.1-mini)
- ☁️ **Déployé** : API FastAPI sur Azure Container Apps, front React 18 / TypeScript sur Azure Static Web Apps

`Python` `FastAPI` `LangGraph` `MCP` `pgvector` `Azure OpenAI` `React` `TypeScript` `GitLab CI`

👉 [**Démo**](https://agent-support.marcchesnel.com) · [Code (GitLab)](https://gitlab.com/mcpolo/agent-support-it)

---

## 🚀 Autres projets en avant

### Radar IA : ce que les IA génératives disent d'une marque

Collecte quotidienne planifiée (24 questions posées à Mistral, Gemini et Llama), extraction des marques citées et des sources, tonalité jugée par un LLM. Score de visibilité et part de voix sur un tableau de bord Next.js, et un **serveur MCP** à 5 outils.
`Python` `Next.js 15` `TypeScript` `Prisma` `PostgreSQL` `MCP` `GitHub Actions`

👉 [Démo](https://radar-ia-demo.vercel.app) (démo d'apprentissage, historique simulé)

### Ronde : interventions terrain, même sans réseau

Back-office Next.js, app React Native (Expo) hors ligne pour les techniciens, API GraphQL commune. File d'opérations rejouée sans doublon au retour du réseau, règles métier partagées, audit WCAG 2.2 AA et E2E Playwright dans la CI. API 8,7× plus rapide sous charge après optimisation PostgreSQL.
`Next.js` `React Native` `GraphQL` `PostgreSQL` `Playwright`

👉 [Démo](https://ronde-app.vercel.app) · [Code](https://github.com/mcpolo78/ronde)

### Copilote portefeuille : un assistant IA branché sur des données métier par MCP

Un assistant qui interroge un portefeuille de crédits via un serveur **MCP** écrit sans dépendance (JSON-RPC 2.0, HTTP et stdio). Chaque appel d'outil est affiché : aucun chiffre inventé.
`Angular` `Node.js` `MCP` `Mistral AI`

👉 [Démo](https://portefeuille-ia-demo.vercel.app) · [Code](https://github.com/mcpolo78/portefeuille-ia-demo)

---

## 🛠️ Stack

**Front-end**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![three.js](https://img.shields.io/badge/three.js-000000?style=for-the-badge&logo=three.js&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

**Tests et qualité**

![Jest](https://img.shields.io/badge/Jest-C21325?style=for-the-badge&logo=jest&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

**IA et agents**

![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=anthropic&logoColor=white)
![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Mistral AI](https://img.shields.io/badge/Mistral_AI-FA520F?style=for-the-badge&logo=mistralai&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)

**Back-end et déploiement**

![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=for-the-badge&logo=graphql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

Je travaille en Scrum, avec Git (GitHub, GitLab), revue de code et Claude Code au quotidien.

---

## 🎨 Autres projets

**Expérience professionnelle**

| Projet | Description | Liens |
|---|---|---|
| **Mapbrain** (freelance) | Plateforme d'apprentissage par IA : cours, carte mentale et quiz générés depuis un PDF, un audio ou une vidéo (React 19, Next.js 15, React Flow) | [Site](https://www.mapbrain.ai) |
| **VineCore** (CDI) | SaaS de suivi sanitaire du vignoble (environ 100 utilisateurs), avec un modèle d'IA de vision qui reconnaît les maladies de la vigne (React, Next.js, Python, GCP) | [Démo reconstituée](https://vinecore-demo.vercel.app) |

**Pour des clients**

| Projet | Description | Liens |
|---|---|---|
| **Granulo** | Devis instantané de granulats livrés sur chantier, cache Redis (React, Express, Prisma) | [Démo](https://devis-granulats-demo.vercel.app) |
| **Maquette 3D paramétrique** | Simulateur de rénovation énergétique en 3D (Next.js, React Three Fiber) | [Démo](https://argile-demo.vercel.app) · [Code](https://github.com/mcpolo78/argile-demo) |

**Projets perso**

| Projet | Description | Liens |
|---|---|---|
| **France Hex** | Carte de France en hexagones, 38 couches de données publiques INSEE, IGN et Géorisques (Python, React, deck.gl) | [Démo](https://france-hex.vercel.app) · [Code](https://github.com/mcpolo78/france-hex) |
| **Earth** | Carte animée des vents du globe, reprise modernisée de cambecc/earth (Vite, D3, données NOAA) | [Démo](https://earth-seven-ashy.vercel.app) · [Code](https://github.com/mcpolo78/earth) |
| **Le Plus Grand Quiz de France** | Remake en PWA du jeu TF1 de 2009, sur lequel j'ai travaillé chez KRDS (React, Supabase) | [Jouer](https://quiz-de-france.vercel.app) |
| **DreamExplorer** | Galerie d'images IA, projet de fin de formation 2022 refait en 2026 (Next.js 16) | [Démo](https://dream-explorer.vercel.app) |
| **Movie Trailer** | Films tendance et recherche via l'API TMDB, bande-annonce YouTube en un clic (React) | [Démo](https://movie-trailer-mc.vercel.app) |
| **Blind test** | Extraits musicaux à deviner en 20 s, classements et lien défi (Vue 3) | [Jouer](https://blind-test-mc.vercel.app) · [Code](https://github.com/mcpolo78/blind-test) |

Détails et captures sur mon [portfolio](https://marcchesnel.com/#projets).

---

## 📫 Me contacter

Je suis ouvert aux postes de **développeur fullstack**, **front-end React / TypeScript** ou **AI engineer**.
Le plus simple : [LinkedIn](https://www.linkedin.com/in/marc-che/) ou mon [portfolio](https://marcchesnel.com).
