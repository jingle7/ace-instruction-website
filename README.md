# ACE Instruction

Marketing site for [ACE Instruction](https://aceinstruction.com) — one-on-one ACT prep and math/science tutoring.

Two pages (home + about), built as a static-first Astro site with a print-inspired editorial layout: serif display type over a tight sans-serif grid, a single red accent, hairline rules instead of boxes. Deployed on Cloudflare's edge network, with form submissions handled by [Web3Forms](https://web3forms.com/) (no backend to run).

## Stack

- [Astro](https://astro.build/) — static output, islands where needed
- [Tailwind CSS v4](https://tailwindcss.com/) — utility styling via the Vite plugin
- [Cloudflare](https://developers.cloudflare.com/) — Workers/Pages hosting via `@astrojs/cloudflare` + Wrangler
- [Web3Forms](https://web3forms.com/) — serverless contact form submission

## Development

```bash
npm install
npm run dev       # http://localhost:4321
```

```bash
npm run build      # astro build -> dist/
npm run preview    # build, then run under wrangler locally
npm run deploy      # build, then wrangler deploy
```

## Structure

```
src/
  pages/
    index.astro   # home: hero, bootcamp event, about, services, apply form
    about.astro   # long-form bio + credentials
  styles/
    global.css    # design tokens (color, type) + Tailwind entry
public/           # static assets (logos, favicons, OG image, robots.txt, sitemap.xml)
```
