# `FUN_1ffa0e98`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0e98` |
| Size | `0x1e` bytes |
| Kind | regular |
| Source | [`1ffa0e98_FUN_1ffa0e98.c`](../../../src/agb_arm11_boot/c/1ffa0e98_FUN_1ffa0e98.c) |

## Signature

```c
void FUN_1ffa0e98(void);
```

## Callers

- `1ff9fc3c FUN_1ff9fc3c`
- `1ff9b774 FUN_1ff9b774`

## Callees

- `1ffa0e38 FUN_1ffa0e38`
- `1ff9f4f0 FUN_1ff9f4f0`

## Referenced data

- `1ffa0eb8 undefined4`

## Decompiled body

```c
void FUN_1ffa0e98(void)

{
  int iVar1;
  
  do {
  } while ((*DAT_1ffa0eb8 & 1) != 0);
  do {
    while (iVar1 = FUN_1ffa0e38(), iVar1 == 0xf) {
      FUN_1ff9f4f0();
    }
  } while (iVar1 != 0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
