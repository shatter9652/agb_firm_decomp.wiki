# `FUN_1ffa09c4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa09c4` |
| Size | `0x50` bytes |
| Kind | regular |
| Source | [`1ffa09c4_FUN_1ffa09c4.c`](../../../src/agb_arm11_boot/c/1ffa09c4_FUN_1ffa09c4.c) |

## Signature

```c
uint * FUN_1ffa09c4(int param_1,uint param_2);
```

## Callers

- `1ff9b920 FUN_1ff9b920`

## Callees

- `1ff9ec3c FUN_1ff9ec3c`
- `1ff9c494 FUN_1ff9c494`
- `1ff9e800 FUN_1ff9e800`
- `1ff9e340 FUN_1ff9e340`

## Decompiled body

```c
uint * FUN_1ffa09c4(int param_1,uint param_2)

{
  int iVar1;
  uint uVar2;
  uint *puVar3;
  uint *puVar4;
  
  iVar1 = FUN_1ff9c494();
  if ((iVar1 == 0) && (param_2 != 0)) {
    for (puVar4 = *(uint **)(param_1 + 4); puVar4 != (uint *)0x0; puVar4 = (uint *)puVar4[2]) {
      uVar2 = *puVar4;
      if (param_2 <= uVar2) {
        puVar3 = (uint *)FUN_1ff9e340(param_1,puVar4,uVar2 - param_2);
        if (puVar3 == (uint *)0x0) {
          puVar3 = puVar4;
        }
        FUN_1ff9ec3c(param_1,puVar3[2]);
        puVar3[2] = 0;
        return puVar3;
      }
      param_2 = param_2 - uVar2;
    }
    FUN_1ff9e800(param_1);
  }
  return (uint *)0x0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
