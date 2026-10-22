# `FUN_0803abcc`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0803abcc` |
| Size | `0x90` bytes |
| Kind | regular |
| Source | [`0803abcc_FUN_0803abcc.c`](../../../src/Process9/c/0803abcc_FUN_0803abcc.c) |

## Signature

```c
void FUN_0803abcc(undefined1 *param_1,undefined4 param_2);
```

## Callers

- `0802fa02 FUN_0802fa02`
- `080312a8 FUN_080312a8`

## Callees

- `0803655c FUN_0803655c`
- `0804b216 FUN_0804b216`
- `08036574 FUN_08036574`
- `0803658c FUN_0803658c`
- `08039c22 FUN_08039c22`
- `08036568 FUN_08036568`
- `08026d3c FUN_08026d3c`
- `0804b21e FUN_0804b21e`
- `08039c34 FUN_08039c34`
- `0804b226 FUN_0804b226`
- `0804b23c FUN_0804b23c`
- `0804b252 FUN_0804b252`

## Referenced data

- `0803ac5c undefined4`

## Decompiled body

```c
void FUN_0803abcc(undefined1 *param_1,undefined4 param_2)

{
  undefined1 uVar1;
  int iVar2;
  undefined4 uVar3;
  
  uVar1 = *param_1;
  FUN_08039c34();
  param_1[0x18] = 1;
  FUN_0803658c(param_1,param_2);
  uVar3 = DAT_0803ac5c;
  FUN_08036568(uVar1,DAT_0803ac5c);
  FUN_0803655c(uVar1,4);
  FUN_08026d3c(uVar1,0x300);
  FUN_0804b21e(uVar1,uVar3);
  FUN_0804b252(uVar1,4);
  if (*(int *)(param_1 + 0x1c) != 0) {
    iVar2 = FUN_08036574(uVar1);
    if (iVar2 == 0) {
      if (param_1[0x19] == '\0') {
        uVar3 = 0x200;
      }
      else {
        uVar3 = 0x100;
      }
      FUN_0804b216(uVar1,uVar3);
    }
    else if (param_1[0x19] == '\0') {
      if (*(short *)(param_1 + 0x1a) != 0) {
        FUN_0804b226(uVar1);
      }
    }
    else {
      FUN_0804b23c(uVar1);
    }
  }
  FUN_08039c22(param_1 + 0x10);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
