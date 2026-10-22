# `FUN_1ff9fd6a`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fd6a` |
| Size | `0x24` bytes |
| Kind | regular |
| Source | [`1ff9fd6a_FUN_1ff9fd6a.c`](../../../src/agb_arm11_boot/c/1ff9fd6a_FUN_1ff9fd6a.c) |

## Signature

```c
void FUN_1ff9fd6a(int param_1);
```

## Callers

- `1ff9b894 FUN_1ff9b894`

## Callees

- `1ff9b774 FUN_1ff9b774`
- `1ff9dc04 FUN_1ff9dc04`
- `1ffa0e48 FUN_1ffa0e48`

## Decompiled body

```c
void FUN_1ff9fd6a(int param_1)

{
  FUN_1ff9b774((int)*(char *)(param_1 + 0xe0));
  FUN_1ff9dc04(param_1);
  *(undefined4 *)(param_1 + 0x3c) = *(undefined4 *)(param_1 + 0x20);
  FUN_1ffa0e48((int)*(char *)(param_1 + 0xe0));
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
