# NED 3D DSA Visualizer

Interactive 3D Data Structures & Algorithms visualizer and C++ execution tracer built for **CT-159: Data Structure Algorithms & Applications** at NED University (CS&IT).

Combines a React + Three.js 3D viewport with an in-browser C++ parser/interpreter (`src/engine/`) and a 14-topic CT-159 C++ reference corpus (`cpp_corpus/`).

## Features

- **3D Interactive Viewport**: Visualize arrays, linked lists, stacks, queues, binary trees, heaps, BSTs, AVL trees, and graphs in real time using `@react-three/fiber` and Three.js.
- **In-Browser C++ Tracer**: Step through C++ code execution (`cppParser.ts`, `cppInterpreter.ts`, `traceEngine.ts`) inside a Web Worker (`cppWorker.ts`).
- **CT-159 C++ Corpus**: Reference implementations across 14 syllabus modules in `cpp_corpus/` (see `DSA_CHECKLIST.md`).
- **Automated Test Suite**: Unit and integration tests with Vitest + JSDOM covering the C++ tracer, data structures, and viewport store.

## Tech Stack

- **Frontend**: React 18, TypeScript, Vite 6, Zustand
- **3D Graphics**: Three.js, `@react-three/fiber`, `@react-three/drei`
- **Testing & Linting**: Vitest, JSDOM, ESLint 9

## Prerequisites

- **Node.js** 18+ and **npm**

## Installation & Usage

```bash
# 1. Clone the repository
git clone https://github.com/Ali-HF/ned-3d-dsa-visualizer.git
cd ned-3d-dsa-visualizer

# 2. Install dependencies
npm install

# 3. Start the development server
npm run dev
```

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start Vite development server |
| `npm run build` | Type-check (`tsc -b`) and build for production |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint across the repository |
| `npm test` | Run all Vitest unit & integration tests (`vitest run`) |
| `npm run test:watch` | Run Vitest in watch mode |

## Project Structure

```text
├── cpp_corpus/          # Reference C++ programs (01_arrays_and_searching .. 14_graph_mst_toposort)
├── scripts/             # Corpus generation utilities
├── src/
│   ├── algorithms/      # Visualizable array & data structure algorithms
│   ├── components/      # 3D viewport, controls, and UI components
│   ├── corpus/          # Corpus registry for the UI
│   ├── engine/          # C++ parser, interpreter, web worker, and trace engine
│   ├── state/           # Zustand store (useViewportStore.ts)
│   └── types/           # Trace & AST TypeScript types
├── tests/               # Engine, trace, and viewport tests
└── DSA_CHECKLIST.md     # CT-159 syllabus checklist
```
