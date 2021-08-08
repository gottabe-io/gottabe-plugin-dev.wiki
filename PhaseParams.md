[gottabe-plugin-dev](../README.md) / [Exports](../modules.md) / PhaseParams

# Interface: PhaseParams

Interface for the phase parameters used in plugins

## Table of contents

### Properties

- [buildConfig](PhaseParams.md#buildconfig)
- [commandOptions](PhaseParams.md#commandoptions)
- [currentTarget](PhaseParams.md#currenttarget)
- [defaultPrevented](PhaseParams.md#defaultprevented)
- [inputFiles](PhaseParams.md#inputfiles)
- [phase](PhaseParams.md#phase)
- [previousPhaseParams](PhaseParams.md#previousphaseparams)
- [solvedDependencies](PhaseParams.md#solveddependencies)

### Methods

- [preventDefault](PhaseParams.md#preventdefault)

## Properties

### buildConfig

• **buildConfig**: [`BuildConfig`](BuildConfig.md)

#### Defined in

[gottabe_api.ts:219](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L219)

___

### commandOptions

• **commandOptions**: [`CommandLineOptions`](CommandLineOptions.md)

#### Defined in

[gottabe_api.ts:221](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L221)

___

### currentTarget

• **currentTarget**: [`TargetConfig`](TargetConfig.md)

#### Defined in

[gottabe_api.ts:220](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L220)

___

### defaultPrevented

• **defaultPrevented**: `boolean`

#### Defined in

[gottabe_api.ts:226](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L226)

___

### inputFiles

• **inputFiles**: `string`[]

#### Defined in

[gottabe_api.ts:222](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L222)

___

### phase

• **phase**: [`Phase`](../enums/Phase.md)

#### Defined in

[gottabe_api.ts:223](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L223)

___

### previousPhaseParams

• `Optional` **previousPhaseParams**: [`PhaseParams`](PhaseParams.md)

#### Defined in

[gottabe_api.ts:224](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L224)

___

### solvedDependencies

• `Optional` **solvedDependencies**: [`PackageInfo`](PackageInfo.md)[]

#### Defined in

[gottabe_api.ts:225](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L225)

## Methods

### preventDefault

▸ **preventDefault**(): `void`

#### Returns

`void`

#### Defined in

[gottabe_api.ts:227](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L227)
