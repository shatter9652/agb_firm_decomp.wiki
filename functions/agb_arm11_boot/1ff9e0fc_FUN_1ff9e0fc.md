# `FUN_1ff9e0fc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e0fc` |
| Size | `0x18` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9e0fc_FUN_1ff9e0fc.c`](../../../src/agb_arm11_boot/c/1ff9e0fc_FUN_1ff9e0fc.c) |

## Signature

```c
undefined4 FUN_1ff9e0fc(void);
```

## Callers

- `1ff9765c FUN_1ff9765c`
- `1ffa03cc FUN_1ffa03cc`

## Callees

- `1ff9f446 FUN_1ff9f446`

## Referenced data

- `1ff9e114 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff9e0fc(void)

{
  undefined4 uVar1;
  
  uVar1 = FUN_1ff9f446(DAT_1ff9e114);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
