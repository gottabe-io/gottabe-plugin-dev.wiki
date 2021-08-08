[gottabe-plugin-dev](../README.md) / [Exports](../modules.md) / PackageManager

# Interface: PackageManager

Provide methods to manage packages

## Table of contents

### Methods

- [downloadPackage](PackageManager.md#downloadpackage)
- [isInCache](PackageManager.md#isincache)
- [loadPackage](PackageManager.md#loadpackage)
- [packageProject](PackageManager.md#packageproject)
- [publish](PackageManager.md#publish)
- [publishLocal](PackageManager.md#publishlocal)
- [updatePackage](PackageManager.md#updatepackage)

## Methods

### downloadPackage

▸ **downloadPackage**(`packageInfo`, `servers`, `arch?`, `platform?`, `toolchain?`): `Promise`<[`PackageInfo`](PackageInfo.md)\>

Download a package from a list of servers. The method searches among the servers and downloads the package from the first it finds. Can be platform specific if it is specified.

#### Parameters

| Name | Type |
| :------ | :------ |
| `packageInfo` | [`PackageInfo`](PackageInfo.md) |
| `servers` | `string`[] |
| `arch?` | `string` |
| `platform?` | `string` |
| `toolchain?` | `string` |

#### Returns

`Promise`<[`PackageInfo`](PackageInfo.md)\>

a promise to the package info

#### Defined in

[gottabe_api.ts:297](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L297)

___

### isInCache

▸ **isInCache**(`packageInfo`, `arch`, `platform`, `toolchain`): `Promise`<`boolean`\>

Checks if the package is in cache. If architecture, platform and toolchain it checks only the platform specific files.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `packageInfo` | [`PackageInfo`](PackageInfo.md) | the package info |
| `arch` | `string` | the architecture |
| `platform` | `string` | the platform |
| `toolchain` | `string` | the toolchain |

#### Returns

`Promise`<`boolean`\>

true, if the package is in cache

#### Defined in

[gottabe_api.ts:276](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L276)

___

### loadPackage

▸ **loadPackage**(`packageInfo`, `arch`, `platform`, `toolchain`): `Promise`<[`PackageInfo`](PackageInfo.md)[]\>

Load a package into the build directory. If the package is not in cache, it throws an error.

#### Parameters

| Name | Type |
| :------ | :------ |
| `packageInfo` | [`PackageInfo`](PackageInfo.md) |
| `arch` | `string` |
| `platform` | `string` |
| `toolchain` | `string` |

#### Returns

`Promise`<[`PackageInfo`](PackageInfo.md)[]\>

an array with all dependency packages

#### Defined in

[gottabe_api.ts:286](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L286)

___

### packageProject

▸ **packageProject**(`project`): `Promise`<[`PackageInfo`](PackageInfo.md)\>

Create a package for the project using a build previously made

#### Parameters

| Name | Type |
| :------ | :------ |
| `project` | [`Project`](Project.md) |

#### Returns

`Promise`<[`PackageInfo`](PackageInfo.md)\>

a promise to the package info

#### Defined in

[gottabe_api.ts:332](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L332)

___

### publish

▸ **publish**(`project`, `server`, `username`, `password`): `Promise`<[`PackageInfo`](PackageInfo.md)\>

Publish the package in the specified server

#### Parameters

| Name | Type |
| :------ | :------ |
| `project` | [`Project`](Project.md) |
| `server` | `string` |
| `username` | `string` |
| `password` | `string` |

#### Returns

`Promise`<[`PackageInfo`](PackageInfo.md)\>

a promise to the package info

#### Defined in

[gottabe_api.ts:325](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L325)

___

### publishLocal

▸ **publishLocal**(`project`): `Promise`<[`PackageInfo`](PackageInfo.md)\>

Publish the package in the local repository

#### Parameters

| Name | Type |
| :------ | :------ |
| `project` | [`Project`](Project.md) |

#### Returns

`Promise`<[`PackageInfo`](PackageInfo.md)\>

a promise to the package info

#### Defined in

[gottabe_api.ts:315](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L315)

___

### updatePackage

▸ **updatePackage**(`packageInfo`, `servers`): `Promise`<[`PackageInfo`](PackageInfo.md)\>

Check in the servers if the checksum of the files is the same, otherwise update the files.

#### Parameters

| Name | Type |
| :------ | :------ |
| `packageInfo` | [`PackageInfo`](PackageInfo.md) |
| `servers` | `string`[] |

#### Returns

`Promise`<[`PackageInfo`](PackageInfo.md)\>

a promise to the package info

#### Defined in

[gottabe_api.ts:308](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L308)
