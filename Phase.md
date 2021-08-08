[gottabe-plugin-dev](../README.md) / [Exports](../modules.md) / Phase

# Enumeration: Phase

Define the possible phases of the build

## Table of contents

### Enumeration members

- [CLEAN](Phase.md#clean)
- [COMPILE](Phase.md#compile)
- [INSTALL](Phase.md#install)
- [LINK](Phase.md#link)
- [PACKAGE](Phase.md#package)
- [PUBLISH](Phase.md#publish)
- [RESOLVE\_DEPENDENCIES](Phase.md#resolve_dependencies)
- [TEST](Phase.md#test)

## Enumeration members

### CLEAN

• **CLEAN** = `0`

The cleaning phase. This phase occours when the clean task is added to the command line

#### Defined in

[base_types.ts:25](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/base_types.ts#L25)

___

### COMPILE

• **COMPILE** = `2`

The compiling phase. It occours when the build task is added to the command line

#### Defined in

[base_types.ts:33](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/base_types.ts#L33)

___

### INSTALL

• **INSTALL** = `6`

The installing phase.

#### Defined in

[base_types.ts:49](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/base_types.ts#L49)

___

### LINK

• **LINK** = `3`

The linking phase. It occours after the compile phase in the build task

#### Defined in

[base_types.ts:37](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/base_types.ts#L37)

___

### PACKAGE

• **PACKAGE** = `5`

The packaging phase. It occours when the package task is added to the command line.

#### Defined in

[base_types.ts:45](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/base_types.ts#L45)

___

### PUBLISH

• **PUBLISH** = `7`

The publishing phase.

#### Defined in

[base_types.ts:53](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/base_types.ts#L53)

___

### RESOLVE\_DEPENDENCIES

• **RESOLVE\_DEPENDENCIES** = `1`

It occours before the compile phase and it's when the dependencies are loaded

#### Defined in

[base_types.ts:29](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/base_types.ts#L29)

___

### TEST

• **TEST** = `4`

The test phase can occour when the task test is added or after the build

#### Defined in

[base_types.ts:41](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/base_types.ts#L41)
