If you are developing a preset and want to use a preset as inheritance that has never been used before, you will need to add it to the inheritance scripts manually. There're two places where you have to add them, one that makes it work for CLI and another that makes it work for Browser.

In `build/presets/index.js`:
```js
// Load the basic presets. All preset used as part of inheritance must be here.
    exports = [
      require('./casual'),
      require('./safe'),
      require('./adventure'),
      require('./nimble'),
      require('./open'),
    ]
    // We will use this to know which preset we loaded already. If you add any new inheritance preset, add it here.
    let loadedPresets = ["casual", "safe", "adventure", "nimble", "open"]  
```
Add it to the list of exports (ex. `require ('./new-preset')`) and then add the preset id to the loadedPresets list: `["casual", "safe", "adventure", "nimble", "open", "new-preset"]`

Then, in `src/worker.js` go to the loadBrowser function:
```js
importScripts(
      'https://cdnjs.cloudflare.com/ajax/libs/seedrandom/3.0.1/seedrandom.min.js',
      url + 'src/constants.js',
      url + 'src/enemies.js',
      url + 'src/errors.js',
      url + 'src/extension.js',
      url + 'src/items.js',
      url + 'src/relics.js',
      url + 'src/util.js',
      url + 'build/presets/casual.js',
      url + 'build/presets/safe.js',
      url + 'build/presets/adventure.js',
      url + 'build/presets/nimble.js',
      url + 'build/presets/open.js',
      url + 'src/randomize_items.js',
      url + 'src/randomize_relics.js',
      url + 'src/ecc-edc-recalc-js.js',
    )
    let loadedPresets = ["casual", "safe", "adventure", "nimble", "open"]
```
And add it to the importScripts call like this: `url + build/presets/new-preset.js` and like in index.js, add it to the loadedPresets list. And that's all you need to add a new preset as inheritance!