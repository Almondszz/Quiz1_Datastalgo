# iOtel Hotel Website

iOtel is a responsive, front-end-only hotel website built with React 19, JavaScript, and Vite. It is a single-page application with hash-based navigation, reusable project components, and a locally bundled Bootswatch Morph theme. The booking form is a demonstration; it does not send or store reservations.

## Requirements

- Node.js 20.19 or newer, or 22.12 or newer
- npm

## Install and run

Clone the repository and run the commands from its root directory.

### Windows (PowerShell)

```powershell
git clone https://github.com/Almondszz/Quiz1_Datastalgo.git
Set-Location Quiz1_Datastalgo
npm ci
npm run dev
```

### macOS or Linux

```bash
git clone https://github.com/Almondszz/Quiz1_Datastalgo.git
cd Quiz1_Datastalgo
npm ci
npm run dev
```

Open the local URL printed by Vite. Stop the development server with `Ctrl+C`.

## Available commands

Run these commands from the repository root.

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run lint` | Check JavaScript and JSX with Oxlint. |
| `npm run build` | Create the production build in `dist`. |
| `npm run preview` | Preview the production build after running `npm run build`. |

## Pages and routes

The app uses hash routes, so navigating between screens does not reload the page.

| Route | Screen |
| --- | --- |
| `#/` | Hotel introduction, room highlights, stay rates, and amenities. |
| `#/rooms` | Room types and filters, room features, stay rates, and the booking enquiry form. |
| `#/story` | Hotel service principles and team information. |

Unknown routes show a not-found screen. The header and footer are shared across screens.

## Rooms, rates, and amenities

The rooms screen includes three rooms, each with a maximum guest count:

| Room | Category | Maximum guests |
| --- | --- | ---: |
| New York Room | Essential | 1 |
| Astro Room | Signature | 2 |
| Electro Room | Signature | 3 |

Sample stay rates are PHP 600 for 6 hours, PHP 1,200 for 12 hours, and PHP 1,400 for 22 hours. The enquiry form limits guest selection to the selected room's capacity and displays a local confirmation; it does not submit a real booking.

Room information includes free WiFi and wired internet, a 32-inch LED TV with Netflix and YouTube, work/sleep/ambient lighting, a separate toilet and shower area, a padded headboard, quality linens, air-conditioning controls, luggage storage, a safety deposit box, outlets, and clothes hangers.

Hotel amenities include 24-hour self-check-in and self-check-out kiosks, flexible walk-in stay durations, self-service coffee and hot water, breakfast and lunch sets, vending machines, money changing, restaurant and gym partnerships, and laundry service.

## Hotel contact details

- **Address:** Lot 1 & 2 Blk 1 Fields Avenue, Balibago, Angeles City, Pampanga, Philippines
- **Phone:** (0919) 003-4003
- **Email:** reservations@iotel.ph

## Project structure

```text
.
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
└── src/
    ├── assets/                 Logo and hotel images
    ├── components/             Shared header, footer, room, and feature components
    ├── data/hotel.js           Hotel, room, rate, feature, and amenity data
    ├── screens/                Landing, rooms, story, and not-found screens
    ├── App.jsx                 Hash routing and shared application state
    ├── App.css                 Layout and responsive component styles
    ├── bootswatch-morph.css    Local Bootstrap and Morph theme stylesheet
    ├── index.css               Global styles and design tokens
    └── main.jsx                React entry point and stylesheet loading
```

## Front-end implementation

- The project uses JavaScript and JSX; there are no TypeScript source files.
- UI components are implemented in this project and use Bootstrap classes. React Bootstrap components and other UI component libraries are not used.
- Bootswatch Morph and the hotel images are local files. The theme is loaded from `src/main.jsx`, not from a CDN.
- `src/assets/logo.png` is used in the header, footer, and browser tab. `landingpic.jpg`, `room1.png`, `room2.png`, and `room3.png` provide the landing and room imagery.
- The site has no backend. Installing npm dependencies requires internet access; the external map link also requires a connection.
