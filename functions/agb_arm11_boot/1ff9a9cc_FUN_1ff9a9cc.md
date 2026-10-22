# `FUN_1ff9a9cc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a9cc` |
| Size | `0x20` bytes |
| Kind | regular |
| Source | [`1ff9a9cc_FUN_1ff9a9cc.c`](../../../src/agb_arm11_boot/c/1ff9a9cc_FUN_1ff9a9cc.c) |

## Signature

```c
void FUN_1ff9a9cc(void);
```

## Callers

- `1ff9a414 FUN_1ff9a414`

## Callees

- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`

## Referenced data

- `1ff9a9ec undefined4`
- `1ff9a9f0 undefined4`

## Decompiled body

```c
void FUN_1ff9a9cc(void)

{
  int iVar1;
  undefined4 in_r3;
  undefined4 auStack_8 [2];
  
  auStack_8[0] = in_r3;
  FUN_1ff9faec(auStack_8,DAT_1ff9a9ec);
  iVar1 = DAT_1ff9a9f0;
  *(undefined4 *)(DAT_1ff9a9f0 + 8) = 0x10000;
  *(undefined4 *)(iVar1 + 0xc) = 0;
  *(undefined4 *)(iVar1 + 4) = 0;
  FUN_1ff9f3bc(auStack_8);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
