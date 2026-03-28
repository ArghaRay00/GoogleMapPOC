# Ionic Google Maps POC

A proof-of-concept mobile app built with Ionic 3 that integrates Google Maps with real-time geolocation and place search. You can get your current GPS location, search for places with autocomplete, drop markers, and navigate to an address detail page.

Built this to figure out how to wire up the Google Maps JavaScript API with Ionic/Angular — handling the async loading, running Google's callbacks inside Angular's zone for change detection, and bridging native GPS via Cordova plugins.

## What it does

- **GPS geolocation** — Tap a button, gets your current coordinates via the device's GPS, drops a marker and centers the map on your location
- **Place search with autocomplete** — Type in the search bar, Google Places API returns suggestions as you type. Select one and the map flies to it with a marker
- **Geocoding** — Converts selected place to lat/lng coordinates, positions the map
- **Address page** — Navigate from the map to a detail page showing the Google Maps URL for the selected location

## App Flow

```
┌─────────────────────────────────┐
│  Home Page (Tabs)               │
│  └── Map Tab (active)           │
│       ┌───────────────────────┐ │
│       │  [Search bar]         │ │
│       │  Autocomplete results │ │
│       │  ┌─────────────────┐  │ │
│       │  │                 │  │ │
│       │  │   Google Map    │  │ │
│       │  │    + Marker     │  │ │
│       │  │                 │  │ │
│       │  └─────────────────┘  │ │
│       │  [Get Location] btn   │ │
│       └───────────────────────┘ │
│            ↓ select address     │
│  ┌─────────────────────────────┐│
│  │  Address Page               ││
│  │  Google Maps URL displayed  ││
│  └─────────────────────────────┘│
└─────────────────────────────────┘
```

## Tech Stack

- **Ionic 3** — Hybrid mobile app framework
- **Angular 5** — Component architecture
- **Google Maps JavaScript API** — Map rendering, markers, geocoding
- **Google Places API** — Location autocomplete search
- **Cordova Geolocation** — Native GPS access via `@ionic-native/geolocation`
- **TypeScript** — Type-safe development

## Project Structure

```
src/
├── pages/
│   ├── map/           # Main page — map, search bar, geolocation, markers
│   ├── home/          # Tab container (only map tab active)
│   └── address/       # Displays Google Maps URL for selected location
├── app/
│   ├── app.module.ts  # Module with Ionic pages, geolocation provider
│   └── app.component.ts
└── index.html         # Google Maps API script tag (needs API key)
```

## Setup

```bash
npm install

# Add your Google Maps API key in src/index.html (line 20):
# key=YOUR_API_KEY_HERE

ionic serve            # Browser preview
ionic cordova run android   # Android device/emulator
ionic cordova run ios       # iOS device/emulator
```

You need a Google Maps API key with **Maps JavaScript API** and **Places API** enabled. Get one from the [Google Cloud Console](https://console.cloud.google.com/apis/credentials).

## Default Location

Falls back to Bangalore (12.9716, 77.5946) when GPS is unavailable (e.g., running in browser without geolocation permission).

## Note

This was a proof-of-concept from 2018 exploring how to integrate Google Maps with Ionic/Angular for a location-based mobile app. Ionic 3 is outdated (current is Ionic 7+) but the Google Maps integration patterns — loading the API, running callbacks in NgZone, using Places autocomplete, managing markers — still apply.
