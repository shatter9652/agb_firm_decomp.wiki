# `FUN_1ffac6fc`

| | |
|---|---|
| Module | [`agb_arm11_entry`](../../processes/agb_arm11_entry.md) |
| Address | `1ffac6fc` |
| Size | `0x18` bytes |
| Kind | leaf |
| Source | [`1ffac6fc_FUN_1ffac6fc.c`](../../../src/agb_arm11_entry/c/1ffac6fc_FUN_1ffac6fc.c) |

## Signature

```c
void FUN_1ffac6fc(undefined4 *param_1,int param_2);
```

## Callers

- `1ffac264 FUN_1ffac264`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffac6fc(undefined4 *param_1,int param_2)

{
  for (; param_2 != 0; param_2 = param_2 + -4) {
    *param_1 = 0;
    param_1 = param_1 + 1;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
