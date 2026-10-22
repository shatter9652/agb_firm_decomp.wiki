# `FUN_1ff9e77c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9e77c` |
| Size | `0x38` bytes |
| Kind | regular |
| Source | [`1ff9e77c_FUN_1ff9e77c.c`](../../../src/agb_arm11_boot/c/1ff9e77c_FUN_1ff9e77c.c) |

## Signature

```c
void FUN_1ff9e77c(undefined4 param_1,int param_2,int param_3);
```

## Callers

- `1ff9c1fc FUN_1ff9c1fc`
- `1ff9e7b4 FUN_1ff9e7b4`
- `1ff9c220 FUN_1ff9c220`

## Callees

- `1ff9e890 FUN_1ff9e890`
- `1ff9e908 FUN_1ff9e908`

## Decompiled body

```c
void FUN_1ff9e77c(undefined4 param_1,int param_2,int param_3)

{
  if (*(int *)(param_2 + 0x84) == 0) {
    if (param_3 < 0x40) {
      FUN_1ff9e908(param_1);
    }
    if (0x3f < *(int *)(param_2 + 0x6c)) {
      return;
    }
  }
  else {
    if (*(char *)(param_2 + 0x34) != '\x01') {
      return;
    }
    FUN_1ff9e908(param_1);
  }
  FUN_1ff9e890(param_1,param_2);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
