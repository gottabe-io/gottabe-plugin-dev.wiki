Welcome to the GottaBe Plugin Development API wiki!
Here you can find resources for plugin development.

# API Docs
### Namespaces

- [ArtifactTypes](ArtifactTypes.md)
- [DependencyScopes](DependencyScopes.md)

### Enumerations

- [Phase](Phase.md)

### Interfaces

- [BuildConfig](BuildConfig.md)
- [CommandLineOptions](CommandLineOptions.md)
- [LinkOptions](LinkOptions.md)
- [Options](Options.md)
- [PackageConfig](PackageConfig.md)
- [PackageInfo](PackageInfo.md)
- [PackageManager](PackageManager.md)
- [PhaseParams](PhaseParams.md)
- [Plugin](Plugin.md)
- [PluginConfig](PluginConfig.md)
- [PluginContext](PluginContext.md)
- [PluginDescriptor](PluginDescriptor.md)
- [Project](Project.md)
- [TargetConfig](TargetConfig.md)

# Creating a plugin
Creating a GottaBe plugin is an easy task. You just have to create a class implementing the interface Plugin and export it. See the example bellow:

```typescript
import { PhaseParams, Plugin, PluginContext } from 'gottabe-plugin-dev';
export class MyPlugin implements Plugin {
    async process(phaseParams: PhaseParams, pluginContext: PluginContext): Promise<void> {
        // do something
    }
}
```

# Building the plugin
Plugins must be constructed in such a way that they include any dependencies used on them. A commonly used package for bundling dependencies is browserify. Thus, if the plugin was typescripted and browserify is being used to generate the bundle, the scripts below can be executed:

      tsc && browserify ./dist/index.js --node --standalone plugin -o ./dist/index.bundle.js

# Publishing your plugin
