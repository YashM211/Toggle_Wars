# Toggle Wars

An interactive feature-flag playground and landing page created for the Toggle Wars hackathon. It demonstrates how application teams can change feature availability and experiment with progressive rollouts without redeploying a frontend.

## Interactive demo

- Enable or disable example feature flags.
- Adjust rollout percentages and simulated traffic.
- Observe the estimated eligible audience and active flags.
- Reset the simulation to its initial state.

The demo runs entirely in client-side React state. It illustrates feature-flag concepts rather than connecting to a live Flagsmith service.

## Tech stack

React, TypeScript, Vite, Tailwind CSS, Framer Motion and Lucide icons.

## Run locally

```sh
git clone https://github.com/YashM211/Toggle_Wars.git
cd Toggle_Wars
npm ci
npm run dev
```

Open the local URL printed by Vite. Build and lint with:

```sh
npm run build
npm run lint
```

## Project structure

- [src/App.tsx](src/App.tsx): page composition.
- [InteractiveDemo.tsx](src/components/InteractiveDemo.tsx): flag state, rollout calculation and simulation.
- [src/components](src/components): feature explanations, architecture, navigation and landing-page sections.

## Scope

A frontend-only educational simulation with responsive layout and animation. Future work could integrate an actual flag-management API, deterministic audience bucketing and automated UI tests.
