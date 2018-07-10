Loopback Mixins are defined as a function:

```Javascript
  module.exports = function(model, options){
    // do your magic
  }
```

To make the Mixins available to the models one has to either add the source dir (or the files) to the `_meta` section of the `model-config.json`:

```JSON
{
  "_meta": {
    "mixins": [
      "loopback/server/mixins",
      "../mixindir/relative/to/the/appRootDir",
      "@joinbox/thingy/mixins/whuat"
    ]
  }
}
```

