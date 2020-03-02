The zen class names of the crafting table handlers are:
* `mods.lotr.ct.angmar`
* `mods.lotr.ct.blueDwarves`
* `mods.lotr.ct.dale`
* `mods.lotr.ct.dolAmroth`
* `mods.lotr.ct.dolGuldur`
* `mods.lotr.ct.dorwinion`
* `mods.lotr.ct.dunland`
* `mods.lotr.ct.dwarves`
* `mods.lotr.ct.lothlorien`
* `mods.lotr.ct.gondor`
* `mods.lotr.ct.gulf`
* `mods.lotr.ct.gundabad`
* `mods.lotr.ct.halfTrolls`
* `mods.lotr.ct.highElves`
* `mods.lotr.ct.hobbits`
* `mods.lotr.ct.isengard`
* `mods.lotr.ct.mordor`
* `mods.lotr.ct.moredain`
* `mods.lotr.ct.nearHarad`
* `mods.lotr.ct.rangers`
* `mods.lotr.ct.rhun`
* `mods.lotr.ct.rivendell`
* `mods.lotr.ct.rohan`
* `mods.lotr.ct.tauredain`
* `mods.lotr.ct.umbar`
* `mods.lotr.ct.woodElves`

## Zen Methods:

### `addShaped(result, ingredients)`
Adds a new shaped recipe with the specified ingredients and the specified output to the faction crafting table. `ingredients` is a two-dimensional array representing the crafting grid. Use `null` as ingredient item to represent empty slots.
#### Parameter constraints:
* `result` musn't be null
* `ingredients` mustn't be null

### `addShapedMirrored(result, ingredients)`
Like `addShaped(result, ingredients)`, additionally it also adds the horizontally mirrored recipe.

### `addShapeless(result, ingredients)`
Adds a new shapeless recipe with the specified ingredients and the specified output to the faction crafting table.
`ingredients` is a one-dimensional array containing the ingredients - because the recipe is shapeless, the order doesn't matter.
#### Parameter constraints:
* `result` musn't be null
* `ingredients` mustn't be null

### `removeShaped(result, ingredients)`
Removes the shaped recipes from the faction crafting table matching the specified criteria. `ingredients` can be null, which means that all shaped recipes producing the `output` result will be removed. `ingredients` is a two-dimensional array representing the crafting grid with `null` for empty slots.
#### Parameter constraints:
* `result` musn't be null

### `remvoveShapeless(result, ingredients)`
Removes the shapeless recipes from the faction crafting table matching the specified criteria. `ingredients` can be null, which means that all shapeless recipes producing the `output` result will be removed. `ingredients` is a one-dimensional array containing the ingredients.
#### Parameter constraints:
* `result` musn't be null