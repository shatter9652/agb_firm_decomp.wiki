# `FUN_1ff98c0c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff98c0c` |
| Size | `0x36` bytes |
| Kind | regular |
| Source | [`1ff98c0c_FUN_1ff98c0c.c`](../../../src/agb_arm11_boot/c/1ff98c0c_FUN_1ff98c0c.c) |

## Signature

```c
void FUN_1ff98c0c(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff99d50 FUN_1ff99d50`
- `1ff9f414 FUN_1ff9f414`
- `1ff99e08 FUN_1ff99e08`

## Referenced data

- `1ff98c44 undefined4`

## Decompiled body

```c
void FUN_1ff98c0c(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  int iVar2;
  
  iVar2 = *DAT_1ff98c44;
  iVar1 = FUN_1ff9f414(iVar2);
  if (iVar1 != 0) {
    if ((param_1 == 3) || (param_1 == 4)) {
      FUN_1ff99e08(*(undefined4 *)(iVar2 + 0x38),param_1,param_2,param_3,param_4);
      return;
    }
    FUN_1ff99d50(*(undefined4 *)(iVar2 + 0x38),param_1);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
