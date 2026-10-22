# `FUN_1ff98f5c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff98f5c` |
| Size | `0x2e` bytes |
| Kind | regular |
| Source | [`1ff98f5c_FUN_1ff98f5c.c`](../../../src/agb_arm11_boot/c/1ff98f5c_FUN_1ff98f5c.c) |

## Signature

```c
longlong FUN_1ff98f5c(int param_1,uint *param_2,undefined4 param_3);
```

## Callers

- `1ff98730 FUN_1ff98730`

## Callees

- `1ff9f538 FUN_1ff9f538`
- `1ff9b222 FUN_1ff9b222`

## Referenced data

- `1ff98f8c undefined4`

## Decompiled body

```c
longlong FUN_1ff98f5c(int param_1,uint *param_2,undefined4 param_3)

{
  int iVar1;
  uint *local_18;
  undefined4 local_14;
  undefined4 local_10;
  
  local_10 = *(undefined4 *)(param_1 + 0x24);
  local_18 = param_2;
  local_14 = param_3;
  iVar1 = FUN_1ff9b222(param_1 + 0x20,&local_18);
  if (iVar1 != 0) {
    FUN_1ff9f538(param_1,0);
    *param_2 = (uint)local_18;
    return ZEXT48(local_18) << 0x20;
  }
  return CONCAT44(local_18,DAT_1ff98f8c);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
