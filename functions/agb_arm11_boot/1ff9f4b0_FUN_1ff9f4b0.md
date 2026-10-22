# `FUN_1ff9f4b0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f4b0` |
| Size | `0x36` bytes |
| Kind | regular |
| Source | [`1ff9f4b0_FUN_1ff9f4b0.c`](../../../src/agb_arm11_boot/c/1ff9f4b0_FUN_1ff9f4b0.c) |

## Signature

```c
void FUN_1ff9f4b0(int param_1,byte param_2);
```

## Callers

- `1ff9fba8 FUN_1ff9fba8`
- `1ff9b42c FUN_1ff9b42c`
- `1ff9d5c8 FUN_1ff9d5c8`
- `1ff9a794 FUN_1ff9a794`
- `1ffa0bac FUN_1ffa0bac`
- `1ffa1678 FUN_1ffa1678`
- `1ff9f47a FUN_1ff9f47a`
- `1ff9a930 FUN_1ff9a930`
- `1ffa21a4 FUN_1ffa21a4`
- `1ff9b0f0 FUN_1ff9b0f0`
- `1ffa0cf0 FUN_1ffa0cf0`
- `1ffa1a24 FUN_1ffa1a24`

## Callees

- `1ff9f55c FUN_1ff9f55c`
- `1ffa0c9c FUN_1ffa0c9c`
- `1ff9f5c4 FUN_1ff9f5c4`

## Referenced data

- `1ff9f4e8 undefined4`
- `1ff9f4ec undefined4`

## Decompiled body

```c
void FUN_1ff9f4b0(int param_1,byte param_2)

{
  byte bVar1;
  byte bVar2;
  int iVar3;
  
  FUN_1ff9f55c(DAT_1ff9f4e8);
  iVar3 = DAT_1ff9f4ec;
  bVar1 = *(byte *)(param_1 + 0x34);
  bVar2 = bVar1 & 0xf0 | param_2 & 0xf;
  *(byte *)(param_1 + 0x34) = bVar2;
  FUN_1ffa0c9c(*(undefined4 *)(iVar3 + 8),param_1,bVar1,iVar3,bVar2);
  FUN_1ff9f5c4(DAT_1ff9f4e8);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
