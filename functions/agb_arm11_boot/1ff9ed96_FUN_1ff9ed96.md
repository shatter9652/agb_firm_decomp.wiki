# `FUN_1ff9ed96`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ed96` |
| Size | `0x3c` bytes |
| Kind | regular |
| Source | [`1ff9ed96_FUN_1ff9ed96.c`](../../../src/agb_arm11_boot/c/1ff9ed96_FUN_1ff9ed96.c) |

## Signature

```c
void FUN_1ff9ed96(int param_1);
```

## Callers

- `1ffa24b4 FUN_1ffa24b4`
- `1ff9ed96 FUN_1ff9ed96`

## Callees

- `1ff9f894 FUN_1ff9f894`
- `1ffa3e7a FUN_1ffa3e7a`
- `1ff9ed96 FUN_1ff9ed96`

## Decompiled body

```c
void FUN_1ff9ed96(int param_1)

{
  int iVar1;
  
  iVar1 = FUN_1ffa3e7a();
  if (iVar1 == 0) {
    if (*(int *)(param_1 + 8) != 0) {
      FUN_1ff9ed96();
    }
    if (*(int *)(param_1 + 4) != 0) {
      FUN_1ff9ed96();
    }
    if (*(int *)(param_1 + 0xc) != 0) {
      FUN_1ff9ed96();
    }
    FUN_1ff9f894(param_1 + 0x20,0);
    *(undefined4 *)(param_1 + 0x3c) = 0;
    *(undefined1 *)(param_1 + 0x1f) = 0;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
