[gottabe-plugin-dev](../README.md) / [Exports](../modules.md) / PluginConfig

# Interface: PluginConfig

Interface for a plugin configuration on the build

## Table of contents

### Properties

- [config](PluginConfig.md#config)
- [package](PluginConfig.md#package)
- [phases](PluginConfig.md#phases)

## Properties

### config

• `Optional` **config**: `any`

Additional configurations

#### Defined in

[gottabe_api.ts:145](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L145)

___

### package

• **package**: `string`

The package description following the pattern <groupId>/<artifactId>[@<version>][:<scope>]

#### Defined in

[gottabe_api.ts:137](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L137)

___

### phases

• `Optional` **phases**: `string`[]

Phases used in the current configuration. If the plugin doesn't use any of the phases specified, it will be ignored.

#### Defined in

[gottabe_api.ts:141](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L141)
