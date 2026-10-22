# `FUN_1ffa33be`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa33be` |
| Size | `0x1e` bytes |
| Kind | regular |
| Source | [`1ffa33be_FUN_1ffa33be.c`](../../../src/agb_arm11_boot/c/1ffa33be_FUN_1ffa33be.c) |

## Signature

```c
void FUN_1ffa33be(int *param_1);
```

## Callers

- `1ffa34c0 FUN_1ffa34c0`

## Callees

- `1ff98dda FUN_1ff98dda`
- `1ff9f538 FUN_1ff9f538`

## Decompiled body

```c
void FUN_1ffa33be(int *param_1)

{
  FUN_1ff98dda(param_1 + 0x10,3);
  FUN_1ff9f538(param_1,0);
  (**(code **)(*param_1 + 0x10))(param_1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
