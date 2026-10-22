# `FUN_1ff9e8ac`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e8ac` |
| Size | `0x24` bytes |
| Kind | leaf |
| Source | [`1ff9e8ac_FUN_1ff9e8ac.c`](../../../src/agb_arm11_boot/c/1ff9e8ac_FUN_1ff9e8ac.c) |

## Signature

```c
void FUN_1ff9e8ac(int param_1);
```

## Callers

- `1ff9af9c FUN_1ff9af9c`
- `1ffa1204 FUN_1ffa1204`
- `1ff9d8a8 FUN_1ff9d8a8`
- `1ff9f5c4 FUN_1ff9f5c4`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ff9e8d0 undefined4`
- `1ff9e8d4 undefined4`

## Decompiled body

```c
void FUN_1ff9e8ac(int param_1)

{
  *(undefined1 *)(param_1 + 0xe) = 0;
  if (*(char *)(DAT_1ff9e8d0 + 0xc) != '\0') {
    *DAT_1ff9e8d4 = (1 << (1U - (int)*(short *)(param_1 + 0x10) & 0xff) & 0xffU) << 0x10 | 8;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
