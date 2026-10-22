# `FUN_1ff9aa3c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9aa3c` |
| Size | `0x48` bytes |
| Kind | leaf |
| Source | [`1ff9aa3c_FUN_1ff9aa3c.c`](../../../src/agb_arm11_boot/c/1ff9aa3c_FUN_1ff9aa3c.c) |

## Signature

```c
void FUN_1ff9aa3c(int param_1,int param_2,int param_3);
```

## Callers

- `1ff99654 FUN_1ff99654`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9aa3c(int param_1,int param_2,int param_3)

{
  int iVar1;
  undefined1 local_c;
  undefined1 uStack_b;
  undefined1 uStack_a;
  undefined1 uStack_9;
  undefined1 local_8;
  undefined1 uStack_7;
  undefined1 uStack_6;
  undefined1 uStack_5;
  
  iVar1 = *(int *)(param_1 + 0x1c);
  if (iVar1 != 0) {
    if (param_3 != 0) {
      local_8 = (undefined1)param_3;
      *(undefined1 *)(iVar1 + 2) = local_8;
      uStack_7 = (undefined1)((uint)param_3 >> 8);
      *(undefined1 *)(iVar1 + 3) = uStack_7;
      uStack_6 = (undefined1)((uint)param_3 >> 0x10);
      *(undefined1 *)(iVar1 + 4) = uStack_6;
      uStack_5 = (undefined1)((uint)param_3 >> 0x18);
      *(undefined1 *)(iVar1 + 5) = uStack_5;
    }
    if (param_2 != 0) {
      local_c = (undefined1)param_2;
      *(undefined1 *)(iVar1 + 8) = local_c;
      uStack_b = (undefined1)((uint)param_2 >> 8);
      *(undefined1 *)(iVar1 + 9) = uStack_b;
      uStack_a = (undefined1)((uint)param_2 >> 0x10);
      *(undefined1 *)(iVar1 + 10) = uStack_a;
      uStack_9 = (undefined1)((uint)param_2 >> 0x18);
      *(undefined1 *)(iVar1 + 0xb) = uStack_9;
    }
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
