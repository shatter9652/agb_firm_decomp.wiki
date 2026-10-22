# `FUN_1ff99ea4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff99ea4` |
| Size | `0x2e` bytes |
| Kind | leaf |
| Source | [`1ff99ea4_FUN_1ff99ea4.c`](../../../src/agb_arm11_boot/c/1ff99ea4_FUN_1ff99ea4.c) |

## Signature

```c
undefined4 FUN_1ff99ea4(int param_1,undefined4 *param_2);
```

## Callers

- `1ff98ca8 FUN_1ff98ca8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_1ff99ea4(int param_1,undefined4 *param_2)

{
  undefined4 uVar1;
  
  *(undefined4 *)(param_1 + 0x44) = param_2[10];
  *(undefined4 *)(param_1 + 0x48) = param_2[0xb];
  *(undefined4 *)(param_1 + 0x4c) = param_2[0xc];
  uVar1 = param_2[1];
  *(undefined4 *)(param_1 + 0x50) = *param_2;
  *(undefined4 *)(param_1 + 0x54) = uVar1;
  *(undefined1 *)(param_1 + 0x58) = 0;
  *(undefined2 *)(param_1 + 0x5a) = *(undefined2 *)(param_2 + 2);
  uVar1 = param_2[0xe];
  *(undefined4 *)(param_1 + 0x60) = param_2[0xf];
  *(undefined4 *)(param_1 + 0x5c) = uVar1;
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
