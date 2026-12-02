# ZOVI Coffee website
A responsive single-page prototype inspired by the provided ZOVI Instagram screenshot.

## Run locally (Vite)
Install Node.js (22 LTS recommended), open this folder in VS Code, then run `npm install` and `npm run dev`. Open the URL shown in the terminal. Build with `npm run build`; publish the `dist` folder. Preview with `npm run preview`.

## Run without npm
If Python 3 is installed, run `python -m http.server 5173` from this folder (Windows may use `py -m http.server 5173`). Open http://localhost:5173/. Alternatively use the VS Code Live Server extension. Do not double-click index.html: JavaScript modules require HTTP. Internet is needed for Google Fonts; fallback fonts work offline.

## Structure
- index.html: all sections and SEO metadata
- images/: local SVG concept artwork and favicon
- src/css/: tokens, base styles, layout, components, animation, responsive rules
- src/js/: navigation, animation, enquiry, gallery and configuration modules
- public/robots.txt: crawler rules for Vite production build
- package.json, vite.config.js: optional Vite tooling

## Before launch
Replace concept bottle illustrations, text wordmark and gallery posters with approved official artwork. Confirm the cranberry product name (Instagram bio says CANBERRY), actual product appearance, pricing and descriptions. Confirm business contact number and WhatsApp support. The theme is approximate to the supplied screenshot. The site uses Google Fonts with local fallback; no paid assets. Update phone and Instagram links in index.html and src/js/config.js together. Enable WhatsApp in config.js only after confirming the number. The form prepares an enquiry locally, not a booking or transmission; customers copy it to share or call. No information is stored. No physical store address, prices, customer claims or verified event photos have been invented.

## Implementation note
CSS transitions/keyframes and native IntersectionObserver replace GSAP/ScrollTrigger to keep the prototype dependency-free at runtime. Vite is optional. Native smooth scrolling and reduced-motion styles are included.

## Deployment
Vercel: import the project, choose Vite, build command npm run build, output directory dist. Or publish with any static HTTP host after building. For a raw static preview, serve the project root.

## Version 1.1 brand update
Uses the supplied ZOVI poster cropped to remove the screenshot border, and a raster wordmark extracted from it. Primary blue #003FAF is approximate. The original taglines are used throughout. Remaining cranberry and gallery concept art is not official photography. Original vector logo still recommended. Assets are mirrored in public/images for Vite output.
