### What is a Module?
a module, is, basically, several integrations packed together.

### Which Modules are curently avaiable?
curently, there is just one:
* [Integration Module](https://github.com/WanionCane/UniDict/wiki/integrations).

### Can I create my own module and distribute it?
yes, you can, and UniDict will load it.

### How to create a UniDict Module?

first, you must use the following annotation on your class: `wanion.unidict.UniDict.Module`

and, you must extend `wanion.lib.module.AbstractModule` and implement just one method `init()`

for a reference, check `wanion.unidict.integration.IntegrationModule` or [click here](https://github.com/WanionCane/UniDict/blob/1.12.2/src/main/java/wanion/unidict/integration/IntegrationModule.java).

### If I create a module, Will UniDict help me to spread it?

we will, just contact us.