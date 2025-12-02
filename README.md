# fitness-class-scheduler-lite

This template should help get you started developing with Vue 3 in Vite.

## Recommended IDE Setup

[VS Code](https://code.visualstudio.com/) + [Vue (Official)](https://marketplace.visualstudio.com/items?itemName=Vue.volar) (and disable Vetur).

## Recommended Browser Setup

- Chromium-based browsers (Chrome, Edge, Brave, etc.):
  - [Vue.js devtools](https://chromewebstore.google.com/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd) 
  - [Turn on Custom Object Formatter in Chrome DevTools](http://bit.ly/object-formatters)
- Firefox:
  - [Vue.js devtools](https://addons.mozilla.org/en-US/firefox/addon/vue-js-devtools/)
  - [Turn on Custom Object Formatter in Firefox DevTools](https://fxdx.dev/firefox-devtools-custom-object-formatters/)

## Customize configuration

See [Vite Configuration Reference](https://vite.dev/config/).

## Project Setup

This is a small Vue 3 (Vite) single-page app that implements a simple Fitness Class Scheduler (Lite).

### Features

- Add classes with: name, coach, date, time, capacity
- Validation for all fields
- Delete scheduled sessions
- Shows a friendly empty state when no sessions are present
- Total session count (computed)
- Data persisted to `localStorage` so sessions survive page reloads

### Install

```powershell
npm install
```

### Run (development)

```powershell
npm run dev
```

### Build (production)

```powershell
npm run build
```

### Notes

- After running the dev server, open the app in your browser (usually at `http://localhost:5173`).
- The `Home` page contains the scheduler form and session list.
- You can take a screenshot of the running app and add it to this README if needed for submission.
