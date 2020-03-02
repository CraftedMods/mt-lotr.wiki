## Millstone
**Zen class**: `mods.lotr.millstone`
### Zen Methods:

#### `addRecipe(ingredient, result, chance)`
Adds a new recipe to the millstone. The `ingredient` item stack will be processed into `result`item stack, with the specified `chance`. If a recipe which processes the specified `ingredient` is already present, it'll be overridden, and a warning will be logged.
##### Parameters constraints:
* `ingredient` musn't be null
* `result` musn't be `null`
* `chance` has to be between `0` and `1`.

#### `addRecipe(ingredient, result)`
Like `addRecipe(ingredient, result, 1)`.

#### `removeRecipe(ingredient, result, chance)`
Removes the recipe with the specified `ingredient` item stack, `result` item stack and `chance` from the millstone.
If no such recipe exists, an error message will be logged.
##### Parameters constraints:
* `ingredient` musn't be null
* `result` musn't be `null`
* `chance` has to be between `0` and `1`.

#### `removeRecipe(ingredient, result)`
Like `removeRecipe(ingredient, result, chance)`, but the `chance` won't be checked.

#### `removeRecipe(result)`
Like `removeRecipe(ingredient, result, chance)`, but the `chance` and `ingredient` won't be checked. This can remove several recipes.