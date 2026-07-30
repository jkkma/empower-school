# Potenciar Escuelas (empower-school)

A web application that connects **donors** with **public schools in Paraguay** that need food and supplies for their school-meal programs (*desayuno / merienda / almuerzo escolar*).

School representatives publish what their institution needs, donors browse nearby requests on a map, commit to fulfilling them, and the two sides are put in contact. The Ministry of Education (MEC) role gets a read-only reporting view over every request and completed donation.

Built as a degree project with Vite, React, Firebase and Tailwind CSS. The user interface is in **Spanish (es-PY)**.

---

## Table of contents

- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [Firebase setup](#firebase-setup)
- [Data model](#data-model)
- [Routes](#routes)
- [Project structure](#project-structure)
- [Deployment](#deployment)

---

## How it works

### Roles

Every document in the `users` collection carries a `role` field that decides what the app renders on the home page:

| Role | Who it is | What they can do |
| --- | --- | --- |
| `schoolRep` | School representative | Register schools and their institutes, publish requests (*pedidos*) with individual items (*artículos*), accept or reject interested donors, mark items as delivered |
| `donor` | Donor | Browse pending items filtered by driving distance, view the school map, commit to an item, see accepted matches with the school rep's contact details |
| `mec` | Ministry of Education | Read-only reporting table over all requests and completed donations, with sorting, filtering and CSV export |

`donor` and `schoolRep` can be chosen at sign-up. **`mec` cannot be self-assigned** — it has to be set manually on the user document in Firestore.

### Donation flow

```
schoolRep registers a school (+ institutes)
        │
        ▼
schoolRep creates a pedido with one or more artículos   ── estado: pendiente
        │
        ▼
donor browses pending items within N km driving distance
        │
        ▼
donor commits ("Quiero comprometerme")                  ── match: match_donante
        │
        ▼
schoolRep reviews donor + item details in a modal
        │
        ├── rejects                                     ── match: match_rechazado
        │
        └── accepts                                     ── match: match_aceptado
                │                                          artículo: en_proceso
                ▼
        both sides see each other's contact info
        (email, phone, WhatsApp deep link, address)
                │
                ▼
        schoolRep marks the item as delivered           ── match: concretado
                                                           artículo: concretado
                                                           + document in `donaciones`
```

A school rep can also cancel an accepted commitment, which sets the match to `cancelado` and returns the item to `pendiente`.

### Notable features

- **Driving-distance filter** — donors pick a radius (10/25/50/100/200 km) and the app calls the Google Routes API to compute real driving distance from the donor's saved location to each request, rather than straight-line distance.
- **School map** — clustered Leaflet/OpenStreetMap markers for every registered school, each linking to its public page.
- **Geocoding-assisted address entry** — picking a *distrito* from the `distritos` collection geocodes it via the Google Geocoding API and drops a draggable marker the user can fine-tune.
- **Structured item catalogue** — request items are picked from a fixed catalogue of Paraguayan school-meal categories and ingredients (`src/datasets/breakfastlunchItems.js`).
- **Photo galleries** — school images uploaded to Firebase Storage and shown in a lightbox with thumbnails, zoom, slideshow and fullscreen.
- **hCaptcha** on both sign-in and sign-up.
- **CSV export** of the MEC reporting table (internal `id_*` columns are stripped, dates formatted as `dd/mm/yyyy`).

---

## Tech stack

| Area | Choice |
| --- | --- |
| Build tool | Vite 2 |
| UI | React 17, React Router 6 |
| Styling | Tailwind CSS 3 (+ `@tailwindcss/forms`), MUI 5 for the reporting table |
| Backend | Firebase — Authentication, Cloud Firestore, Cloud Storage |
| Maps | Leaflet + React Leaflet + `leaflet.markercluster`, OpenStreetMap tiles |
| External APIs | Google Geocoding API, Google Routes API, hCaptcha |
| Notifications | React Toastify |
| Hosting | Vercel |

---

## Getting started

### Prerequisites

- Node.js 18+ (verified on Node 22)
- A Firebase project with Authentication, Firestore and Storage enabled
- Google Maps Platform API key with **Geocoding API** and **Routes API** enabled
- An hCaptcha site key

### Install and run

```bash
git clone https://github.com/jkkma/empower-school.git
cd empower-school
npm install

# create a .env file in the project root — see "Environment variables" below

npm run dev
```

The dev server starts on <http://localhost:3000> by default (Vite will pick the next free port if that one is taken).

### Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite dev server with HMR |
| `npm run build` | Produce a production build in `dist/` |
| `npm run preview` | Serve the production build locally |

---

## Environment variables

Vite only exposes variables prefixed with `VITE_`. Create a `.env` file in the project root:

```ini
# Google Maps Platform key — used for the Geocoding API and the Routes API
VITE_REACT_APP_GEOCODE_API_KEY=your_google_maps_api_key

# hCaptcha site key — used on the sign-in and sign-up forms
VITE_HCAPTCHA_SITE_KEY=your_hcaptcha_site_key
```

`.env` files are already git-ignored. On Vercel, add the same two variables under **Project Settings → Environment Variables**.

> The Google key is bundled into the client, so restrict it by HTTP referrer and to only the Geocoding and Routes APIs in the Google Cloud console.

---

## Firebase setup

The Firebase web config lives in [`src/firebase.config.js`](src/firebase.config.js). Firebase web API keys are project identifiers rather than secrets — **access control comes from your Firestore and Storage security rules**, so write the rules that match your deployment. Point `firebase.config.js` at your own project when forking.

Enable the following in the Firebase console:

1. **Authentication** — Email/Password and Google sign-in providers.
2. **Cloud Firestore** — see the data model below.
3. **Cloud Storage** — used for school images, uploaded under the `escuelas/` prefix.

### Seeding `distritos`

The city/district autocomplete on the profile and school forms reads from a `distritos` collection. Seed it with Paraguayan districts, each document shaped like:

```json
{
  "nombre": "Asunción",
  "nombre_minus": "asunción",
  "departamento": "Central"
}
```

`nombre_minus` is the lowercase name the autocomplete uses for prefix search.

### Composite indexes

Several queries combine equality filters with `orderBy`, so Firestore will require composite indexes. The quickest way to create them is to run the app, open the browser console, and follow the index-creation links Firestore prints. Indexes are needed for at least:

- `pedidos` — `id_usuario` + `estado` + `estado` asc + `fecha_creacion` desc
- `matches` — `estado` + `id_representante` + `fecha_creacion` desc
- `matches` — `estado` + `id_donante` + `fecha_creacion` desc
- `matches` — `id_articulo` + `id_donante` + `estado`
- `matches` — `estado` + `fecha_concretado` desc

---

## Data model

Field names are in Spanish, matching the UI.

```
users/{uid}
  nombre, apellido, email, telefono, ci
  direccion, barrio, distrito, departamento, latitud, longitud
  role: "donor" | "schoolRep" | "mec"
  fecha_creacion

escuelas/{schoolId}                       # school / establishment
  nombre, direccion, barrio, distrito, departamento
  latitud, longitud, imgUrls[]
  id_usuario                              # owning schoolRep
  fecha_creacion, eliminado?, fecha_eliminacion?
  │
  └── institutos/{instituteId}            # institutions sharing the building
        nombre_instituto, turno
        id_usuario, id_escuela, fecha_creacion

pedidos/{listingId}                       # a request published by a school
  nombre, observacion
  id_usuario, id_escuela, id_instituto
  latitud, longitud                       # copied from the school
  estado: "pendiente" | "en_proceso"
  fecha_creacion
  │
  └── articulos/{itemId}                  # individual requested items
        nombre_articulo, categoria, ingrediente, cantidad, observacion
        id_usuario, id_pedido, id_instituto
        estado: "pendiente" | "en_proceso" | "concretado"
        fecha_creacion

matches/{matchId}                         # donor ↔ request pairing
  id_pedido, id_articulo, id_establecimiento, id_institucion
  id_donante, id_representante
  estado: "match_donante" | "match_aceptado" | "match_rechazado"
        | "concretado" | "cancelado"
  fecha_creacion, fecha_concretado?, fecha_cancelado?

donaciones/{donationId}                   # completed donation record
  id_pedido, id_articulo, id_establecimiento, id_institucion
  id_donante, fecha_donacion

distritos/{districtId}                    # reference data (seed yourself)
  nombre, nombre_minus, departamento
```

Schools are soft-deleted: "delete" sets `eliminado: true` and `fecha_eliminacion` rather than removing the document.

---

## Routes

| Path | Component | Access |
| --- | --- | --- |
| `/` | `Home` | Authenticated — renders a different dashboard per role |
| `/sign-in` | `SignIn` | Public |
| `/sign-up` | `SignUp` | Public |
| `/forgot-password` | `ForgotPassword` | Public |
| `/school/:schoolId` | `School` | Public — school profile with photo gallery and map |
| `/listing/:listingId/:listingItemId` | `Listing` | Public route, redirects to sign-in when signed out |
| `/profile` | `Profile` | Protected |
| `/create-school` | `CreateSchool` | Protected |
| `/edit-school/:schoolId` | `EditSchool` | Protected |
| `/create-listing/:schoolId/:instituteId` | `CreateListing` | Protected |
| `/edit-listing/:listingId` | `EditListing` | Protected |

Protected routes are wrapped in [`PrivateRoute`](src/components/PrivateRoute.jsx), which redirects to `/sign-in` when there is no Firebase session.

---

## Project structure

```
├── index.html                  # Vite entry, page title, Leaflet CSS
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── vercel.json                 # SPA rewrite so client routes survive a refresh
└── src
    ├── main.jsx                # React root, dayjs es locale + relativeTime
    ├── App.jsx                 # Router, route table, ToastContainer
    ├── firebase.config.js      # Firebase init, exports `db`
    ├── imageUtils.js           # storeImage() — resumable upload to Storage
    ├── index.css               # Tailwind directives
    ├── datasets
    │   └── breakfastlunchItems.js   # meal categories and ingredients
    ├── hooks
    │   └── useAuthStatus.jsx   # { loggedIn, loading } from onAuthStateChanged
    ├── components
    │   ├── Header.jsx
    │   ├── ListingCard.jsx     # flip card for a requested item
    │   ├── ListingsList.jsx    # a school rep's own requests
    │   ├── OAuth.jsx           # Google sign-in button
    │   ├── PrivateRoute.jsx
    │   ├── SchoolItem.jsx
    │   ├── Spinner.jsx
    │   └── TableWithPagination.jsx  # MEC report: tabs, sort, filter, CSV
    └── pages
        ├── Home.jsx            # role-based dashboard, map, match modal
        ├── SignIn.jsx  SignUp.jsx  ForgotPassword.jsx
        ├── Profile.jsx
        ├── CreateSchool.jsx  EditSchool.jsx
        ├── CreateListing.jsx  EditListing.jsx
        ├── School.jsx  Schools.jsx
        └── Listing.jsx
```

---

## Deployment

The project is configured for **Vercel**. [`vercel.json`](vercel.json) rewrites every path to `/` so that deep links into client-side routes don't 404:

```json
{ "rewrites": [{ "source": "/(.*)", "destination": "/" }] }
```

Vercel auto-detects Vite; the defaults (`npm run build`, output `dist/`) are correct. Remember to add the two `VITE_*` environment variables to the project, and to add your deployment domain to Firebase Authentication's authorized domains.

---

## Acknowledgements

- Scaffolded from the [vitawind](https://github.com/coderyuan/vitawind) Vite + React + Tailwind template.
- Map tiles © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors.
- School meal categories based on Paraguayan school-feeding programme guidelines.
