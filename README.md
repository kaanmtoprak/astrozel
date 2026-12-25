# Astrozel

[Open Astrozel](https://astrozel.com) · [Browser tests](./e2e) · [Test configuration](./playwright.config.ts)

Astrozel is a Turkish and English astrology app. Users enter a birth date, local time and birthplace to generate an SVG birth chart. They can also compare two charts using synastry or explore a composite chart.

## How the chart flow works

1. **Collect birth details.** The form combines date and time inputs with a location search. GeoNames provides geographical data for the selected place.
2. **Resolve local time.** The birth date and the time zone of the selected place determine the instant used for calculations.
3. **Display the result.** The chart wheel uses SVG so users can read the same chart on desktop and mobile.

## Stack

- Next.js 16, React 19 and TypeScript
- React Hook Form and Zod for form handling and validation
- OpenNext for deployment to Cloudflare Workers
- Vitest and Playwright for unit and browser tests

## Run locally

Use Node.js 22 and npm.

```sh
git clone https://github.com/kaanmtoprak/astrozel.git
cd astrozel
npm install
npm run dev
```

Open [localhost:3000](http://localhost:3000). Use `npm run dev:lan` to serve the app on port 3100 for testing on another device.

## Verify changes

Install Playwright browsers once with `npx playwright install`.

| Command | What it checks |
| --- | --- |
| `npm test` | Unit tests in Vitest |
| `npm run test:e2e` | Browser flows defined in [e2e](./e2e) |
| `npm run test:e2e:mobile` | Mobile overlays in Chromium and WebKit |
| `npm run test:e2e:hydration` | Whether pages respond to input after React hydration |
| `npm run verify:production` | Unit tests, browser checks, lint and production build |

The [hydration tests](./e2e/hydration.spec.ts) interact with form controls and verify that the expected calendar or selection panel becomes visible. This catches pages that render correctly but do not respond to taps.

## Cloudflare

Run `npm run preview` to build and preview the app in the Workers runtime. Maintainers with Cloudflare access can publish a build with `npm run deploy`.
