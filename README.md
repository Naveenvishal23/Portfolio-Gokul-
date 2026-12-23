# GOKUL — Digital Portfolio

> **BEYOND CREATIVITY. BEYOND IMAGINATION.**  
> *Creating visual experiences, exploring ideas and capturing perspectives.*

A luxury minimalist, 3D-enhanced multidisciplinary digital portfolio built for **Gokul** (B.E. Electrical and Electronics Engineering, Graduate — 2025).

## Stack

- **Next.js 16** (App Router, TypeScript)
- **Tailwind CSS v4**
- **Three.js / React Three Fiber / Drei** (procedural studio-lit metallic sculpture with mobile optimization & reduced-motion support)
- **GSAP + ScrollTrigger** & **Framer Motion**
- **Lenis** smooth scrolling (automatically disabled under `prefers-reduced-motion: reduce`)
- **Lucide React** icons

## Content Management (Easy to Update)

All personal details, projects, and photography plates live separately from presentation inside `src/data/`:

| File | Purpose |
| --- | --- |
| `src/data/site.ts` | Brand wordmark, taglines, About narrative, education, timeline, contact email & social placeholders |
| `src/data/disciplines.ts` | Four professional disciplines (`Graphic Designing`, `Content Creation`, `Research Support`, `Wildlife Photography`) |
| `src/data/projects.ts` | Editable portfolio project showcase slots (8-part case study structure, categories, galleries, related links) |
| `src/data/wildlife.ts` | Museum wildlife exhibition plates with optional editable species, location, and credit placeholders |
| `src/data/process.ts` | Six-stage creative process (`Discover → Deliver`) |

> **Editorial Integrity Notice:** All sample images and project descriptions currently in the repository are labeled honestly as concept placeholders / visual direction templates. Replace them inside `public/images/` and `src/data/` with Gokul's genuine original work, personal portrait, verified species/location captions, and real contact details before launch.

## Optional Contact Form Delivery

The contact form submits to `POST /api/contact` with:
- Client-side and server-side validation
- Accessible inline error messages and live status announcements
- Honeypot spam protection (`companyWebsite`) and basic per-IP rate limiting

To forward validated inquiries to your inbox or webhook (e.g., Formspree, Make, Zapier, or custom API), add to `.env.local`:

```env
CONTACT_WEBHOOK_URL=https://your-webhook-endpoint.example/contact
NEXT_PUBLIC_SITE_URL=https://your-production-domain.example
```

## Development

```bash
npm install
npm run dev
npm run build
npm run start
```
