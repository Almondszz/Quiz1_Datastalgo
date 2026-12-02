# iOtel Hotel Website

A responsive, frontend-only hotel website built with React and JavaScript. It uses hash-based routes, reusable components, local image assets, and the locally bundled Bootswatch Morph theme. The booking form is a demonstration and does not send reservations to a server.

## Requirements

- Node.js 20.19 or newer, or 22.12 or newer
- npm

## Run locally

### Windows PowerShell

```powershell
git clone https://github.com/Almondszz/Quiz1_Datastalgo.git
Set-Location Quiz1_Datastalgo
npm install
npm run dev
```

### macOS or Linux

```bash
git clone https://github.com/Almondszz/Quiz1_Datastalgo.git
cd Quiz1_Datastalgo
npm install
npm run dev
```

Open the local URL printed by Vite.

## Commands

Run commands from the repository root.

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run lint` | Check JavaScript and JSX with Oxlint. |
| `npm run build` | Create the production build in `dist`. |
| `npm run preview` | Preview the production build after running `npm run build`. |

## Pages and routes

The site is a single-page application. Hash navigation changes the screen without a full-page reload.

| Route | Content |
| --- | --- |
| `#/` | Hotel introduction, room cards, stay rates, and hotel amenities. |
| `#/rooms` | Room types, filters, room features, stay rates, and the booking enquiry form. |
| `#/story` | Hotel service principles and team information. |

Unknown routes display a not-found screen. The header and footer are shared across routes.

## Features

- Responsive desktop and mobile layouts with an expandable mobile navigation menu.
- Three room types with local images, rates, features, and guest capacities.
- Room filters for all rooms, Essential rooms, and Signature rooms.
- Booking form with 6-, 12-, and 22-hour stay options.
- Guest choices limited to each room's stated capacity.
- Contact links for the hotel address, phone number, and reservations email.
- Form confirmation is displayed in the browser; it does not submit or store data.

## Project structure

```text
.
├── index.html
├── public/
├── src/
│   ├── assets/                 Local logo and hotel images
│   ├── components/             Shared page and interface components
│   ├── data/hotel.js           Hotel, room, rate, and amenity data
│   ├── screens/                Landing, rooms, story, and not-found screens
│   ├── App.jsx                  Hash routing and shared application state
│   ├── App.css                  Layout and responsive component styles
│   ├── bootswatch-morph.css     Local Bootstrap and Morph theme stylesheet
│   ├── index.css                Global styles and design tokens
│   └── main.jsx                 React entry point and stylesheet loading
├── package.json
└── vite.config.js
```

The project uses JavaScript and JSX only; there are no TypeScript source files. UI components are implemented in this project and use Bootstrap classes; React Bootstrap components and other UI component libraries are not used. The Morph CSS file is loaded locally from `src/main.jsx`, rather than from a CDN.

## Local assets and offline use

- `src/assets/logo.png` is used in the header, footer, and browser tab.
- `src/assets/landingpic.jpg` is used on the landing page.
- `src/assets/room1.png`, `room2.png`, and `room3.png` are used for room imagery.
- `src/assets/roomrates.jpg` is the guide for the displayed sample rates.

The website's images and theme are local. Internet access is needed to install npm dependencies, and the external map link requires an internet connection.
