# `FUN_0802bbac`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802bbac` |
| Size | `0x2e` bytes |
| Kind | regular |
| Source | [`0802bbac_FUN_0802bbac.c`](../../../src/Process9/c/0802bbac_FUN_0802bbac.c) |

## Signature

```c
undefined4 FUN_0802bbac(int param_1,int param_2,undefined4 param_3);
```

## Callers

- `0802b406 FUN_0802b406`

## Callees

- `08035e10 FUN_08035e10`
- `0802c918 FUN_0802c918`

## Decompiled body

```c
undefined4 FUN_0802bbac(int param_1,int param_2,undefined4 param_3)

{
  undefined4 uVar1;
  
  *(undefined4 *)(param_1 + 0x44) = 0;
  if (param_2 != 0) {
    *(undefined4 *)(param_1 + 0x48) = 1;
    FUN_08035e10(param_1);
    *(undefined4 *)(param_1 + 0x2c) = param_3;
    *(int *)(param_1 + 0x40) = param_2;
    return 1;
  }
  *(undefined4 *)(param_1 + 0x48) = 0;
  uVar1 = FUN_0802c918(*(undefined4 *)(param_1 + 0x34),param_1);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
