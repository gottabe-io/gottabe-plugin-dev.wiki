[gottabe-plugin-dev](../README.md) / [Exports](../modules.md) / PackageInfo

# Interface: PackageInfo

Package information extracted from the build configuration of a package.

## Table of contents

### Properties

- [artifactId](PackageInfo.md#artifactid)
- [build](PackageInfo.md#build)
- [checksum](PackageInfo.md#checksum)
- [dependencies](PackageInfo.md#dependencies)
- [dirs](PackageInfo.md#dirs)
- [groupId](PackageInfo.md#groupid)
- [includeDir](PackageInfo.md#includedir)
- [scope](PackageInfo.md#scope)
- [version](PackageInfo.md#version)

## Properties

### artifactId

• **artifactId**: `string`

Artifact identifier of the package

#### Defined in

[gottabe_api.ts:31](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L31)

___

### build

• `Optional` **build**: [`BuildConfig`](BuildConfig.md)

The original build configuration

#### Defined in

[gottabe_api.ts:43](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L43)

___

### checksum

• **checksum**: `string`

The checksum of the files of the package for the current target

#### Defined in

[gottabe_api.ts:47](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L47)

___

### dependencies

• **dependencies**: [`PackageInfo`](PackageInfo.md)[]

The dependencies of this package

#### Defined in

[gottabe_api.ts:55](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L55)

___

### dirs

• **dirs**: `any`

Directories for the files

#### Defined in

[gottabe_api.ts:51](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L51)

___

### groupId

• **groupId**: `string`

Group identifier of the package

#### Defined in

[gottabe_api.ts:27](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L27)

___

### includeDir

• `Optional` **includeDir**: `string`

Include directory

#### Defined in

[gottabe_api.ts:39](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L39)

___

### scope

• **scope**: `string`[]

The current scope of this package

#### Defined in

[gottabe_api.ts:59](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L59)

___

### version

• **version**: `string`

Version of the package

#### Defined in

[gottabe_api.ts:35](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/gottabe_api.ts#L35)
