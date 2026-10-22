# `FUN_1ffa179c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa179c` |
| Size | `0x76` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa179c_FUN_1ffa179c.c`](../../../src/agb_arm11_boot/c/1ffa179c_FUN_1ffa179c.c) |

## Signature

```c
undefined4 FUN_1ffa179c(int param_1,undefined4 *param_2);
```

## Callers

- `1ffa1004 FUN_1ffa1004`

## Callees

- `1ffa1b04 FUN_1ffa1b04`

## Decompiled body

```c
undefined4 FUN_1ffa179c(int param_1,undefined4 *param_2)

{
  undefined4 uVar1;
  int iVar2;
  undefined4 *puVar3;
  
  *param_2 = *(undefined4 *)(param_1 + 0x20);
  puVar3 = param_2 + 4;
  uVar1 = *(undefined4 *)(*(int *)(param_1 + 0x50) + 0x84);
  param_2[2] = 1;
  param_2[1] = uVar1;
  iVar2 = *(int *)(param_1 + 0x20);
  if (iVar2 == 2) {
    uVar1 = *(undefined4 *)(*(int *)(*(int *)(param_1 + 0x50) + 0x38) + 0xc);
  }
  else {
    if (2 < iVar2) {
      if (iVar2 == 4) {
        uVar1 = FUN_1ffa1b04();
        return uVar1;
      }
      if (iVar2 != 0xb) {
        return 0;
      }
      *puVar3 = *(undefined4 *)(param_1 + 0x98);
      param_2[5] = *(undefined4 *)(param_1 + 0x9c);
      return 0;
    }
    if (iVar2 != 0) {
      if (iVar2 != 1) {
        return 0;
      }
      iVar2 = *(int *)(*(int *)(param_1 + 0x50) + 0x80);
      *puVar3 = *(undefined4 *)(*(int *)(*(int *)(param_1 + 0x50) + 0x38) + 0x10);
      param_2[5] = *(undefined4 *)(*(int *)(param_1 + 0x50) + 0x94);
      param_2[6] = *(undefined4 *)(*(int *)(iVar2 + 0x70) + 8);
      return 0;
    }
    uVar1 = *(undefined4 *)(*(int *)(param_1 + 0x50) + 0x80);
  }
  *puVar3 = uVar1;
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
