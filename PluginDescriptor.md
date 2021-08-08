[gottabe-plugin-dev](../README.md) / [Exports](../modules.md) / PluginDescriptor

# Interface: PluginDescriptor

The plugin descriptor

## Table of contents

### Properties

- [artifactId](PluginDescriptor.md#artifactid)
- [groupId](PluginDescriptor.md#groupid)
- [phases](PluginDescriptor.md#phases)
- [version](PluginDescriptor.md#version)

## Properties

### artifactId

• **artifactId**: `string`

The plugin's artifact identifier

#### Defined in

[gottabe_api.ts:107](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L107)

___

### groupId

• **groupId**: `string`

The plugin's group identifier

#### Defined in

[gottabe_api.ts:103](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L103)

___

### phases

• `Optional` **phases**: `string`[]

An array with the phases when the plugin must be called. Default is the same of all phases

#### Defined in

[gottabe_api.ts:115](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L115)

___

### version

• **version**: `string`

The version of the plugin

#### Defined in

[gottabe_api.ts:111](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L111)
