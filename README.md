# irl.err

> **"There's probably a better way."**  
> irl.err is where everyday frustrations, broken workflows, and software ideas meet practical engineering. We explore, design, and turn problems into working digital tools and platforms.

A cinematic, motion-heavy digital studio and portfolio site built with **Astro 7**, **Tailwind CSS v4**, and **GSAP**.

---

## Highlights

- **Interactive Canvas & Hero**: Live interactive particle/signal canvas reacting to cursor position, rolling metrics with NumberFlow, and animated headlines.
- **Cinematic Motion & Transitions**: Smooth Lenis scrolling, GSAP ScrollTrigger timelines, staggered column page transitions, text-roll hover effects, and magnetic buttons.
- **Interactive Home Loader**: Booting data modules, drawn rings, photo lens shutter animation, and iris reveal transitioning into the navigation wordmark.
- **Client Stories (`/customers`)**: In-depth case studies with industry filtering, operational metrics, challenges, and architectural outcomes (e.g., Apna Healer, Bivvo, Dev Masters, Navotix, Xploroo).
- **Projects Showcase (`/projects`)**: Categorized technical builds, experiments, and tools with live external project links and detail views.
- **Lead Capture with Discord Webhook**: Interactive demo and workspace inquiry form on `/pricing` that streams real-time formatted embeds directly to a Discord webhook.
- **Responsive & Accessible**: Complete reduced-motion mode fallback, keyboard navigation support across all controls, semantic HTML, and responsive typography.
- **SEO Ready**: Dynamic Open Graph preview cards, per-page meta tags, canonical URLs, and automated OG image generator scripts.

---

## Pages & Routes

| Route               | Description                                                                  |
| ------------------- | ---------------------------------------------------------------------------- |
| `/`                 | **Home**: Hero canvas, manifesto, capabilities, how-it-works, and proof      |
| `/customers`        | **Customer Stories**: Case studies filtered by industry                     |
| `/customers/[slug]` | **Case Study Detail**: Problem breakdown, solutions delivered, and metrics   |
| `/projects`         | **Projects**: Showcase of custom apps, platforms, and experiments           |
| `/projects/[slug]`  | **Project Detail**: Technical story, author, read time, and live site link   |
| `/pricing`          | **Pricing & Sales**: Tier plans, comparison matrix, FAQ, and lead intake form |
| `/about`            | **About**: Philosophy, delivery milestones, team, values, and open roles    |
| `/404`              | **Not Found**: Interactive 404 page                                          |

*(Note: Legacy `/journal` and `/journal/[slug]` paths automatically redirect to `/projects`)*

---

## Tech Stack

