Welcome to the GottaBe Plugin Development API wiki!
Here you can find resources for plugin development.

# API Docs

# Creating a plugin
Creating a GottaBe plugin is an easy task. You just have to create a class implementing the interface Plugin and export it. A static constant can be defined in the class to specify the phases when the plugin is going to be called. See the example bellow:
```typescript
import { Phase, Plugin } from 'gottabe-plugin-dev';
export class MyPlugin implements Plugin {
    static const phases: Phase[] = [Phase.COMPILE, Phase.LINK];
    async process(phaseParams: PhaseParams, pluginContext: PluginContext): Promise<void> {
        // do something
    }
}
```
