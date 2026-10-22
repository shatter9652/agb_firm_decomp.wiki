# `FUN_1ff99c7e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff99c7e` |
| Size | `0x3c` bytes |
| Kind | regular |
| Source | [`1ff99c7e_FUN_1ff99c7e.c`](../../../src/agb_arm11_boot/c/1ff99c7e_FUN_1ff99c7e.c) |

## Signature

```c
void FUN_1ff99c7e(uint param_1,uint param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff9907e FUN_1ff9907e`

## Callees

- `1ff9d19c FUN_1ff9d19c`
- `1ff9eba4 FUN_1ff9eba4`
- `1ffa5004 FUN_1ffa5004`
- `1ff99cba FUN_1ff99cba`
- `1ff9eb54 FUN_1ff9eb54`

## Decompiled body

```c
void FUN_1ff99c7e(uint param_1,uint param_2,undefined4 param_3,undefined4 param_4)

{
  uint uVar1;
  undefined4 uStack_10;
  
  uStack_10 = param_4;
  if (param_2 < 0x6800) {
    uVar1 = param_1 + param_2 + 0x1f & 0xffffffe0;
    FUN_1ff9eb54(&uStack_10,3,param_1 & 0xffffffe0,uVar1);
    FUN_1ffa5004(param_1 & 0xffffffe0,uVar1);
    FUN_1ff9eba4(&uStack_10);
  }
  else {
    FUN_1ff99cba();
  }
  FUN_1ff9d19c();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
