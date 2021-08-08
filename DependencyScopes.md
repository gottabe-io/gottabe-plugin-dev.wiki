[gottabe-plugin-dev](../README.md) / [Exports](../modules.md) / DependencyScopes

# Namespace: DependencyScopes

Namespace for dependency scope definitions

## Table of contents

### Variables

- [COMPILE](DependencyScopes.md#compile)
- [RUNTIME](DependencyScopes.md#runtime)
- [SHALLOW](DependencyScopes.md#shallow)
- [TEST](DependencyScopes.md#test)

## Variables

### COMPILE

• `Const` **COMPILE**: `string` = `'compile'`

The dependency will be used only at compiling time.

#### Defined in

[base_types.ts:89](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/base_types.ts#L89)

___

### RUNTIME

• `Const` **RUNTIME**: `string` = `'runtime'`

The dependency is required at runtime

#### Defined in

[base_types.ts:97](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/base_types.ts#L97)

___

### SHALLOW

• `Const` **SHALLOW**: `string` = `'shallow'`

The dependency is "shallow", in other words, the dependencies of the current dependency will not be loaded. It must be used with wisdom.

#### Defined in

[base_types.ts:101](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/base_types.ts#L101)

___

### TEST

• `Const` **TEST**: `string` = `'test'`

The dependency will be used only in tests.

#### Defined in

[base_types.ts:93](https://github.com/gottabe-io/gottabe-plugin-dev/blob/47e6f7e/src/base_types.ts#L93)
