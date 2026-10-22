# `FUN_1ffa0afc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0afc` |
| Size | `0x24` bytes |
| Kind | regular |
| Source | [`1ffa0afc_FUN_1ffa0afc.c`](../../../src/agb_arm11_boot/c/1ffa0afc_FUN_1ffa0afc.c) |

## Signature

```c
void FUN_1ffa0afc(int param_1);
```

## Callers

- `1ff9fd10 FUN_1ff9fd10`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ff9f538 FUN_1ff9f538`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ffa0b20 undefined4`

## Decompiled body

```c
void FUN_1ffa0afc(int param_1)

{
  FUN_1ff9f55c(DAT_1ffa0b20);
  if (*(char *)(param_1 + 0x15) == '\0') {
    *(undefined1 *)(param_1 + 0x15) = 1;
    FUN_1ff9f538(param_1,0);
  }
  FUN_1ff9f5c4(DAT_1ffa0b20);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
