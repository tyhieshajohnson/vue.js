# Setting Up a Vue 3 Project with Vuex

Follow the steps below to create a new Vue 3 project and replace Pinia with Vuex for state management.

---

## 1. Create a New Vue Project

Open your terminal and run:

```bash
npm create vue@latest
```

---

## 2. Follow the Vue Project Setup Wizard

When prompted for the project name, enter:

```text
revision
```

> You may choose a different project name if preferred.

---

## 3. Select the Following Features

When Vue asks which features you would like to include, select:

* ✅ JSX Support
* ✅ Vue Router
* ✅ Pinia

---

## 4. Oxlint

When prompted about Oxlint, select:

```text
Yes
```

Simply press **Enter** to accept the default option.

---

## 5. Example Project Files

When asked:

```text
Skip all example code and start with a blank Vue project?
```

Select:

```text
No
```

---

## 6. Complete the Installation

Follow the remaining instructions displayed in the terminal until the project setup is complete.

---

# Replacing Pinia with Vuex

The project is initially configured with Pinia. The following steps will replace Pinia with Vuex.

---

## 7. Navigate Into Your Project

Move into your project directory:

```bash
cd revision
```

---

## 8. Remove Pinia

Run:

```bash
npm uninstall pinia
```

---

## 9. Install Vuex

Run:

```bash
npm install vuex@latest
```

---

## 10. Update `main.js`

Open:

```text
src/main.js
```

### Remove

```javascript
import { createPinia } from 'pinia'

app.use(createPinia())
```

### Add

```javascript
import store from './stores'

app.use(store)
```

### Updated `main.js`

```javascript
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
import store from './stores'

const app = createApp(App)

app.use(router)
app.use(store)

app.mount('#app')
```

---

## 11. Rename the Store File

Navigate to:

```text
src/stores
```

Rename:

```text
counter.js
```

to:

```text
index.js
```

---

## 12. Create the Vuex Store

Open:

```text
src/stores/index.js
```

Remove all existing code and replace it with:

```javascript
import { createStore } from 'vuex'

const store = createStore({
    state: {

    },

    mutations: {

    },

    actions: {

    }
})

export default store
```

---

## 13. Run the Application

Start the development server:

```bash
npm run dev
```

If everything was configured correctly, your Vue application should now be running with **Vue Router** and **Vuex** instead of **Pinia**.

---

## Project Structure

After completing the setup, your project structure should look similar to:

```text
src/
├── assets/
├── components/
├── router/
│   └── index.js
├── stores/
│   └── index.js
├── views/
├── App.vue
└── main.js
```
