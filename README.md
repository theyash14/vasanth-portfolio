<p align="center">
  <a href="https://vasanthsrinivas.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/header/surface.svg?title=Vasanth+Srinivas&subtitle=Video+editor%2C+animator+and+AI+editor&font=geist&align=left&bg=451722&titleColor=f1ebdd&subtitleColor=cbb6b4&border=false&mode=dark" />
      <img alt="Vasanth Srinivas, video editor, animator and AI editor" src="https://shieldcn.dev/header/surface.svg?title=Vasanth+Srinivas&subtitle=Video+editor%2C+animator+and+AI+editor&font=geist&align=left&bg=f1ebdd&titleColor=451722&subtitleColor=72645f&border=false&mode=light" />
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://vasanthsrinivas.com"><img alt="Website: vasanthsrinivas.com" src="https://shieldcn.dev/badge/website-vasanthsrinivas.com-451722.svg?logo=ri:RiGlobalLine" /></a>
  <a href="https://astro.build"><img alt="Astro 7" src="https://shieldcn.dev/badge/Astro-7-451722.svg?logo=astro" /></a>
  <a href="https://tailwindcss.com"><img alt="Tailwind CSS 4" src="https://shieldcn.dev/badge/Tailwind_CSS-4-451722.svg?logo=tailwindcss" /></a>
  <a href="https://workers.cloudflare.com"><img alt="Cloudflare Workers" src="https://shieldcn.dev/badge/Cloudflare-Workers-451722.svg?logo=cloudflare" /></a>
</p>

The portfolio site of Vasanth Srinivas: a showreel, client work, and ways to get in touch. It is a single page built with Astro, with videos streamed from Bunny.

## Run it locally

You need Node.js 22.12 or later and [pnpm](https://pnpm.io).

```sh
pnpm install
pnpm dev
```

The site opens at <http://localhost:4321>.

| Command | What it does |
| --- | --- |
| `pnpm dev` | Start the development server |
| `pnpm build` | Build the production site into `dist/` |
| `pnpm preview` | Preview the production build |
| `pnpm lint` | Lint with Biome |

## Update the content

Most text, links and videos live in [`src/data/portfolio.ts`](src/data/portfolio.ts).

| To change | Edit |
| --- | --- |
| Introduction, email, booking, WhatsApp and social links | `profile` |
| Showreel | `showreel` |
| Client work tabs, summaries and videos | `clients` |
| Toolkit | `tools` |
| Client logos | `src/components/portfolio/ClientMarquee.astro` and `src/assets/logos/` |

### Add a client video

1. Upload the video to the Bunny Stream library and copy its video ID.
2. Add it to that client's `videos` list, in the order it should appear:

   ```ts
   {
     bunnyVideoId: 'your-video-id',
     format: 'video', // or 'reel'
     aspect: 'landscape', // or 'portrait' or 'square'
   },
   ```

Videos and reels are shown in separate groups. A client with no videos shows "Videos coming soon."

## Project layout

```text
src/
  pages/                 Home page and 404
  components/portfolio/  Page sections
  components/starwind/   Starwind UI components
  data/portfolio.ts      Site content
  styles/                Theme and Tailwind setup
design/                  Elyx design files that mirror the site
public/                  Favicon and résumé
```

## Deployment

The site runs on Cloudflare Workers. Pushing to `main` updates [vasanthsrinivas.com](https://vasanthsrinivas.com).

Working on this project with a coding agent? See [`AGENTS.md`](AGENTS.md).
