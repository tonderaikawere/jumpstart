# Jump Start Community Website

Production site:
- https://jumpstart.vercel.app

## Overview
This repository contains the official website for **Jump Start**, built as a responsive single-page React application.

## Built With
- React (Create React App)
- styled-components
- react-scroll
- Material UI (MUI)

## Getting Started

### Prerequisites
- Node.js (LTS recommended)
- npm

### Install
```bash
npm install
```

### Run locally
```bash
npm start
```

### Production build
```bash
npm run build
```

### Lint (if applicable)
```bash
npm run lint
```

## Project Structure
- `public/`
  - Static assets and the base `index.html`
- `src/`
  - React components and styling
  - `src/components/` contains the main sections (Header, Hero, About, News, Events, Blog, Footer)

## Deployment
This project is deployed on **Vercel**.

Typical flow:
- Push to `main`
- Vercel builds using `npm install` then `npm run build`

## Accessibility & SEO
The project includes:
- Basic SEO metadata (canonical URL, Open Graph, robots)
- Accessibility improvements such as skip-to-content behavior and semantic landmarks

## Credits
Developed by **Kawerify Tech**
- https://kawerifytech.com

## License
MIT — see the `LICENSE` file for details.
