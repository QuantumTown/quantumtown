# Quantum Town

**Quantum Town** is a believable, visual, Claude-powered multi-agent research dashboard for quantum computing.

It is designed as a polished mission-control style interface where specialized AI agents collaborate on:
- circuit decomposition
- Hamiltonian analysis
- variational optimization
- proof and assumption checking
- noise-aware error mitigation
- experiment planning
- search coordination

This repo is set up so you can drop it directly into GitHub and run it locally.

## What this project is
This is a **frontend prototype** built with:
- React
- TypeScript
- Vite
- Tailwind CSS
- Framer Motion
- Recharts
- Lucide React

It uses **mock data and simulated live updates** to make the dashboard feel alive and credible.

It does **not** call a real Claude API yet. Instead, it frames the agents and orchestration as Claude-powered in the UI so you can use it for demos, concept validation, investor decks, or as the starting point for a real product.

## Core features
- Premium dark-mode mission-control UI
- Visible grid of 8 specialized AI agents
- Each agent shows:
  - role
  - task
  - status
  - confidence
  - context usage
  - latest insight
  - Claude model label
- Collaboration graph showing research handoffs
- Global mission panel with progress and bottlenecks
- Live event timeline with technically plausible updates
- Quantum metrics chart with believable changing values
- Shared workspace / blackboard with evolving notes
- Launch button that starts the research simulation

## Folder structure

```bash
quantum-town/
├── public/
├── src/
│   ├── components/
│   │   ├── AgentCard.tsx
│   │   ├── AgentGrid.tsx
│   │   ├── CollaborationGraph.tsx
│   │   ├── Header.tsx
│   │   ├── MetricsStrip.tsx
│   │   ├── MissionPanel.tsx
│   │   ├── QuantumMetricsChart.tsx
│   │   ├── TimelinePanel.tsx
│   │   └── WorkspacePanel.tsx
│   ├── data/
│   │   └── seed.ts
│   ├── hooks/
│   │   └── useQuantumTownSimulation.ts
│   ├── lib/
│   │   └── utils.ts
│   ├── types/
│   │   └── index.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── styles.css
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
├── tsconfig.json
├── tsconfig.node.json
├── vite.config.ts
└── README.md
```

## How to run locally

### 1. Clone the repo
```bash
git clone https://github.com/your-username/quantum-town.git
cd quantum-town
```

### 2. Install dependencies
```bash
npm install
```

### 3. Start development server
```bash
npm run dev
```

### 4. Build for production
```bash
npm run build
```

### 5. Preview production build
```bash
npm run preview
```

## How the simulation works
The simulation is controlled inside:

```bash
src/hooks/useQuantumTownSimulation.ts
```

This hook:
- starts idle
- activates when the user clicks **Launch Research Run**
- updates agents every few seconds
- changes statuses and tasks by role
- increases mission progress gradually
- appends timeline events
- updates workspace notes
- grows the chart with fresh metric points

The behavior is designed to feel coherent rather than random.

## Main files explained

### `src/App.tsx`
The top-level dashboard layout.
It composes all major panels and sections.

### `src/data/seed.ts`
Contains the initial mock data:
- agent roster
- mission state
- initial metrics
- initial timeline events
- initial workspace notes

### `src/hooks/useQuantumTownSimulation.ts`
The live simulation engine.
This is the best place to customize agent behavior and timeline realism.

### `src/components/`
Contains the visible UI panels.
Each major dashboard section is split into its own component for easier editing.

### `src/types/index.ts`
Shared TypeScript interfaces for the dashboard state.

### `src/lib/utils.ts`
Small UI helpers and class mapping helpers.

## How to customize it

### Change the agents
Edit:
```bash
src/data/seed.ts
```
You can rename agents, swap specialties, or add more roles.

### Change the dashboard copy
Edit the header and panel text in:
- `src/components/Header.tsx`
- `src/components/MissionPanel.tsx`
- `src/data/seed.ts`

### Change the visual style
Edit:
- `src/styles.css`
- `tailwind.config.js`
- the Tailwind classes inside components

### Make it more “real”
Good next steps:
- connect to Anthropic's Claude API
- stream real agent outputs
- persist runs to a database
- add authentication
- save research sessions
- store event history
- add WebSocket updates
- make the graph interactive
- add more charts and quantum-specific telemetry

## How to connect real Claude later
Right now the app is UI-only.
To make it real, you would typically:

1. add a backend service
2. create orchestrated agent prompts for each role
3. call Claude for each specialized agent
4. capture outputs and confidence heuristics
5. store and stream updates back to the UI
6. replace the simulated timeline with real agent events

A possible future architecture:
- **frontend**: this React app
- **backend**: Node/Express, Next.js API routes, or Python/FastAPI
- **LLM orchestration**: Claude per agent role
- **state storage**: Postgres / Redis
- **live transport**: WebSockets or SSE

## GitHub upload instructions
If you want to upload this manually:

```bash
git init
git add .
git commit -m "Initial Quantum Town dashboard"
git branch -M main
git remote add origin https://github.com/your-username/quantum-town.git
git push -u origin main
```

## Suggested repo description
**Quantum Town is a Claude-powered multi-agent dashboard prototype for believable quantum computing research orchestration.**

## Suggested README badge section
You can add badges later for:
- React
- TypeScript
- Vite
- Tailwind
- Claude-powered concept prototype

## Notes
- This repo is intentionally demo-friendly.
- It is visually strong enough for early product storytelling.
- The technical language is written to feel research-grade without claiming impossible breakthroughs.
- The “Claude” framing is UI-level branding and concept scaffolding until you wire in real APIs.

## License
Use any license you prefer for your GitHub repo, such as MIT.
