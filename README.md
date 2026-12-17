# PNTHR DGTL

A live onchain terminal for crypto and markets — radar, multi-chain DEX
views, stocks heatmap, NFTs, treemap, signals, news, and WalletDNA,
in a black/white terminal UI with money-green accents.

Live deployment: https://emergent-matrix.vercel.app
Product home: https://pnthr.xyz

## Stack

- Next.js 16 + React 19 + TypeScript
- Three.js for 3D surfaces, Zustand for state
- Privy for wallet auth, Tailwind CSS 4
- Electron shell for the Windows desktop build

## Run it

```bash
npm install
npm run dev        # web dev server
npm run build      # production build
npm run start      # serve the production build
npm run lint
```

Desktop:

```bash
npm run desktop:dev     # Electron against the dev build
npm run desktop:build   # build + bundle standalone + Windows installer
```

Copy `.env.example` to `.env.local` and fill in your own keys before
running — no keys are committed to this repo.

## Status

Active development. Hunter and Apex tiers gate the deeper terminal
surfaces; the public surfaces stay open.

© 2026 PNTHR DGTL. All rights reserved.
