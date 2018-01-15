### What is UniDict API
our API has some usefull features, like, the possibility to Blacklist ItemStacks directly from other mods.

also, it has a Resource Gathering API, our CraftTweaker support only exists because of UniDict API.

### How to use UniDict API?
in order to use it, you must download our -dev.jar, it is avaiable for almost all UniDict versions.
after, you must include it on your project as a dependency.

### How many files does UniDict API have?
for now, just one.

### How to Blacklist an ItemStack?
there is an static method on our API, [`addItemStackToBlackList(ItemStack)`](https://github.com/WanionCane/UniDict/blob/1.12.2/src/main/java/wanion/unidict/api/UniDictAPI.java#L53), just pass any ItemStacks that you want to Blacklist.

### How does the Resource Gathering works?
UniDict is an unification mod, in order to it to work, it needed to gather Resouces, though, a lot of these Resources were unused, then we decided to move it to our API, in order to this gathering be somehow usefull.

### How to Gather Resources?
UniDict API Resource Gathering may be a bit memory-heavy, so, please do not create a static final reference to it, otherwise we may endup having a [memory leak](https://en.wikipedia.org/wiki/Memory_leak).

In order to use it, you first need to get the it's instance, by calling [`wanion.unidict.UniDict.getAPI()`](https://github.com/WanionCane/UniDict/blob/1.12.2/src/main/java/wanion/unidict/UniDict.java#L71)

**Note**: you can only get this instance up to the end of the **LoadComplete** LoadStage, trying to get it later will result in a [NullPointerException](https://en.wikipedia.org/wiki/Null_pointer).

then, with the instance, you can just call [`wanion.unidict.api.UniDictAPI.getResources(String...)`](https://github.com/WanionCane/UniDict/blob/1.12.2/src/main/java/wanion/unidict/api/UniDictAPI.java#L64).

it require some strings, these strings are the kinds that you want and them will act like a filter, like, you can pass it `"ore", "ingot"`, and it will return a List<Resource> that all Resources contains ores and ingots, so you don't have to check one by one if it really has the "kinds" that you want.

**Note**  : to check all the avaiable kinds, enable `B:kindsDump` in `config/unidict/UniDict.cfg`.

**Note2** : since the kinds are dynamically generated, the kinds list may vary depending on the mods that you have installed.

### Why UniDictAPI would be usefull to my mod?
when we create a mod that adds processing, we have a few options in order to create our recipes:
1. we **hardcode** the Recipes directly on the source code.
2. we **create** our own Resource Gathering.

on the first case, we would have to hardcode absolutely all the Recipes, which can quickly become boring

on the second case, it will take a lot of time...

using **UniDictAPI**, you don't have to worry about these boring stuffs, so you can focus on what really matters, your mod.

### Is there any usage example?
take a look on [this](https://gist.github.com/WanionCane/ca394345182d13c1f3064573a1aa13c7).

that's all, within **7** source lines, you just created the recipes for some kind of ore doubling machine.