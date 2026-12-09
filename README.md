<p align="center">
  <img src="assets/alice-logo.webp.webp" alt="ALICE logo" width="190" />
</p>

<h1 align="center">ALICE</h1>

<p align="center">
  <strong>Artificial Labile Intelligent Cybernated Existence</strong>
  <br />
  One place for intelligence, tools, and action.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Project-ALICE-8A2BE2?style=for-the-badge" alt="Project ALICE" />
  <img src="https://img.shields.io/badge/Status-Active%20Development-orange?style=for-the-badge" alt="Active development" />
  <img src="https://img.shields.io/badge/Organization-VYRON-black?style=for-the-badge" alt="VYRON" />
</p>

<p align="center">
  <a href="#what-is-alice">What is ALICE?</a> ·
  <a href="#our-vision">Our vision</a> ·
  <a href="#what-were-building">What we're building</a> ·
  <a href="#how-alice-is-designed-to-work">How it works</a> ·
  <a href="#development">Development</a> ·
  <a href="#project-status">Project status</a>
</p>

---

## What is ALICE?

People use different AI tools for different jobs: one for writing, another for coding, another for research, and others for voice, creativity, and productivity.

**ALICE is being built to bring these capabilities together in one place.**

Instead of making people choose and switch between separate AI applications, ALICE aims to connect different AI models, tools, and services through one unified experience. You explain what you want to do, and ALICE is designed to help find the right way to do it.

ALICE is more than a chat interface. Its long-term goal is to understand requests, work with information, use tools, coordinate AI capabilities, and help complete useful tasks.

## Our vision

We believe the future of AI is not about having hundreds of separate applications. It is about having one intelligent system that can bring the right capabilities together when they are needed.

A single AI model does not have to do everything. Different models and tools have different strengths. ALICE is being designed to connect those strengths and make them work together behind one simple interface.

Another central part of this vision is to reduce how much raw model capability a task requires. We want ALICE's architecture to help smaller, more affordable models handle work that would otherwise demand a much larger model. Through planning, orchestration, tools, specialist agents, shared context, and result verification, ALICE aims to close the quality gap while reducing the cost and time needed to complete tasks.

This does not mean a small model will always match a frontier model on every task. The goal is to make the overall system more capable than the model working alone, and to use stronger models selectively when a task genuinely needs them.

We want interacting with AI to feel natural. People should be able to type, speak, listen, create, and work alongside the system—not just send messages and receive answers.

Our goal is to make advanced AI more accessible, adaptable, and useful in everyday life.

<p align="center">
  <strong>We are not building another chatbot. We are building a place where you don't have to find a different AI for every task. You simply have ALICE.</strong>
</p>

## What we're building

ALICE is planned as a growing AI ecosystem. These are the main areas we want to bring together.

### One place for different AI models

Connect multiple models and providers through a common experience.

- Choose models based on the task.
- Connect different AI providers.
- Route work to suitable models and services.
- Use resources with cost and capability in mind.
- Keep the experience consistent as providers change.

### Capability amplification: more from smaller models

A major ALICE objective is to make the complete AI system—not just the underlying model—responsible for the quality of the result.

A smaller model may struggle when asked to solve a complex task in one step. ALICE is being designed to support it with a structured environment around the model:

- **Task decomposition:** break complex requests into smaller, manageable steps.
- **Intelligent routing:** send each step to a model suited to its difficulty, capability, and cost.
- **Tool use:** let models retrieve information, run operations, inspect files, and use external capabilities instead of relying only on what they remember.
- **Specialist agents:** delegate focused parts of a task to agents with the right instructions and tools.
- **Shared context and memory:** provide the information each step needs without repeatedly sending irrelevant context.
- **Verification and correction:** inspect outputs, detect errors where possible, and retry or revise weak results.
- **Model collaboration:** combine the work of multiple models when that is more effective than relying on one model.

