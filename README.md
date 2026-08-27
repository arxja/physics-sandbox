# ⚛️ Mini Physics Sandbox

> A from-scratch 2D rigid-body physics engine built with TypeScript, React, and Canvas — designed to bridge classical Newtonian mechanics with modern software development.

This project is a hands-on exploration of combining computer code with classic physics concepts. The entire physics engine (collision detection, impulse resolution, constraints, and integrators) is implemented from the ground up, with zero external physics libraries. React is used exclusively for the UI toolbar and HUD, while the Canvas handles high-performance rendering at 60fps.

> [!WARNING]
> This project is **under development**, so some of the concepts might be changed during development.

---

## ✨ Features

- **Newtonian Motion** — Euler integration with gravity, mass, and velocity.
- **Rigid Body Collisions** — Circle-circle and circle-line collision detection with impulse-based resolution (restitution and friction).
- **Interactive Toolbar** — Real-time controls for gravity, spawn radius, bounciness, and clear-all.
- **Mouse Interactions** — Click to spawn, drag to grab, release to throw.
- **Constraints** — Distance joints (ropes / springs) between bodies.
- **Dynamic Environment** — Draw static walls (line segments) to guide physics.
- **Live HUD** — FPS counter and body count displayed on-screen.
- **Visual Feedback** — Velocity-based color mapping (blue → red) for intuitive motion tracking.

---

## 🧰 Tech Stack

| Layer              | Technology                              |
| ------------------ | --------------------------------------- |
| **Build Tool**     | Vite                                    |
| **Language**       | TypeScript                              |
| **UI / Toolbar**   | React (with Leva for debug controls)    |
| **Rendering**      | HTML5 Canvas 2D Context (via `useRef`)  |
| **Physics Engine** | 100% Pure TypeScript (no external libs) |
| **Testing**        | Vitest                                  |
| **Performance**    | Stats.js / GameStats                    |

---

## 🗺️ Development Roadmap

The project follows a strict 6-phase roadmap to ensure incremental, working milestones:

1. **Phase 0 – Scaffolding** — Vite setup, folder structure, `requestAnimationFrame` loop.
2. **Phase 1 – Renderer** — `Vec2`, `Body` class, Canvas renderer draws static circles.
3. **Phase 2 – Motion** — Euler integration, ground/wall collision with restitution.
4. **Phase 3 – Toolbar** — React UI with gravity slider, spawn radius, spawn-on-click, clear button.
5. **Phase 4 – Collisions** — Circle-circle detection + impulse resolution with positional correction.
6. **Phase 5 – Interaction** — Mouse picking, dragging with spring constraint, throwing.
7. **Phase 6 – Environment** — Drawable walls, distance joints, HUD, visual polish.

---

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or later)
- npm or pnpm

### Installation

```bash
git clone https://github.com/arxja/physics-sandbox.git
cd physics-sandbox
npm install
```

## Development

```bash
pnpm/npm run dev
```

Visits `http://localhost:5173` to open the sandbox.

## 🏗️ Project Architecture

```text
src/
├── engine/                # Pure TypeScript — no React imports
│   ├── core/
│   │   ├── Vec2.ts        # Vector math utilities
│   │   ├── Body.ts        # Rigid body definition
│   │   └── World.ts       # Physics world (integrator, collision solver)
│   ├── forces/
│   │   └── Gravity.ts     # Force generators
│   ├── collision/
│   │   ├── Detection.ts   # Circle-circle / circle-line
│   │   └── Resolution.ts  # Impulse-based response
│   └── constraints/
│       └── DistanceJoint.ts
├── renderers/
│   └── CanvasRenderer.ts  # Reads engine state, draws to canvas
├── hooks/
│   └── usePhysicsLoop.ts  # requestAnimationFrame loop with useRef
├── components/
│   ├── Toolbar.tsx        # React UI (sliders, buttons)
│   └── Sandbox.tsx        # Canvas wrapper
└── main.tsx
```