- **Framework**: [Astro 7](https://astro.build) (Content Layer, Static Output)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com) & Vite
- **Animations**: [GSAP 3](https://gsap.com) (ScrollTrigger, SplitText, Flip)
- **Smooth Scroll**: [Lenis](https://lenis.darkroom.engineering)
- **Data & Numbers**: [NumberFlow](https://number-flow.barvian.me)
- **Icons**: [Phosphor Icons](https://phosphoricons.com)
- **Language**: TypeScript

---

## Quick Start

### 1. Install dependencies

```bash
npm install
# or: bun install / pnpm install
```

### 2. Run the development server

```bash
npm run dev
```

Open [http://localhost:4321](http://localhost:4321) in your browser.

### 3. Available scripts

| Command           | Action                                                        |
| ----------------- | ------------------------------------------------------------- |
| `npm run dev`     | Starts the local development server                           |
| `npm run build`   | Builds the static site for production into `dist/`            |
| `npm run preview` | Starts a local server to preview the production build         |
| `npm run check`   | Runs Astro and TypeScript type checks across all files        |
| `npm run format`  | Formats files using Prettier                                  |

---

## Project Structure

```
├── assets/images/       # Source imagery optimized by astro:assets
├── components/          # Astro UI components organized by route
│   ├── animation/       # GSAP motion controllers & form listeners (init/*.ts)
│   ├── home/            # Home page sections (hero, manifesto, story, etc.)
│   ├── customers/       # Customer list and card components
│   ├── customers-details/ # Story header, metrics, and case body
│   ├── journal/         # Project listing and filter bar
│   ├── journal-details/ # Project details, author info, live links
│   ├── pricing/         # Pricing tables, comparison, and sales form
│   ├── about/           # About hero, timeline, team, and roles
│   └── shared/          # Navigation, menu, footer, icons, and page hero
├── data/                # Data files and Content Collections
│   ├── customers/*.md   # Case study Markdown files
│   ├── journal/*.md     # Project showcase Markdown files
│   ├── pages.ts         # Page hero copy, titles, meta descriptions
│   ├── site.ts          # Core site configuration (brand, accent, socials)
│   ├── navbar.ts        # Top navigation & route labels
│   ├── footer.ts        # Footer navigation links & copy
│   └── ...              # Pricing, logos, testimonials, and steps data
├── pages/               # Astro file-based routing
├── public/              # Static assets (favicons, fonts, OG images)
├── content.config.ts    # Zod schemas for content collections
└── astro.config.ts      # Astro configuration (fonts, Tailwind, Vite)
```

---

## Configuration & Content Management

### 1. Brand & General Settings

Edit [`data/site.ts`](file:///c:/Users/Asus/Desktop/Projects/port-folio/irl.err/data/site.ts):

```ts
export const site: SiteConfig = {
  name: 'irl.err',
  legalName: 'irl.err',
  url: 'https://irl-err.vercel.app',
  title: "irl.err - There's probably a better way",
  description: 'irl.err turns everyday frustrations and workflows into working tools.',
  accent: '#7b2cbf', // Primary brand accent color
  cta: {
    primary: { label: 'Start free', href: '/pricing#sales' },
    secondary: { label: 'Book a demo', href: '/pricing?intent=demo#sales' },
  },
  socials: [
    { label: 'X', href: 'https://x.com', icon: 'x' },
    { label: 'LinkedIn', href: 'https://www.linkedin.com', icon: 'linkedin' },
    { label: 'GitHub', href: 'https://github.com', icon: 'github' },
  ],
};
```

### 2. Customer Case Studies

Markdown files live in [`data/customers/*.md`](file:///c:/Users/Asus/Desktop/Projects/port-folio/irl.err/data/customers/). Each file supports:

```yaml
---
order: 1
client: Apna Healer
industry: Web app
title: Apna Healer needed more than a website. It needed an entire system.
summary: Built an integrated platform connecting bookings, therapists, and matchmaking.
cover: /images/apna-healer.png
gallery: [/images/gallery-street.jpg, /images/gallery-corridor.jpg]
year: 'July 2026'
team: 'Platform development, 2 months'
results:
  - value: 'Fewer'
    label: 'manual booking errors'
  - value: '100%'
    label: 'scheduled slot allocation'
  - value: 'Less'
    label: 'administrative effort'
quote:
  text: 'The platform brought our entire workflow together.'
  name: 'Ines Okafor'
  role: 'VP Customer Success'
---
```

### 3. Projects

Markdown files live in [`data/journal/*.md`](file:///c:/Users/Asus/Desktop/Projects/port-folio/irl.err/data/journal/). Each file supports an optional `link` field for the live application:

```yaml
---
title: Apna Healer
excerpt: How Apna Healer brought therapist matchmaking, booking, and automated scheduling together.
category: Product
link: https://apna-healer.onrender.com/
date: '2026-07-11'
readTime: 4 min read
cover: /images/apna-healer.png
author:
  name: Shubhanshu Nayak
  role: Software Developer
  image: /images/team-jonas.jpg
featured: true
---
```

### 4. Sales Inquiry Form & Discord Webhook

The sales form in [`components/pricing/sales-form.astro`](file:///c:/Users/Asus/Desktop/Projects/port-folio/irl.err/components/pricing/sales-form.astro) posts submissions directly to Discord via [`components/animation/init/sales-form.ts`](file:///c:/Users/Asus/Desktop/Projects/port-folio/irl.err/components/animation/init/sales-form.ts).

You can configure or override the Discord webhook URL in your `.env` file:

```env
PUBLIC_DISCORD_WEBHOOK_URL="https://discord.com/api/webhooks/YOUR_WEBHOOK_ID/YOUR_WEBHOOK_TOKEN"
```

When submitted, it posts a rich embed containing the applicant's name, email, company, team size, intent (Demo vs. Free), and optional project message.

---

## Deployment

The project builds to standard static HTML/CSS/JS in `dist/`.

```bash
npm run build
```

Deploy the `dist/` directory directly to any static hosting provider:
- **Vercel**
- **Netlify**
- **Cloudflare Pages**
- **GitHub Pages**

*Ensure `site.url` in [`data/site.ts`](file:///c:/Users/Asus/Desktop/Projects/port-folio/irl.err/data/site.ts) matches your production domain for correct canonical URLs and Open Graph tags.*

---

## License

MIT License. See [LICENSE](LICENSE) for details.
