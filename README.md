<img width="1904" height="903" alt="image" src="https://github.com/user-attachments/assets/6bd6b136-9d12-492d-a623-4557e896419a" />
<img width="1907" height="900" alt="image" src="https://github.com/user-attachments/assets/2e512226-8cc6-43ad-8812-53fafec82c62" />
<img width="1902" height="904" alt="image" src="https://github.com/user-attachments/assets/4b56d12a-d59e-4d15-b5bc-67821e6af38f" />
<div align="center">

# ✨ ComponentCraft

**Copy. Paste. Customize.**

A curated collection of **100+ premium UI components** crafted with Tailwind CSS and shadcn/ui for modern React & Next.js applications.

[![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js)](https://nextjs.org)
[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)](https://react.dev)
[![Tailwind](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://typescriptlang.org)
[![shadcn/ui](https://img.shields.io/badge/shadcn%2Fui-New%20York-000000)](https://ui.shadcn.com)

</div>

---

## 🚀 Quick Start

```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Build for production
npm run build
```

Open [http://localhost:3000](http://localhost:3000) to see it live.

---

## 🧰 Tech Stack

| Layer        | Tools                                   |
|--------------|-----------------------------------------|
| Framework    | Next.js 15 (App Router) · React 19      |
| Styling      | Tailwind CSS 4 · CVA · Tailwind Merge   |
| UI Primitives| Radix UI · shadcn/ui (New York)         |
| Docs         | Fumadocs · MDX                          |
| Animations   | Framer Motion · Motion                  |
| Icons        | Lucide React                            |
| Forms        | React Hook Form · Zod                   |
| Notifications| Sonner · Vaul                           |
| Charts       | Recharts                                |

---

## 📂 Project Structure

```
componentcraft/
├── app/                          # Next.js App Router
│   ├── (root)/                   # Landing page routes
│   ├── api/search/               # Search API endpoint
│   ├── docs/                     # Documentation (MDX-powered)
│   ├── globals.css               # Global styles
│   └── layout.tsx                # Root layout
├── components/
│   ├── componentcraftui/         # 100+ custom components
│   │   ├── ai-input/             # AI chat inputs (13 variants)
│   │   ├── alert/                # Alert components (7 variants)
│   │   ├── blocks/               # Full-page blocks
│   │   │   ├── ai-card-generation/
│   │   │   ├── ai-chat/
│   │   │   ├── auth-basic/
│   │   │   ├── dashboard/
│   │   │   └── minimal-shop/
│   │   ├── buttons/              # Buttons (15 variants)
│   │   ├── card/                 # Cards (10 variants)
│   │   ├── faq/                  # FAQ sections (4 variants)
│   │   ├── input/                # Inputs (9 variants)
│   │   ├── list/                 # List components (6 variants)
│   │   ├── pricing/              # Pricing tables (6 variants)
│   │   ├── profile/              # Profile cards (5 variants)
│   │   ├── text/                 # Text effects (6 variants)
│   │   └── *.tsx                 # Standalone feature components
│   ├── icons/                    # Custom SVG icons
│   ├── landing/                  # Landing page sections
│   ├── layout/                   # Layout components (footer)
│   ├── mdx/                      # MDX preview wrappers
│   ├── nav/                      # Navigation (desktop + mobile)
│   ├── providers/                # Context providers (theme)
│   └── ui/                       # shadcn/ui base components (50+)
├── config/
│   ├── navigation.ts             # Nav structure
│   └── site.ts                   # Site metadata
├── content/docs/                 # MDX documentation pages
├── hooks/                        # Custom React hooks (8)
│   ├── use-auto-resize-textarea
│   ├── use-click-outside
│   ├── use-copy-to-clipboard
│   ├── use-debounce
│   ├── use-file-input
│   ├── use-intersection
│   ├── use-mobile
│   └── use-tags
├── lib/                          # Utilities & helpers
├── public/
│   └── r/                        # Registry JSON (for CLI installs)
├── registry/                     # Registry definitions
│   ├── registry-blocks.ts
│   ├── registry-components.ts
│   ├── registry-hooks.ts
│   ├── registry-lib.ts
│   └── schema.ts
├── scripts/build-registry.ts     # Registry builder
├── components.json               # shadcn/ui config
├── next.config.ts                # Next.js config (with MDX)
└── package.json
```

---

## 🎯 Component Categories

### **Base Components**
| Category | Count | Highlights |
|----------|-------|------------|
| Buttons  | 15    | Gradient, glow, 3D, icon, animated |
| AI Input | 13    | File upload, voice, multimodal, toolbars |
| Card     | 10    | Hover effects, glassmorphism, product |
| Input    | 9     | Floating labels, otp, icon, search |
| Alert    | 7     | Success, error, warning, toast-style |
| Pricing  | 6     | Toggle, monthly/yearly, feature comparison |
| FAQ      | 4     | Accordion, expandable, minimalist |
| Profile  | 5     | User cards, social, stats |
| List     | 6     | Checklists, numbered, feature rows |
| Text     | 6     | Gradient, animated, matrix, typewriter |

### **Feature Components**
- Bento Grid · Beams Background · Particle Background · Background Circles
- Action Search Bar · Avatar Picker · Hand Written Title · Matrix Text
- Particle Button · Hero Geometric · Currency Transfer · Checkout Interaction
- Tweet Card · Vercel v0 Chat

### **Full Page Blocks**
- **AI Card Generation** — AI-powered component builder UI
- **AI Chat** — Chat interface with multimodal input
- **Auth Basic** — Login form with social providers
- **Dashboard** — Admin layout with sidebar, charts, lists
- **Minimal Shop** — E-commerce with cart drawer & products

---

## 📜 Scripts

| Command              | Description                          |
|----------------------|--------------------------------------|
| `npm run dev`        | Start development server             |
| `npm run build`      | Build registry + production app      |
| `npm run start`      | Run production server                |
| `npm run lint`       | Run ESLint                           |
| `npm run build:registry` | Rebuild component registry JSON |

---

## 📖 Documentation

Docs live in `content/docs/` and are rendered via Fumadocs. Each component and block has an MDX page with a live preview and copy-ready code.

Visit `/docs` in the app to browse.

---

<div align="center">

Built with 💜 using Next.js · Tailwind · shadcn/ui

</div>
