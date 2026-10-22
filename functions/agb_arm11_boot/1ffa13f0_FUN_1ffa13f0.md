# `FUN_1ffa13f0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa13f0` |
| Size | `0x4a` bytes |
| Kind | regular |
| Source | [`1ffa13f0_FUN_1ffa13f0.c`](../../../src/agb_arm11_boot/c/1ffa13f0_FUN_1ffa13f0.c) |

## Signature

```c
void FUN_1ffa13f0(int param_1);
```

## Callers

- `1ffa0ebc FUN_1ffa0ebc`

## Callees

- `1ff9f188 FUN_1ff9f188`
- `1ff9f894 FUN_1ff9f894`
- `1ff9ea06 FUN_1ff9ea06`

## Decompiled body

```c
void FUN_1ffa13f0(int param_1)

{
  if (*(char *)(param_1 + 0xe4) == '\0') {
    FUN_1ff9f188(param_1 + 0x84);
    FUN_1ff9f188(param_1 + 0x98);
    FUN_1ff9ea06(param_1 + 0xb4);
    FUN_1ff9f894(param_1 + 0x20,0);
    FUN_1ff9f894(param_1 + 0x3c,0);
    *(undefined4 *)(param_1 + 0x51c) = 0;
    *(undefined1 *)(param_1 + 0xe3) = 0;
  }
  *(undefined1 *)(param_1 + 0xe1) = 0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
