
# Creating a Dual-Environment Module (CLI + Browser)

This guide describes how to add a new JavaScript module to the SotN Randomizer using the **IIFE + `window.sotnRando` namespace** pattern already used throughout `src/`.

---

## 1. How the architecture works

The project does **not** use a bundler for the web UI. Instead:

| Environment | Loading mechanism | Global namespace |
|-------------|-------------------|------------------|
| **CLI** (`randomize`) | Node.js `require()` | None (CommonJS modules) |
| **Browser** (`randomizer.html`) | `<script>` tags in order | `window.sotnRando` |

Every shared module follows the same contract:

1. Wrap all code in an IIFE that receives `self` (the global object in browser, or `null` in Node).
2. Load dependencies differently depending on whether `self` is truthy.
3. Export via `module.exports` (Node) or `self.sotnRando.<name>` (browser).

```
Browser load order:
  constants.js → enemies.js → ... → util.js → your_module.js → ... → core_randomizer.js → browser.js
                                         ↑                              ↑
                                   registers on                    reads from
                                   window.sotnRando                window.sotnRando
```

---

## 2. Step-by-step: create a new module

### Step 1 — Create the file

Add a new file under `src/`, for example `src/my_feature.js`.

### Step 2 — Use the standard IIFE skeleton

```javascript
(function(self) {

  // 1. Declare dependency variables
  let util
  let constants

  // 2. Load dependencies (browser vs Node)
  if (self) {
    util = self.sotnRando.util
    constants = self.sotnRando.constants
  } else {
    util = require('./util')
    constants = require('./constants')
  }

  // 3. Module implementation
  function doSomething(data, rng) {
    // use util, constants, etc.
    return data
  }

  // 4. Define what you export
  const exports = {
    doSomething: doSomething,
  }

  // 5. Dual export
  if (self) {
    self.sotnRando = Object.assign(self.sotnRando || {}, {
      myFeature: exports,
    })
  } else {
    module.exports = exports
  }

})(typeof(self) !== 'undefined' ? self : null)
```

**Key points:**

- The IIFE argument is `typeof(self) !== 'undefined' ? self : null`.
  - In the browser, `self === window` → dependencies come from `self.sotnRando`.
  - In Node, `self` is `null` → dependencies come from `require()`.
- Always use `Object.assign(self.sotnRando || {}, { ... })` so you **merge** into the namespace instead of overwriting it.
- Pick **one camelCase property name** for the browser export (e.g. `myFeature`, `optionsArray`, `applyAccessibilityPatches`).

---

### Step 3 — Reference other existing modules

Declare each dependency with `let` at the top, then branch on `self`:

```javascript
let util
let constants
let errors
let relics

if (self) {
  util = self.sotnRando.util
  constants = self.sotnRando.constants
  errors = self.sotnRando.errors
  relics = self.sotnRando.relics
} else {
  util = require('./util')
  constants = require('./constants')
  errors = require('./errors')
  relics = require('./relics')
}
```

This matches modules like `accessibility_patches.js`, `randomize_relics.js`, and `util.js`.

#### Available `sotnRando` properties (common examples)

| Property | Source file | Typical use |
|----------|-------------|-------------|
| `constants` | `constants.js` | Game constants, extensions, URLs |
| `util` | `util.js` | Patch helpers, preset logic, formatting |
| `errors` | `errors.js` | Custom error types |
| `items`, `relics`, `stats`, … | respective files | Game data |
| `presets` | `build/presets/*.js` | Preset definitions (browser only, loaded via script tags) |
| `randomizeRelics` | `randomize_relics.js` | Relic randomization API |
| `optionsArray` | `options_array.js` | Option metadata array |

Browse any existing module’s export block to see the exact property name:

```javascript
self.sotnRando = Object.assign(self.sotnRando || {}, {
  applyAccessibilityPatches: exports,
})
```

#### Handling circular dependencies

If module A needs module B and B needs A, avoid top-level cross-requires. Use a **lazy loader** inside a function:

```javascript
function items() {
  if (self) {
    return self.sotnRando.items
  }
  return require('./items')
}
```

This pattern is used in `randomize_relics.js` to defer loading `items` until runtime.

#### Node-only dependencies

Some modules need Node built-ins (`fs`, `crypto`, `worker_threads`). Only require them in the `else` branch:

```javascript
let fs
let crypto

if (self) {
  crypto = self.crypto   // Web Crypto API in browser
} else {
  fs = require('fs')
  crypto = require('crypto')
}
```

See `util.js` for a full example.

---

### Step 4 — Choose an export shape

The project uses three common export styles:

**A. Single function** (e.g. `accessibility_patches.js`):

```javascript
const exports = applyAccessibilityPatches

self.sotnRando = Object.assign(self.sotnRando || {}, {
  applyAccessibilityPatches: exports,
})
```

**B. Object with named members** (e.g. `randomize_relics.js`):

```javascript
const exports = {
  randomizeRelics: randomizeRelics,
  writeRelics: writeRelics,
}

self.sotnRando = Object.assign(self.sotnRando || {}, {
  randomizeRelics: exports,
})
```

**C. Plain data** (e.g. `options_array.js`):

```javascript
const exports = optionsArray

self.sotnRando = Object.assign(self.sotnRando || {}, {
  optionsArray: exports,
})
```

