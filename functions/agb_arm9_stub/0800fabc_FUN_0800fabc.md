# `FUN_0800fabc`

| | |
|---|---|
| Module | [`agb_arm9_stub`](../../processes/agb_arm9_stub.md) |
| Address | `0800fabc` |
| Size | `0x44` bytes |
| Kind | leaf |
| Source | [`0800fabc_FUN_0800fabc.c`](../../../src/agb_arm9_stub/c/0800fabc_FUN_0800fabc.c) |

## Signature

```c
void FUN_0800fabc(int param_1,undefined2 *param_2,undefined2 *param_3);
```

## Callers

- `0800fc38 FUN_0800fc38`
- `0800fa22 FUN_0800fa22`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_0800fabc(int param_1,undefined2 *param_2,undefined2 *param_3)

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
