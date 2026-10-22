# `FUN_1ff9c42e`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c42e` |
| Size | `0x66` bytes |
| Kind | regular |
| Source | [`1ff9c42e_FUN_1ff9c42e.c`](../../../src/agb_arm11_boot/c/1ff9c42e_FUN_1ff9c42e.c) |

## Signature

```c
undefined4 FUN_1ff9c42e(undefined4 param_1,uint param_2,int param_3,int param_4);
```

## Callers

- `1ff9ad88 FUN_1ff9ad88`

## Callees

- `1ff9e832 FUN_1ff9e832`
- `1ff9e848 FUN_1ff9e848`
- `1ff9e824 FUN_1ff9e824`
- `1ff9e856 FUN_1ff9e856`

## Decompiled body

```c
undefined4 FUN_1ff9c42e(undefined4 param_1,uint param_2,int param_3,int param_4)

{
  int iVar1;
  uint uVar2;
  undefined4 *local_30;
  uint local_2c;
  int local_28;
  int local_20;
  undefined4 local_1c [2];
  
  local_30 = (undefined4 *)FUN_1ff9e824(param_1);
  do {
    local_1c[0] = FUN_1ff9e848(param_1);
    iVar1 = FUN_1ff9e856(&local_30,local_1c);
    if (iVar1 == 0) {
      return 0;
    }
    FUN_1ff9e832(&local_2c,local_30[2]);
    if (local_20 == 0) {
      uVar2 = param_2;
      if (param_2 < local_2c) {
        uVar2 = local_2c;
      }
      uVar2 = param_4 * 0x1000 + uVar2;
      if ((uVar2 <= param_3 * 0x1000 + param_2) && (uVar2 <= local_2c + local_28)) {
        return local_30[2];
      }
    }
    local_30 = (undefined4 *)*local_30;
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
