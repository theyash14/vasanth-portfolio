# Agent guide

Single-page portfolio for Vasanth Srinivas, a video editor. The audience is brands that might hire him. Astro 7, Tailwind CSS 4, Starwind UI, Cloudflare Workers, pnpm.

**Pushing to `main` updates the live site, vasanthsrinivas.com.** Commit or push only when asked.

## Commands

Run the dev server in the background:

```sh
pnpm astro dev --background
pnpm astro dev status
pnpm astro dev logs
pnpm astro dev stop
```

Before finishing a change, run `pnpm build` and `pnpm lint`, and look at the affected section in a browser at desktop and mobile widths. There is no test suite.

- `pnpm lint` should pass with no errors. Give new SVGs a `<title>`, or it fails.
- `pnpm check` also reports formatting differences in existing files. Don't run `pnpm format` or `pnpm check:fix` as part of another change, because they rewrite unrelated files.

## Where things are

- `src/data/portfolio.ts`: profile, links, tools, showreel and client work. Change content here, not in components.
- `src/pages/index.astro`: section order.
- `src/components/portfolio/`: page sections, with scoped styles.
- `src/components/starwind/`: installed Starwind components, tracked in `starwind.config.json`. Style them from the portfolio components where possible.
- `src/styles/portfolio-theme.css`: colours, type and layout variables. `src/styles/starwind.css`: Tailwind and Starwind setup.
- `src/icons/`: local icons for `astro-icon`, used by file name. Other icons come from the installed Iconify sets, such as `reicon:arrow-up-right`.
- `design/`: Elyx design files.

Import from `src/` with the `@/` alias.

## Client work

- Each entry in `clients` is a tab, shown in array order. `format` groups items under Videos or Reels; `aspect` sets the player shape.
- Get the aspect from the actual video, not from its file name.
- The `mrf` tab has its own grid in `WorkShowcase.astro`, which places the fourth and fifth videos by position. Check that layout when adding, removing or reordering MRF videos.
- Don't invent client facts, credits or video IDs. Ask when they are missing.

## Keep the design in step

Components and design files point to each other: `// @elyx design/blocks/work.elyx#work` in code, and `meta.code` in the `.elyx` file. When you change how a section looks, update its counterpart in the same change.

Read and render `.elyx` files with the `elyx` CLI, because imports and overrides don't resolve in the source text. The CLI also ships inside the Elyx desktop app.

## Troubleshooting

- **Blank page after adding an icon to `src/icons/`:** restart the dev server.
- **Error about a missing file in `node_modules/.vite/deps_ssr`:** restart the dev server.
- **"Video is processing" in a player:** Bunny is still encoding the upload. It needs no code change.

## Astro documentation

Full documentation: https://docs.astro.build. Read the relevant guide before working on:

- [Pages, dynamic routes or middleware](https://docs.astro.build/en/guides/routing/)
- [Astro components](https://docs.astro.build/en/basics/astro-components/)
- [React, Vue, Svelte or other framework components](https://docs.astro.build/en/guides/framework-components/)
- [Content collections](https://docs.astro.build/en/guides/content-collections/)
- [Styles and Tailwind](https://docs.astro.build/en/guides/styling/)
- [Multiple languages](https://docs.astro.build/en/guides/internationalization/)
