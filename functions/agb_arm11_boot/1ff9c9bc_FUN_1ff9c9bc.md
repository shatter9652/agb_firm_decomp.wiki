# `FUN_1ff9c9bc`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c9bc` |
| Size | `0x6e` bytes |
| Kind | regular |
| Source | [`1ff9c9bc_FUN_1ff9c9bc.c`](../../../src/agb_arm11_boot/c/1ff9c9bc_FUN_1ff9c9bc.c) |

## Signature

```c
longlong FUN_1ff9c9bc(undefined4 *param_1,int param_2,uint param_3);
```

## Callers

- `1ff9696c FUN_1ff9696c`
- `1ff9d31c FUN_1ff9d31c`

## Callees

- `1ffa5180 FUN_1ffa5180`
- `1ff9c494 FUN_1ff9c494`
- `1ff9e800 FUN_1ff9e800`
- `1ff9c376 FUN_1ff9c376`
- `1ff9e340 FUN_1ff9e340`

## Decompiled body

```c
longlong FUN_1ff9c9bc(undefined4 *param_1,int param_2,uint param_3)

{
  int iVar1;
  int extraout_r1;
  uint *puVar2;
  
  iVar1 = FUN_1ff9c494(param_1);
  if ((iVar1 == 0) && (param_2 != 0)) {
    for (puVar2 = (uint *)*param_1; puVar2 != (uint *)0x0; puVar2 = (uint *)puVar2[1]) {
      iVar1 = 0;
      if ((1 < param_3) && (FUN_1ffa5180((uint)puVar2 >> 0xc,param_3), extraout_r1 != 0)) {
        iVar1 = param_3 - extraout_r1;
      }
      if ((uint)(param_2 + iVar1) <= *puVar2) {
        if (iVar1 != 0) {
          puVar2 = (uint *)FUN_1ff9e340(param_1,puVar2,iVar1);
        }
        FUN_1ff9e340(param_1,puVar2,param_2);
        FUN_1ff9c376(param_1,puVar2);
        return CONCAT44(param_1,puVar2);
      }
    }
    FUN_1ff9e800(param_1);
  }
  return ZEXT48(param_1) << 0x20;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
