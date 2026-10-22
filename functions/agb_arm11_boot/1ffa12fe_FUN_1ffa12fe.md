# `FUN_1ffa12fe`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa12fe` |
| Size | `0xa` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa12fe_FUN_1ffa12fe.c`](../../../src/agb_arm11_boot/c/1ffa12fe_FUN_1ffa12fe.c) |

## Signature

```c
void FUN_1ffa12fe(undefined4 param_1,int param_2);
```

## Callers

- `1ff9b238 FUN_1ff9b238`
- `1ffa0c9c FUN_1ffa0c9c`

## Callees

- `1ff9e908 FUN_1ff9e908`

## Decompiled body

```c
void FUN_1ffa12fe(undefined4 param_1,int param_2)

{
  FUN_1ff9e908(param_1,param_2,*(undefined4 *)(param_2 + 0x6c));
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
