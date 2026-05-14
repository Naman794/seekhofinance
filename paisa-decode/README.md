# Paisa Decode

Paisa Decode is a static educational website that explains India's banking, tax, GST, state finance and public money system in beginner-friendly language.

## What It Does

- Explains Indian finance topics with simple examples.
- Provides learning paths for money basics, banking, tax, GST, global finance, government finance and state finance.
- Includes working calculators for GST, EMI, petrol price, property registration, inflation and basic income tax estimation.
- Provides a searchable glossary and a source list for official government financial data.

## Tech Stack

- HTML
- Tailwind CSS
- Vanilla JavaScript
- JSON data files
- Lucide icons via CDN

## Folder Structure

- `index.html`, `about.html`, `glossary.html`, `roadmap.html`: top-level pages.
- `pages/`: topic pages and tool pages.
- `data/`: starter JSON for topics, glossary, GST rates, state finance and government sources.
- `js/`: navigation, search, quiz and calculator logic.
- `css/input.css`: Tailwind source file.
- `css/output.css`: generated/custom CSS used by the static pages.
- `components/`: reusable HTML snippets and patterns.
- `assets/`: logos, diagrams and image folders.

## Install Dependencies

```bash
npm install
```

## Run Tailwind Build

Development watch:

```bash
npm run dev
```

Production build:

```bash
npm run build
```

## Open Locally

Open `index.html` directly in a browser, or serve the folder with any static server.

## Deploy

GitHub Pages: push the folder to a repository and enable Pages.

Netlify: build command `npm run build`, publish directory `.`.

Vercel: build command `npm run build`, output directory `.`.

## Future Upgrade Ideas

- Add charts for Union Budget and state budget trends.
- Add state-wise budget pages.
- Add Hindi and regional language versions.
- Add downloadable worksheets for schools and colleges.
- Add a dataset freshness banner for tax and GST rules.
