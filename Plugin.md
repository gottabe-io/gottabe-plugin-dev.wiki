[gottabe-plugin-dev](../README.md) / [Exports](../modules.md) / Plugin

# Interface: Plugin

Interace for plugin implementation

## Table of contents

### Methods

- [process](Plugin.md#process)

## Methods

### process

▸ **process**(`phaseParams`, `pluginContext`): `Promise`<`void`\>

The plugin stuff must be implemented in this method. The method doesn't require a result, but can be asynchronous.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `phaseParams` | [`PhaseParams`](PhaseParams.md) | the phase parameters |
| `pluginContext` | [`PluginContext`](PluginContext.md) | the plugin context |

#### Returns

`Promise`<`void`\>

#### Defined in

[gottabe_api.ts:127](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L127)
