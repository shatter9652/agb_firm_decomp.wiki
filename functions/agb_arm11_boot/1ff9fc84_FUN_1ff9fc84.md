# `FUN_1ff9fc84`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fc84` |
| Size | `0x2e` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9fc84_FUN_1ff9fc84.c`](../../../src/agb_arm11_boot/c/1ff9fc84_FUN_1ff9fc84.c) |

## Signature

```c
void FUN_1ff9fc84(int param_1,char param_2);
```

## Callers

- `1ff9f000 FUN_1ff9f000`

## Callees

- `1ff9ef28 FUN_1ff9ef28`

## Decompiled body

```c
void FUN_1ff9fc84(int param_1,char param_2)

{
  int iVar1;
  
  iVar1 = FUN_1ff9ef28(param_1,2);
  if (iVar1 == 0) {
    **(undefined1 **)(param_1 + 0xc) = 0x35;
    *(char *)(*(int *)(param_1 + 0xc) + 1) = param_2 << 3;
    if (*(int *)(param_1 + 0x20) == 0) {
      *(undefined4 *)(param_1 + 0x20) = *(undefined4 *)(param_1 + 0xc);
    }
    *(int *)(param_1 + 0xc) = *(int *)(param_1 + 0xc) + 2;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
