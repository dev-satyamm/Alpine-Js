# Learn Alpine.js with Me 🏔️

Alpine.js is a lightweight JavaScript framework that gives you the power of Vue/React, but in a much smaller package.  
Think of it as **Tailwind for JavaScript** — minimal, declarative, and easy to drop into any project.

This README will guide you through **all the major features** and **directives** in Alpine.js with examples.

---

## 🚀 Why Alpine.js?

- **Lightweight** → ~10KB min+gzip
- **No build tools required** → just a `<script>` tag
- **Declarative** → HTML-first approach
- **Reactive** → state updates automatically reflect in the UI
- **Composable** → works well with Tailwind CSS and server-rendered apps
- **Great for sprinkles** → add interactivity without a full SPA

---

## 📦 Installation

### CDN
```html
<script src="https://unpkg.com/alpinejs" defer></script>

```

### 🧠 Core Concepts

State (x-data) → Holds your reactive data

Bindings (x-bind) → Bind attributes dynamically

Events (x-on) → Handle user interactions

Reactivity → Data updates automatically update the DOM

## 📖 Alpine.js Directives

Here’s a full list of Alpine directives with examples:

1. x-data → Declare State
    ```html
    <div x-data="{ message: 'Hello Alpine!' }">
    <p x-text="message"></p>
    </div>
    ```

2. x-text → Update Text Content
    ```html
    <p x-text="'Hello ' + name"></p>
    ```
3. x-html → Render Raw HTML

     ```html
    <div x-data="{ html: '<strong>Bold Text</strong>' }">
        <div x-html="html"></div>
    </div>  
    ```
4. x-bind → Bind Attributes
     ```html
    <button x-bind:disabled="isDisabled">Click</button>

    <button :disabled="isDisabled">Click</button>
    ```
5. x-on → Event Listeners
     ```html
    <button x-on:click="count++">Clicked <span x-text="count"></span> times</button>
    ```
    Shortcut:
     ```html
    <button @click="count++">Click Me</button>
    ```
6. x-model → Two-way Data Binding
     ```html
    <div x-data="{ name: '' }">
    <input x-model="name" placeholder="Enter name">
    <p>Hello, <span x-text="name"></span></p>
    </div>
    ```


7. x-show → Conditional Visibility
     ```html
    <div x-show="isOpen">I am visible!</div>
    ```

8. x-if → Conditional Rendering
     ```html
    <template x-if="loggedIn">
        <p>Welcome back!</p>
    </template>
    ```
9. x-for → Looping
     ```html
    <ul>
    <template x-for="item in items" :key="item">
        <li x-text="item"></li>
    </template>
    </ul>
    ```
10. x-transition → Transitions
     ```html
    <div x-show="open" x-transition>
    I fade in and out!
    </div>
    ```
11. x-cloak → Prevent Flash of Unstyled Content
     ```html
    <div x-data="{ open: false }" x-cloak>
    <p>Hidden until Alpine is ready</p>
    </div>
    ```
    [x-cloak] { display: none !important; }
    

12. x-init → Run Code on Init
     ```html
    <div x-data="{ time: '' }" x-init="time = new Date().toLocaleTimeString()">
    <p x-text="time"></p>
    </div>
    ```
13. x-ref → DOM References
     ```html
    <div x-data>
    <input x-ref="input">
    <button @click="$refs.input.focus()">Focus Input</button>
    </div>
    ```
14. x-effect → Reactive Side Effects
     ```html
    <div x-data="{ count: 0 }" x-effect="console.log(count)">
    <button @click="count++">Increment</button>
    </div>
    ```
15. x-ignore → Ignore Elements
    ```html
    <div x-ignore>
    <!-- Alpine won’t process this -->
    </div>
    ```
16. x-id → Unique IDs
     ```html
    <div x-data x-id="['input']">
    <label :for="$id('input')">Name</label>
    <input :id="$id('input')">
    </div>
    ```
## 🪄 Magic Properties

Alpine provides special **magic properties** you can use inside your components:

- **`$el`** → Current element  
- **`$refs`** → DOM references  
- **`$store`** → Global store  
- **`$watch`** → Watch reactive properties  
- **`$nextTick`** → Run code after DOM updates  
- **`$id()`** → Unique IDs  
- **`$dispatch`** → Fire custom events  

**Example:**

```html
<div x-data="{ count: 0 }" x-init="$watch('count', value => console.log(value))">
  <button @click="count++">Increment</button>
</div>
```

## 🏪 Stores (Global State)

Stores let you share reactive state across multiple Alpine components.

```html
<div x-data>
  <button @click="$store.counter.count++">Increment</button>
</div>

<div x-data>
  <p x-text="$store.counter.count"></p>
</div>

<script>
document.addEventListener('alpine:init', () => {
  Alpine.store('counter', { count: 0 })
})
</script>
```


## ✨ Putting It All Together

Here’s a complete example combining several Alpine features:
```html
<div x-data="{ open: false, items: ['One', 'Two', 'Three'] }">
  <button @click="open = !open">Toggle List</button>

  <ul x-show="open" x-transition>
    <template x-for="item in items" :key="item">
      <li x-text="item"></li>
    </template>
  </ul>
</div>
```