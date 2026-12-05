# Alan França — Creative Portfolio

My personal portfolio, built with a **Brutalist** aesthetic inspired by early web design and nostalgic Windows 95/98/XP interfaces.

> **100% HTML & CSS — ZERO JavaScript.**  
> Every interaction, layout transition, and scroll effect in this project is powered purely by modern CSS.

---

## Highlights & Architecture

- **Zero JS:** No client-side scripts, no runtime frameworks, no hydration overhead.
- **Modern CSS Scroll Animations:** Uses native CSS scroll-driven animations (`animation-timeline: view()`, `animation-range`) for section transitions.
- **Pure CSS Nav Tracking:** Active navigation state handled without JavaScript event listeners or IntersectionObserver.
- **Brutalist UI:** High-contrast borders, hard shadows, monospace typography, and retro dialog/marquee elements.

---

## Roadmap / Next Steps

- [ ] **SEO & Custom Domain:** Add `<link rel="canonical" />` and `og:url` meta tags once the custom domain is configured.
- [ ] **Accessibility (a11y):** Improve keyboard navigation, focus states, semantic landmarks, and achieve stronger **WCAG** compliance.
- [ ] **CMS Integration:** Connect a headless CMS (such as **Strapi**) to manage projects, experiences, and content dynamically.
- [ ] **Custom Static Build Script:** Create a custom build script to pull data from the CMS and generate **static HTML** while keeping the zero-JS runtime.
- [ ] **Backwards Compatibility:** Add fallbacks and progressive enhancement for browsers that do not yet support newer CSS features (like scroll-driven animations).
- [ ] **Internationalization (i18n):** Full support for **PT-BR** and **EN-US**.
