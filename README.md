<h1 align="center">✅ Today (To-Do List)</h1>
<p align="center">A daily to-do app built around one "Focus" task — installable on phone or desktop, works offline.</p>

<p align="center">
  <a href="https://shoaibul0926.github.io/todo-app/"><img src="https://img.shields.io/badge/Live%20App-Today%20To--Do-FFD84D?style=flat-square&labelColor=1B2340&logo=todoist&logoColor=FFD84D" alt="Today to-do app live"></a>
  <a href="https://github.com/shoaibul0926/todo-app/releases/download/latest/todo-app.apk"><img src="https://img.shields.io/badge/Download-Android%20APK-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android APK"></a>
  <img src="https://img.shields.io/badge/Tests-48%20passing-2ea44f?style=flat-square">
  <img src="https://img.shields.io/badge/Status-Public-2ea44f?style=flat-square">
</p>

---

### 🚀 Features

- ✍️ Task essentials: add tasks with a priority (low / medium / high) and an optional due date, edit a title in place, and tick tasks off with an animated strike-through before the task drops to the bottom of the list
- 🎯 Focus card: pin the one task that matters most to a highlighted card at the top of the page
- ⏰ Smart due dates: "Due today", "Due tomorrow", and overdue tasks flagged in red
- 🔎 All / To do / Done filters, a live progress bar, and a running "tasks left" summary
- ↩️ Undo: deleting a task or clearing all completed tasks shows a toast with an Undo button
- 🌗 Light and dark themes that follow the system, keyboard-accessible controls, reduced-motion support
- 📲 Installable PWA: web manifest, maskable app icons, and a hand-written service worker that precaches the app (including web fonts) so it loads offline
- 📱 Android app via the same codebase wrapped with Capacitor; installs on iPhone/iPad straight from Safari's Add to Home Screen

### 🧪 Architecture

Business logic (add, toggle, edit, filter and sort, due dates, undo) lives in pure TypeScript under `src/domain/`, covered by 48 automated Vitest tests, independent of the UI. Storage sits behind a swappable adapter interface (`src/storage/adapter.ts`) — browser storage today, so a cloud backend could be added later without touching React code.

```
todo-app/
├── src/
│   ├── domain/        tasks, due dates, focus, view/filter, progress — pure TS, unit-tested
│   ├── storage/        adapter interface + implementation
│   ├── components/     React UI
│   └── useTodos.ts      hook wiring domain + storage to the UI
├── public/              manifest, icons, service worker assets
└── .github/workflows/   deploy.yml (test + build + Pages), build-apk.yml (Capacitor APK)
```

### 🚀 CI/CD

A GitHub Actions workflow runs the test suite and production build on every push to `main`, then deploys to GitHub Pages — a failing test blocks the deploy. A second workflow builds the Android APK with Capacitor and publishes it to a GitHub Release.

### 🖥️ Run it locally

```bash
npm install
npm run dev      # start the dev server
npm test         # run the Vitest suite
npm run build    # type-check + production build
```

```
React · TypeScript · Vite · Vitest · Service Worker (PWA) · Capacitor · GitHub Actions · GitHub Pages
```