Use whichever fits your module. The browser property name and Node export should represent the same concept.

---

### Step 5 — Register the module in the browser

Add a `<script>` tag to `randomizer.html` **after all of its dependencies** and **before anything that consumes it**.

Example (current project order):

```html
<script src="src/util.js"></script>
<script src="src/options_array.js"></script>   <!-- depends on util -->
<script src="src/accessibility_patches.js"></script>
<!-- ... -->
<script src="src/core_randomizer.js"></script>  <!-- consumes many modules -->
<script src="src/browser.js"></script>
```

**Rule:** if your module reads `self.sotnRando.util`, then `util.js` must appear earlier in the page.

---

### Step 6 — Consume the module from other code

#### In the CLI (`randomize` or any Node entry point)

Use a normal `require()` at the top of the file:

```javascript
const myFeature = require('./src/my_feature')
// or destructure:
const { doSomething } = require('./src/my_feature')
```

Example from `randomize`:

```javascript
const util = require('./src/util')
const options_array = require('./src/options_array')
```

#### In shared modules that run in both environments (`core_randomizer.js` pattern)

Use a runtime branch with `isBrowser()` and lazy loading:

```javascript
let myFeature

function isBrowser() {
  return typeof window !== 'undefined' && typeof window.document !== 'undefined'
}

function loadRequirements(preset) {
  if (isBrowser()) {
    util = window.sotnRando.util
    myFeature = window.sotnRando.myFeature
  } else {
    util = require('./util')
    myFeature = require('./my_feature')
  }
}
```

**Important:** the browser property name must match what you exported in Step 4:

```javascript
// Correct
myFeature = window.sotnRando.myFeature

// Wrong — typo or mismatched name
myFeature = window.sotnrando.my_feature
```

#### In browser-only code (`browser.js`, `browser_utils.js`)

No `require()`. Access the namespace directly:

```javascript
const myFeature = sotnRando.myFeature
// or
window.sotnRando.optionsArray.forEach(...)
```
---

## 3. Naming conventions

| Context | Convention | Example |
|---------|------------|---------|
| File name | `snake_case.js` | `options_array.js`, `randomize_relics.js` |
| Browser export key | `camelCase` on `sotnRando` | `optionsArray`, `randomizeRelics` |
| Node `require` path | `./snake_case` | `require('./options_array')` |
| Local variable in consumer | either; stay consistent within a file | `optionsArray` in `core_randomizer.js` |

The browser key and Node export do not need identical spelling (`options_array.js` → `sotnRando.optionsArray`), but consumers must use the **browser key** in browser code and the **file path** in Node code.

---

## 4. Checklist for a new module

- [ ] File created under `src/`
- [ ] Wrapped in `(function(self) { ... })(typeof(self) !== 'undefined' ? self : null)`
- [ ] All dependencies loaded via `if (self) { ... } else { require(...) }`
- [ ] No bare `require()` at the top level without the `self` guard
- [ ] Exported with `Object.assign(self.sotnRando || {}, { ... })` in browser branch
- [ ] Exported with `module.exports` in Node branch
- [ ] `<script>` tag added to `randomizer.html` in correct order
- [ ] Consumers updated:
  - [ ] CLI: `require('./src/my_module')`
  - [ ] Shared: `loadRequirements()` or equivalent browser branch
  - [ ] Browser-only: `sotnRando.myModule`
- [ ] Tested in both environments

---

## 5. Common pitfalls

| Problem | Cause | Fix |
|---------|-------|-----|
| `require is not defined` in browser | Top-level `require()` without `self` guard | Use the dual-load pattern |
| `Cannot read properties of undefined (reading 'util')` | Script loaded before its dependency | Move `<script>` tag later in `randomizer.html` |
| Module works in CLI but not browser | Missing `<script>` tag | Add tag to `randomizer.html` |
| Module undefined in `core_randomizer` | Wrong `sotnRando` property name or typo (`sotnrando`) | Match export key exactly: `window.sotnRando.optionsArray` |
| Circular dependency crash | Mutual top-level requires | Use lazy `require()` / `self.sotnRando` inside functions |
| Implicit global in strict browser context | Forgot `let util` before assignment | Always `let` dependency variables at the top |

---

## 6. Minimal real-world example

Based on `accessibility_patches.js`:

```javascript
(function(self) {
  let util

  if (self) {
    util = self.sotnRando.util
  } else {
    util = require('./util')
  }

  function applyMyPatches(data) {
    util.assertChecksum(data)
    // ... patch logic ...
    return data
  }

  const exports = applyMyPatches

  if (self) {
    self.sotnRando = Object.assign(self.sotnRando || {}, {
      applyMyPatches: exports,
    })
  } else {
    module.exports = exports
  }
})(typeof(self) !== 'undefined' ? self : null)
```

**CLI usage:**

```javascript
const applyMyPatches = require('./src/my_patches')
applyMyPatches(data)
```

**Browser usage (after script tag is added):**

```javascript
sotnRando.applyMyPatches(data)
```

**Shared consumer (`core_randomizer.js`):**

```javascript
let applyMyPatches

function loadRequirements(preset) {
  if (isBrowser()) {
    applyMyPatches = window.sotnRando.applyMyPatches
  } else {
    applyMyPatches = require('./my_patches')
  }
}
```


