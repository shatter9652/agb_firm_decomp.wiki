# `FUN_1ff98ef0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff98ef0` |
| Size | `0x42` bytes |
| Kind | regular |
| Source | [`1ff98ef0_FUN_1ff98ef0.c`](../../../src/agb_arm11_boot/c/1ff98ef0_FUN_1ff98ef0.c) |

## Signature

```c
void FUN_1ff98ef0(undefined4 param_1,int param_2);
```

## Callers

- `1ff9cb38 FUN_1ff9cb38`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ff9e8fc FUN_1ff9e8fc`
- `1ff9b15c FUN_1ff9b15c`
- `1ff98c48 FUN_1ff98c48`
- `1ff9e890 FUN_1ff9e890`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ff98f34 undefined4`

## Decompiled body

```c
void FUN_1ff98ef0(undefined4 param_1,int param_2)

{
  undefined4 uVar1;
  int iVar2;
  
  FUN_1ff9f55c(DAT_1ff98f34);
  *(undefined1 *)(param_2 + 0x7c) = 1;
  if (*(int *)(param_2 + 0x70) == -1) {
    uVar1 = FUN_1ff9b15c(param_1,param_2);
    FUN_1ff98c48(param_2,uVar1);
  }
  iVar2 = FUN_1ff9e8fc(param_2);
  if (iVar2 == 1) {
    FUN_1ff9e890(param_1,param_2);
  }
  FUN_1ff9f5c4(DAT_1ff98f34);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
