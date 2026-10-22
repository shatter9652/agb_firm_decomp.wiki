# `FUN_1ffa1a24`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1a24` |
| Size | `0x98` bytes |
| Kind | regular |
| Source | [`1ffa1a24_FUN_1ffa1a24.c`](../../../src/agb_arm11_boot/c/1ffa1a24_FUN_1ffa1a24.c) |

## Signature

```c
void FUN_1ffa1a24(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9eba4 FUN_1ff9eba4`

## Callees

- `1ffa19bc FUN_1ffa19bc`
- `1ffa19d0 FUN_1ffa19d0`
- `1ffa1a18 FUN_1ffa1a18`
- `1ffa1bd4 FUN_1ffa1bd4`
- `1ff9f4b0 FUN_1ff9f4b0`

## Decompiled body

```c
void FUN_1ffa1a24(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 uVar2;
  int iVar3;
  undefined4 *puVar4;
  undefined4 local_10;
  
  local_10 = param_4;
  iVar1 = FUN_1ffa1a18();
  if ((iVar1 == 1) || (*(char *)(param_1 + 0x12) != '\0')) {
    while (*(char *)(param_1 + 0x10) != '\0') {
      HintYield();
    }
  }
  else {
    FUN_1ffa19bc(&local_10);
    if (*(char *)(param_1 + 0x10) != '\0') {
      FUN_1ff9f4b0(*(undefined4 *)(param_1 + 0x14),0);
      iVar1 = FUN_1ffa1bd4(*(undefined4 *)(param_1 + 0x14));
      if (iVar1 != 0) {
        uVar2 = *(undefined4 *)(param_1 + 0x14);
        *(undefined4 *)(param_1 + 0x14) = 0;
        coproc_moveto_Data_Synchronization(0);
        FUN_1ff9f4b0(uVar2,1);
      }
    }
    FUN_1ffa19d0(&local_10);
  }
  *(undefined4 *)(param_1 + 0x14) = 0;
  FUN_1ff9ebbc();
  iVar1 = *(int *)(param_1 + 0x24);
  *(undefined1 *)(param_1 + 0x11) = 0;
  if (iVar1 != 0) {
    puVar4 = (undefined4 *)(param_1 + 0x20);
    iVar3 = *(int *)(iVar1 + 0xa4);
    if (iVar3 != 0) {
      puVar4 = (undefined4 *)(iVar3 + 0xa0);
    }
    *(int *)(param_1 + 0x24) = iVar3;
    *puVar4 = 0;
    *(undefined4 *)(iVar1 + 0xa8) = 0;
    FUN_1ff9f4b0(iVar1,1);
    *(undefined4 *)(iVar1 + 0xa8) = 0;
  }
  FUN_1ff9ebf4(param_1 + 8);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
