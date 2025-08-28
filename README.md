# Ochi Website Clone (React + Vite)

An **Ochi.design** inspired website clone built with **React**, **Framer Motion**, and **Locomotive Scroll**. Smooth scrolling, buttery animations, and tactile micro‑interactions—optimized for a modern frontend stack.

> Original site for reference: https://ochi.design/

---

## ✨ Features
- **Parallax & smooth scrolling** with Locomotive Scroll (transform-based, GPU-accelerated)
- **Page + section transitions** via Framer Motion (layout, variants, stagger, scroll-triggered)
- **Magnetic & hover effects** (cursor-follow, scale, skew, tilt)
- **Sticky hero / split sections** with reveal-on-scroll
- **Responsive layout** (mobile → desktop, fluid typography, clamp() scales)
- **Asset optimization** (lazy-loaded images/videos, prefetch hints)
- **SEO-friendly** meta tags & social share preview (Vite + index.html)

---

## 🧱 Tech Stack
- **Framework:** React 18 + Vite (HMR, esbuild, fast dev)
- **Animation:** Framer Motion
- **Smooth Scroll:** Locomotive Scroll
- **Styling:** CSS Modules / Tailwind (choose one) + PostCSS/Autoprefixer
- **Linting:** ESLint + Prettier

> Swap Tailwind for plain CSS Modules if you prefer. This repo ships with minimal styling to keep the focus on animations & structure.

---

## 📦 Project Structure
```
root
├─ public/                  # static assets (favicons, og images)
├─ src/
│  ├─ components/
│  │  ├─ common/            # Button, Container, Cursor, etc.
│  │  ├─ layout/            # Header, Footer, Nav
│  │  └─ sections/          # Hero, Work, About, Testimonials, CTA
│  ├─ hooks/                # useLocoScroll, usePrefersReducedMotion
│  ├─ styles/               # global.css / tailwind.css
│  ├─ utils/                # helpers, easing, constants
│  ├─ App.jsx
│  └─ main.jsx
├─ .eslintrc.cjs
├─ .prettierrc
├─ index.html
├─ package.json
└─ vite.config.js
```

---

## 🚀 Getting Started

### 1) Clone & install
```bash
# Using HTTPS
git clone https://github.com/your-username/ochi-clone.git
cd ochi-clone

# Install deps (pick one)
npm install
# or
yarn
# or
pnpm install
```

### 2) Run dev server
```bash
npm run dev
# → http://localhost:5173
```

### 3) Production build
```bash
npm run build
npm run preview   # serve the build locally
```

---

## ⚙️ Scripts
```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "lint": "eslint src --ext .js,.jsx",
    "format": "prettier --write ."
  }
}
```

---

## 🌀 Locomotive Scroll Setup

**Install**
```bash
npm i locomotive-scroll
```

**Initialize** (example)
```jsx
// src/hooks/useLocoScroll.js
import { useEffect } from 'react';
import LocomotiveScroll from 'locomotive-scroll';

export function useLocoScroll(enabled = true) {
  useEffect(() => {
    if (!enabled) return;
    const scroll = new LocomotiveScroll({
      el: document.querySelector('[data-scroll-container]'),
      smooth: true,
      lerp: 0.08,
      multiplier: 1,
      smartphone: { smooth: true },
      tablet: { smooth: true },
    });

    // Update on route/size changes
    const onResize = () => scroll.update();
    window.addEventListener('resize', onResize);

    return () => {
      window.removeEventListener('resize', onResize);
      scroll.destroy();
    };
  }, [enabled]);
}
```

**Usage**
```jsx
// App.jsx
import { useLocoScroll } from './hooks/useLocoScroll';

export default function App() {
  useLocoScroll();
  return (
    <div data-scroll-container>
      {/* sections with data-scroll attributes */}
    </div>
  );
}
```

> **Note:** Locomotive Scroll manipulates transforms on the container. Avoid conflicting CSS (e.g., `overflow: hidden` on `html/body`) and call `scroll.update()` if you dynamically load content.

---

## 🎞 Framer Motion Patterns
- **Staggered list**: container → children with `staggerChildren`
- **Scroll-triggered**: combine with IntersectionObserver to trigger once
- **Layout transitions**: `layout` prop for fluid reflows

**Example**
```jsx
import { motion } from 'framer-motion';

const fadeUp = {
  hidden: { opacity: 0, y: 24 },
  show: { opacity: 1, y: 0, transition: { duration: 0.6, ease: [0.16,1,0.3,1] } }
};

export function SectionTitle({ children }) {
  return (
    <motion.h2 variants={fadeUp} initial="hidden" whileInView="show" viewport={{ once: true }}>
      {children}
    </motion.h2>
  );
}
```

---

## ♿ Accessibility & Motion
- Respect reduced motion: gate fancy animations behind `prefers-reduced-motion`
- Maintain keyboard focus order (avoid trapping with custom scroll wrappers)
- Provide alt text for imagery; ensure contrast ratios

**Hook**
```js
// usePrefersReducedMotion.js
export const usePRM = () => window.matchMedia('(prefers-reduced-motion: reduce)').matches;
```

---

## 🧪 Quality
- ESLint + Prettier preconfigured
- Component-level tests (optional): Vitest + React Testing Library

**Add tests**
```bash
npm i -D vitest @testing-library/react jsdom
```

---

## 📤 Deploy
- **Vercel**: zero-config for Vite
- **Netlify**: build `npm run build`, publish `dist/`
- **GitHub Pages**: use `vite.config.js` base path if repo name ≠ domain

---

## 🔧 Troubleshooting
- **Blank page with strict mode**: Some Locomotive Scroll versions have issues under React Strict Mode double-invocation. Try disabling StrictMode in `main.jsx` or guard initialization with a ref.
- **Jumpy scroll / wrong offsets**: Ensure the main container has `[data-scroll-container]` and child sections use `data-scroll-section`.
- **Scroll not updating after route change**: call `scroll.update()` or re-init in an effect.
- **Layout shift**: Pre-size images/video or use CSS `aspect-ratio`.

---

## 🙌 Acknowledgements
- Design inspiration: **Ochi** — https://ochi.design/
- Locomotive Scroll — https://locomotivemtl.github.io/locomotive-scroll/
- Framer Motion — https://www.framer.com/motion/

---

## 📄 License
This project is for **educational and portfolio** purposes only. Do **not** use Ochi’s brand assets, logos, or proprietary content for commercial use. MIT for the code unless noted otherwise.

---

## ✅ Roadmap (optional)
- [ ] Replace placeholder assets with your own
- [ ] Add route transitions (Framer Motion `AnimatePresence`)
- [ ] Add CMS-backed Work section (e.g., Sanity/Contentful)
- [ ] Add theme toggle and custom cursor
- [ ] Add performance budget + bundle analyzer

---

### Quick Start (TL;DR)
```bash
git clone <repo>
cd ochi-clone
npm i && npm run dev
```

Happy building! 💚
