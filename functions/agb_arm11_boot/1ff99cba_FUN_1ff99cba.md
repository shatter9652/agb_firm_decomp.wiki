# `FUN_1ff99cba`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff99cba` |
| Size | `0x1a` bytes |
| Kind | regular |
| Source | [`1ff99cba_FUN_1ff99cba.c`](../../../src/agb_arm11_boot/c/1ff99cba_FUN_1ff99cba.c) |

## Signature

```c
void FUN_1ff99cba(void);
```

## Callers

- `1ff99c7e FUN_1ff99c7e`

## Callees

- `1ff9d190 FUN_1ff9d190`
- `1ff9d19c FUN_1ff9d19c`
- `1ff9eba4 FUN_1ff9eba4`
- `1ff9e748 FUN_1ff9e748`

## Decompiled body

```c
void FUN_1ff99cba(void)

{
  undefined4 in_r3;
  undefined4 auStack_8 [2];
  
  auStack_8[0] = in_r3;
  FUN_1ff9e748(auStack_8,3);
  FUN_1ff9d190();
  FUN_1ff9d19c();
  FUN_1ff9eba4(auStack_8);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
