# `FUN_1ff9ef98`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ef98` |
| Size | `0x1e` bytes |
| Kind | regular |
| Source | [`1ff9ef98_FUN_1ff9ef98.c`](../../../src/agb_arm11_boot/c/1ff9ef98_FUN_1ff9ef98.c) |

## Signature

```c
void FUN_1ff9ef98(int param_1);
```

## Callers

- `1ff9c250 FUN_1ff9c250`
- `1ffa2b08 FUN_1ffa2b08`
- `1ff9e934 FUN_1ff9e934`

## Callees

- `1ff9c220 FUN_1ff9c220`
- `1ff9da50 FUN_1ff9da50`

## Decompiled body

```c
void FUN_1ff9ef98(int param_1)

{
  int iVar1;
  
  iVar1 = *(int *)(param_1 + 0xac);
  *(undefined4 *)(param_1 + 0xac) = 0xffffffff;
  if (iVar1 != 0x40) {
    FUN_1ff9da50();
    return;
  }
  FUN_1ff9c220();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
