This `README.md` is designed for a repository that showcases a custom Vue composable for mouse coordinate tracking (as seen in the first part of the video) integrated with `VueFire` and Firebase.

# Vue + Firebase Mouse Tracker Composable

This repository contains a `Vue 3` project demonstrating how to create a custom composable to track mouse coordinates and sync application state with Firebase using `VueFire`.

Inspired by the `Firebase Vue.js Crash Course`, this project explores the power of the Composition API to create reusable logic that is aware of the component lifecycle.

## 🚀 Features

- Custom Mouse Tracker Composable: A reusable useMouse function that tracks x and y coordinates using onMounted and onUnmounted lifecycle hooks.

- `VueFire` Integration: Real-time binding between `Vue and Firebase services (Firestore & Authentication)`.

- Reactive Logic: Uses `ref` and computed to handle dynamic data updates.

- Firebase Emulator Suite: Local development setup to test Firebase features without hitting cloud quotas.

## 🛠️ Project Setup

1. Enable Firebase Web Frameworks
   This project uses the experimental `Firebase CLI` feature to automatically detect Vite.

```bash
firebase experiments:enable webframeworks 2. Install Dependencies
```

```
npm install 3. Run Locally with Emulators
```

````bash
npm run firebase
This command starts the Firebase Local Emulator Suite and the Vite Dev Server simultaneously.```

📂 Key Code Structure
The useMouse Composable
The core logic for tracking mouse movement, refactored into a clean, reusable function:

```typeScript
// src/composables/useMouse.js
import { ref, onMounted, onUnmounted } from 'vue'

export function useMouse() {
const x = ref(0)
const y = ref(0)

function update(event) {
x.value = event.pageX
y.value = event.pageY
}

onMounted(() => window.addEventListener('mousemove', update))
onUnmounted(() => window.removeEventListener('mousemove', update))

return { x, y }
}
````

## Integrating VueFire

Configured in main.js to provide Firebase services throughout the app:

```javaScript
import { VueFire, VueFireAuth } from 'vuefire'
import { firebaseApp } from './firebase'

app.use(VueFire, {
firebaseApp,
modules: [VueFireAuth()],
})
```

## 📖 What I Learned (Tutorial Roadmap)

Based on the `Firebase crash course`, this repo covers:

- Lifecycle Hooks: Using onMounted to setup event listeners and onUnmounted to prevent memory leaks [01:18].

- Refactoring to Composables: Moving logic into standalone functions that remain "component-aware" [02:14].

- `VueFire` Auth: Using useCurrentUser to monitor authentication state in real-time [09:28].

- Protected Routes: Implementing Navigation Guards with Vue Router to shield Firestore data [11:11].

- Firestore Bindings: Using useCollection and useDocument for zero-boilerplate data syncing [14:41].

- Reactive Priming: Passing data through the router while maintaining reactivity [14:14].

## 🌐 Deployment

To deploy to `Firebase` Hosting:

```bash
firebase deploy
```

## 🔗 Links

Original Tutorial: [Vue.js and Firebase crash course (Firebase YouTube)](https://www.youtube.com/watch?v=N-CS73eHld0)

Documentation: [VueFire Docs](https://vuefire.vuejs.org/)
