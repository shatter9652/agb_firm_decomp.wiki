# `FUN_0032edac`

| | |
|---|---|
| Module | [`AgbBg`](../../processes/AgbBg.md) |
| Address | `0032edac` |
| Size | `0x16` bytes |
| Kind | wrapper (single call) |
| Source | [`0032edac_FUN_0032edac.c`](../../../src/AgbBg/c/0032edac_FUN_0032edac.c) |

## Signature

```c
void FUN_0032edac(undefined8 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `00330410 FUN_00330410`
- `00327a64 FUN_00327a64`
- `0032a5e4 FUN_0032a5e4`

## Callees

- `003308b4 FUN_003308b4`

## Decompiled body

```c
void FUN_0032edac(undefined8 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  undefined8 uVar1;
  
  uVar1 = FUN_003308b4(param_3,param_4,1000,0);
  *param_1 = uVar1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
