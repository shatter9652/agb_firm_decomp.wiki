# `FUN_1ffa38d2`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa38d2` |
| Size | `0x44` bytes |
| Kind | leaf |
| Source | [`1ffa38d2_FUN_1ffa38d2.c`](../../../src/agb_arm11_boot/c/1ffa38d2_FUN_1ffa38d2.c) |

## Signature

```c
void FUN_1ffa38d2(int param_1,undefined2 *param_2,undefined2 *param_3);
```

## Callers

- `1ffa3838 FUN_1ffa3838`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffa38d2(int param_1,undefined2 *param_2,undefined2 *param_3)

{
  byte bVar1;
  byte bVar2;
  
  *param_2 = *(undefined2 *)(param_1 + 0x14);
  param_2[1] = *(undefined2 *)(param_1 + 0x16);
  bVar1 = *(byte *)(param_1 + 0x1d);
  *(byte *)(param_2 + 2) = bVar1;
  bVar2 = *(byte *)(param_1 + 0x1c);
  *(byte *)((int)param_2 + 5) = bVar2;
  if (param_3 != (undefined2 *)0x0) {
    if ((*(byte *)(param_3 + 2) & 1) != 0) {
      *param_2 = *param_3;
      *(byte *)(param_2 + 2) = bVar1 | 1;
    }
    if ((int)((uint)*(byte *)(param_3 + 2) << 0x1e) < 0) {
      param_2[1] = param_3[1];
      *(byte *)(param_2 + 2) = *(byte *)(param_2 + 2) | 2;
    }
    *(byte *)((int)param_2 + 5) = bVar2 | *(byte *)((int)param_3 + 5);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