The objective is to achieve output quality approaching that of much larger models on suitable tasks, while using less expensive resources and reducing unnecessary processing time. Stronger models can still be used for difficult steps when needed.

This is a core research and engineering direction for ALICE. Comparable quality, lower cost, and faster completion are goals to measure and improve—not guaranteed results for every model or task.

### Help with real work

Move beyond answers and support users as they work toward a result.

- Research topics and organize information.
- Read and work with documents and files.
- Help write, understand, and improve code.
- Support software and website development.
- Connect tools that can carry out tasks.

### Tools, agents, and automation

Give ALICE ways to work with external tools instead of relying only on text generation.

- Use tools and connected services.
- Break larger requests into smaller steps.
- Coordinate specialized AI agents.
- Support browser and computer workflows.
- Track work and report the results.

### Memory and knowledge

Help conversations make use of relevant information and context.

- Retrieve information from documents and knowledge sources.
- Use context across a task.
- Support retrieval-augmented generation (RAG).
- Build useful memory and knowledge features over time.

### Voice and visual interaction

Make AI interaction feel more natural than typing alone.

- Speech recognition and spoken responses.
- Real-time voice conversations.
- Image understanding and generation.
- Video-related capabilities.
- An interactive 3D avatar and visual expressions.

*These are development goals. Not every capability listed here is available today.*

## How ALICE is designed to work

The idea is simple: users describe the outcome they want, while ALICE coordinates the capabilities needed to help achieve it. The model is one part of the system; the surrounding orchestration and execution layer helps turn its capabilities into useful work.

A planned task flow looks like this:

1. **Understand** — identify what the user wants and any important requirements.
2. **Plan** — split a larger request into clear steps.
3. **Choose** — select suitable models, tools, agents, or services for each step, considering capability and cost.
4. **Work** — carry out the steps, using tools and specialist capabilities where useful.
5. **Check** — review outputs, detect problems where possible, and correct or delegate weak steps.
6. **Deliver** — show the user the result and explain what was completed.

This approach is intended to make smaller models more useful on complex tasks by giving them structure, context, tools, and support. The exact process will depend on the task. The aim is to keep the experience simple even when the work behind it is complex.

## The ALICE experience

We are developing two main ways to interact with ALICE.

### Chat

The central workspace for everyday interaction.

It is intended to bring together conversations, research, files, development help, and tool-assisted work in one interface.

### Live

A planned real-time experience focused on voice and visual interaction.

The longer-term direction includes natural voice conversations, speech recognition and generation, and an interactive 3D avatar.

## Development roadmap

The roadmap describes the direction of the project. Features will be added and marked as they are implemented and tested.

| Stage | Focus | Direction |
|---|---|---|
| 1 | Platform foundation | Application, interface, identity, and core user experience |
| 2 | AI connections | Models, providers, routing, and context |
| 3 | Capability amplification | Task decomposition, cost-aware routing, model collaboration, and output verification |
| 4 | Tools and agents | Tool use, specialist agents, and coordinated workflows |
| 5 | Development and automation | Coding support, project workflows, and computer interaction |
| 6 | Voice and visual experience | Speech, real-time interaction, and 3D avatar |
| 7 | Expanded capabilities | More multimodal tools and creative workflows |

## Technology

ALICE is being developed as a modular application. The current repository includes a React-based frontend and a Node.js backend, with supporting services for data, search, and retrieval.

| Area | Technology |
|---|---|
| Frontend | React |
| Backend | Node.js |
| Main database | MongoDB |
| Search | Meilisearch |
| Vector storage | PostgreSQL with pgvector |
| Local infrastructure | Docker Compose |
| Version control | Git and GitHub |

The architecture and technology choices may change as the project grows.

## Running ALICE

You can run ALICE in either of two ways. Choose the setup that matches how you want to work.

- **Docker setup:** Run the application and its supporting services in containers. This is the simpler option if you want to start the stack without running the Node.js services directly on your machine.
- **Local development setup:** Run the frontend and backend from the source code on your machine. You can still use Docker for databases and other supporting services.

