# Using `x-data` in Alpine.js via Script or External Tag

Alpine.js usually defines state inline using the `x-data` directive, but sometimes you want to keep logic in a `<script>` or load it from another tag.  
This guide shows different ways to set up `x-data`.

---

## 1. Inline with a Function
You can return an object from a JavaScript function and pass it to `x-data`.

```html
<div x-data="appData()">
    <p x-text="message"></p>
</div>

<script>
function appData() {
    return {
        message: "Hello from Alpine via script!"
    }
}
</script>

```

## 2. Inline with a Function

Define your data logic in a function inside 
```html
<div x-data="appData()">
    <p x-text="message"></p>
</div>

<script>
function appData() {
    return {
        message: "Hello from a function"
    }
}
</script>
```

## 3. Using Alpine.data()
```html
<div x-data="myComponent">
    <p x-text="message"></p>
</div>

<script>
document.addEventListener('alpine:init', () => {
    Alpine.data('myComponent', () => ({
        message: 'Hello from Alpine.data!'
    }))
})
</script>
```

## 4. Global Object Reference

Bind x-data to a global object defined on window.

```html
<script>
window.sharedState = {
    message: "Shared global state"
}
</script>

<div x-data="sharedState">
    <p x-text="message"></p>
</div>

```

## 5. JSON Injection via script Tag
Useful when rendering server-side data.

```html
<script type="application/json" id="app-data">
{
  "message": "Loaded from JSON tag"
}
</script>

<div x-data="JSON.parse(document.getElementById('app-data').textContent)">
    <p x-text="message"></p>
</div>
```


## 6. External JSON / API Fetch
Load data dynamically when the component initializes.
```html
<div x-data="{
        message: '',
        async init() {
            const res = await fetch('/data.json')
            const data = await res.json()
            this.message = data.message
        }
    }">
    <p x-text="message"></p>
</div>
```

## 7. Merging Inline and Script
Combine inline data with external functions.
```html
<div x-data="{ ...extraData(), message: 'Inline + Script' }">
    <p x-text="message + ' / ' + extra"></p>
</div>

<script>
function extraData() {
    return { extra: "From script" }
}
</script>
```

## 8. Passing Props via x-bind
Use x-bind to pass values into x-data.
```html
<div x-data="{ user: $el.dataset.user }" data-user="John">
    <p x-text="user"></p>
</div>
```

## 9. Alpine Stores (for Shared State)

When you need global reactive state across multiple components.
```html
<div x-data>
    <button @click="$store.counter.count++">Increment</button>
</div>

<div x-data>
    <p x-text="$store.counter.count"></p>
</div>

<script>
document.addEventListener('alpine:init', () => {
    Alpine.store('counter', {
        count: 0
    })
})
</script>
```

