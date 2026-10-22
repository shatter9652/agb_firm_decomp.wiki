# `FUN_1ff9ea06`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ea06` |
| Size | `0x2c` bytes |
| Kind | leaf |
| Source | [`1ff9ea06_FUN_1ff9ea06.c`](../../../src/agb_arm11_boot/c/1ff9ea06_FUN_1ff9ea06.c) |

## Signature

```c
void FUN_1ff9ea06(int *param_1);
```

## Callers

- `1ffa13f0 FUN_1ffa13f0`
- `1ff9f000 FUN_1ff9f000`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ff9ea06(int *param_1)

{
  undefined1 *puVar1;
  uint uVar2;
  uint uVar3;
  
  puVar1 = (undefined1 *)param_1[1];
  if (puVar1 != (undefined1 *)0x0) {
    param_1[2] = (int)(puVar1 + *param_1);
    param_1[3] = (int)puVar1;
    *(undefined1 *)(param_1 + 6) = 0;
    *(undefined1 *)((int)param_1 + 0x19) = 0;
    *puVar1 = 0;
    param_1[7] = 0;
    param_1[8] = 0;
    param_1[9] = 0;
    uVar2 = 0;
    do {
      uVar3 = uVar2 + 1;
      *(undefined1 *)((int)param_1 + uVar2 + 0x28) = 0;
      uVar2 = uVar3;
    } while (uVar3 < 2);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