### Option 1: Run with Docker

#### Requirements

- [Git](https://git-scm.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) with the Docker Compose plugin

#### Get the source

```bash
git clone https://github.com/brainbridge2728-gif/ALICE.git
cd ALICE
```

#### Configure the environment

Create your local environment file from the example:

```bash
cp .env.example .env
```

On Windows PowerShell, use:

```powershell
Copy-Item .env.example .env
```

Open `.env` and review the settings required by your setup. Add your own provider API keys and secrets where needed. Do not share the file or commit it to Git.

#### Start the application

```bash
docker compose up -d
```

Check the services:

```bash
docker compose ps
```

Open the application at the address and port configured by the repository's environment and Docker Compose files. In the standard development configuration, the main application is commonly available at:

```text
http://localhost:3080
```

To view container logs:

```bash
docker compose logs -f
```

To stop the containers without deleting stored database data:

```bash
docker compose down
```

**Important:** Do not add `-v` to the `docker compose down` command unless you intentionally want to remove Docker volumes and the data stored in them.

### Option 2: Run from source (local development)

Use this option if you want to work directly on the frontend or backend code.

#### Requirements

- [Git](https://git-scm.com/)
- [Node.js](https://nodejs.org/) and npm (use the version specified in `.nvmrc` when possible)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) for the supporting services if you are not using remote services

#### Get the source and install dependencies

```bash
git clone https://github.com/brainbridge2728-gif/ALICE.git
cd ALICE
npm ci
```

Build the frontend and its shared packages:

```bash
npm run frontend
```

#### Start supporting services

If your backend uses the repository's local MongoDB, Meilisearch, vector database, and RAG services, start those services with Docker Compose:

```bash
docker compose up -d mongodb meilisearch vectordb rag_api
```

If you already have compatible services running elsewhere, you can use those instead by configuring the relevant values in your local environment file.

#### Run the backend locally

In one terminal, from the repository root:

```bash
npm run backend:dev
```

Keep this terminal open while you use the application. The backend uses the settings in your local environment file.

#### Run the frontend locally

Open a second terminal, go to the repository root, and run:

```bash
npm run frontend:dev
```

Open the URL printed by Vite. With the current development configuration, it is usually:

```text
http://localhost:3090
```

The frontend development server proxies API requests to the backend configured in the environment. If you are only changing the UI, you can run the frontend by itself, but API-dependent features such as login and chat need a reachable, compatible backend.

### Which setup should you choose?

| Your goal | Recommended setup |
|---|---|
| Start the application without running Node.js services directly | Docker |
| Develop or modify the frontend | Local frontend; connect it to a reachable backend |
| Develop or modify the backend | Local backend with supporting services |
| Work on both frontend and backend | Local frontend + local backend; Docker for supporting services |

### Development notes

- Commands should be run from the repository root unless stated otherwise.
- Keep API keys, passwords, tokens, and other private values in your local environment file. Never commit secrets to Git.
- Do not delete Docker volumes when stopping the application unless you intend to erase the data stored in them.
- The exact services and ports depend on the repository's current Compose and environment configuration.

## Project status

ALICE is in active development. The current work focuses on the application foundation and the ALICE user experience. The broader intelligence, automation, voice, and avatar capabilities are being developed as longer-term goals.

We will update this README as features become available and have been tested. Planned features should not be treated as released functionality.

## Organization

**VYRON**  
Project ALICE

[View the ALICE repository](https://github.com/brainbridge2728-gif/ALICE)

## License and acknowledgements

ALICE uses open-source software and third-party components. Their original licenses, copyright notices, and required acknowledgements must be respected.

See the repository's `LICENSE` file and the relevant third-party notices for details.

---

<p align="center">
  <strong>ALICE</strong>
  <br />
  Artificial Labile Intelligent Cybernated Existence
  <br /><br />
  Built under <strong>VYRON</strong>
</p>
