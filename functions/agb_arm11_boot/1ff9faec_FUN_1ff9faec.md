# `FUN_1ff9faec`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9faec` |
| Size | `0x38` bytes |
| Kind | regular |
| Source | [`1ff9faec_FUN_1ff9faec.c`](../../../src/agb_arm11_boot/c/1ff9faec_FUN_1ff9faec.c) |

## Signature

```c
undefined4 * FUN_1ff9faec(undefined4 *param_1,undefined4 param_2);
```

## Callers

- `1ff99654 FUN_1ff99654`
- `1ff9ad88 FUN_1ff9ad88`
- `1ff9ca2c FUN_1ff9ca2c`
- `1ffa1ce0 FUN_1ffa1ce0`
- `1ff9cbb0 FUN_1ff9cbb0`
- `1ff9deb0 FUN_1ff9deb0`
- `1ff9c85c FUN_1ff9c85c`
- `1ff9d31c FUN_1ff9d31c`
- `1ff99b30 FUN_1ff99b30`
- `1ffa0a2a FUN_1ffa0a2a`
- `1ff98964 FUN_1ff98964`
- `1ff9fc3c FUN_1ff9fc3c`
- `1ff9d260 FUN_1ff9d260`
- `1ff9d3b0 FUN_1ff9d3b0`
- `1ffa0cc8 FUN_1ffa0cc8`
- `1ff9aecc FUN_1ff9aecc`
- `1ff9ae88 FUN_1ff9ae88`
- `1ffa3000 FUN_1ffa3000`
- `1ff9b894 FUN_1ff9b894`
- `1ff9fb28 FUN_1ff9fb28`
- `1ff96eb4 FUN_1ff96eb4`
- `1ff9b85e FUN_1ff9b85e`
- `1ff9a7d8 FUN_1ff9a7d8`
- `1ff9c66e FUN_1ff9c66e`
- `1ff9a70c FUN_1ff9a70c`
- `1ff9696c FUN_1ff9696c`
- `1ff99bc0 FUN_1ff99bc0`
- `1ffa438c FUN_1ffa438c`
- `1ff9d284 FUN_1ff9d284`
- `1ff98a08 FUN_1ff98a08`
- `1ff9a80c FUN_1ff9a80c`
- `1ff9b774 FUN_1ff9b774`
- `1ff9b920 FUN_1ff9b920`
- `1ff9a9cc FUN_1ff9a9cc`
- `1ff9a0c6 FUN_1ff9a0c6`

## Callees

- `1ff9e920 FUN_1ff9e920`
- `1ff9e928 FUN_1ff9e928`
- `1ff9e934 FUN_1ff9e934`
- `1ff9ef8c FUN_1ff9ef8c`

## Referenced data

- `1ff9fb24 undefined4`

## Decompiled body

```c
undefined4 * FUN_1ff9faec(undefined4 *param_1,undefined4 param_2)

{
  int iVar1;
  undefined4 uVar2;
  
  *param_1 = param_2;
  uVar2 = *DAT_1ff9fb24;
  iVar1 = FUN_1ff9e920(param_2);
  if (iVar1 == 0) {
    iVar1 = FUN_1ff9e928(uVar2,param_2);
    if (iVar1 == 0) goto LAB_1ff9fb1c;
  }
  else {
    FUN_1ff9e928(iVar1,param_2);
  }
  FUN_1ff9e934(param_2);
LAB_1ff9fb1c:
  FUN_1ff9ef8c();
  return param_1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
