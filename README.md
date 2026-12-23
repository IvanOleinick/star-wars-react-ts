# Star Wars Explorer

This frontend exercise uses React Context to switch views. It fetches character details, planet names and a random film opening from an external API.

The [cache helpers](src/utils/constants.ts) store character and planet data locally for 30 days. The [opening text](src/components/OpeningCrawl.tsx) stays the same during a browser session. The contact form demonstrates the interface only.

## Run locally

With Node.js 22.20 and npm, run these commands from the project root and open the local URL printed by Vite.

```sh
npm ci
npm run dev
```

The API must be available for live content.

## Build and preview

Run `npm run build` to check the TypeScript code and generate the production files in `dist/`. Run `npm run preview` to serve that build locally.
