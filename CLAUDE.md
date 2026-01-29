# ReceiptBook PWA

## Overview
A mobile-first PWA for scanning, organizing, and tracking receipts. Dark theme with glassmorphism UI.

## Design Analysis

### Screens (5 total)
1. **Home** - Landing page with logo, tagline, features, "Get Started" CTA
2. **Inbox** - 3-column receipt grid, search, FAB button, bottom nav
3. **Scan** - Camera view with scan frame, capture controls
4. **Detail** - Receipt image, amount, dates, tags, collection, remark field
5. **Collection** - Monthly stats, category breakdown, collection cards grid

### Design System
- **Font**: IBM Plex Sans
- **Dark palette**: `#0A0A14`, `#0F0F23`, `#1A1A2E`, `#252542`
- **Accents**: teal `#14B8A6`, cyan `#06B6D4`, blue `#3B82F6`, indigo `#8B5CF6`
- **Effects**: Glass blur, floating orbs, gradient text/buttons

### Components
- GlassCard, GlassButton
- Navigation (Inbox, Scan, Collections)
- Orbis (background decoration)
- Receipt, Card
- TagPill, CategoryBar

## Tech Stack
- React 19 + TypeScript (client components only, no SSR)
- Vite
- Pure CSS (no Tailwind)
- react-icons
- React Router (client-side routing)
- PWA (vite-plugin-pwa)

## Project Structure
```
src/
├── App.tsx
├── App.css
├── main.tsx
├── index.css              # CSS variables, global styles
├── home/
│   ├── Home.tsx
│   ├── Home.css
│   └── Orbis.tsx          # Background decoration
├── inbox/
│   ├── Inbox.tsx
│   ├── Inbox.css
│   └── Receipt.tsx
├── scan/
│   ├── Scan.tsx
│   └── Scan.css
├── detail/
│   ├── Detail.tsx
│   ├── Detail.css
│   └── GlassCard.tsx      # Main usage here
├── collection/
│   ├── Collection.tsx
│   ├── Collection.css
│   └── Card.tsx
└── navigation/
    ├── Navigation.tsx
    └── Navigation.css
```

## Implementation Plan

### Phase 1: Setup
- Initialize Vite + React + TypeScript
- Configure PWA manifest
- Set up CSS variables and global styles
- Add IBM Plex Sans font

### Phase 2: Core Components
- Orbis (in home/)
- GlassCard (in detail/)
- Navigation (in navigation/)

### Phase 3: Screens
- Home (landing)
- Inbox (receipt grid)
- Scan (camera UI mockup)
- Detail (receipt view)
- Collection (stats + grid)

### Phase 4: Routing & Polish
- React Router setup
- Transitions
- PWA icons and manifest
