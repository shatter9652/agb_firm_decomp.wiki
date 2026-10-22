# `FUN_1ffa0f44`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa0f44` |
| Size | `0x7c` bytes |
| Kind | regular |
| Source | [`1ffa0f44_FUN_1ffa0f44.c`](../../../src/agb_arm11_boot/c/1ffa0f44_FUN_1ffa0f44.c) |

## Signature

```c
void FUN_1ffa0f44(int param_1);
```

## Callers

- `1ffa03cc FUN_1ffa03cc`

## Callees

- `1ff9e832 FUN_1ff9e832`
- `1ff9e6ec FUN_1ff9e6ec`
- `1ff9e6bc FUN_1ff9e6bc`
- `1ff9e720 FUN_1ff9e720`
- `1ff9e70c FUN_1ff9e70c`

## Decompiled body

```c
void FUN_1ffa0f44(int param_1)

{
  undefined4 *puVar1;
  int iVar2;
  int iVar3;
  undefined4 *puVar4;
  undefined4 uVar5;
  undefined4 *local_30;
  undefined4 local_2c;
  uint local_28;
  undefined4 *local_1c;
  int local_18;
  
  puVar1 = (undefined4 *)**(undefined4 **)(param_1 + 4);
  puVar4 = *(undefined4 **)(param_1 + 4);
  while( true ) {
    local_30 = puVar1;
    local_18 = param_1 + 4;
    iVar2 = FUN_1ff9e720(&local_30,&local_18);
    if (iVar2 == 0) break;
    iVar3 = puVar4[2];
    iVar2 = local_30[2];
    if (((*(int *)(iVar3 + 8) == *(int *)(iVar2 + 8)) &&
        (*(int *)(iVar3 + 0xc) == *(int *)(iVar2 + 0xc))) &&
       (*(int *)(iVar3 + 0x10) == *(int *)(iVar2 + 0x10))) {
      FUN_1ff9e832(&local_2c);
      FUN_1ff9e6bc(puVar4[2],local_2c,local_28 >> 0xc);
      uVar5 = local_30[2];
      FUN_1ff9e6ec(&local_1c,param_1,&local_30);
      local_30 = local_1c;
      FUN_1ff9e70c(uVar5);
      puVar1 = local_30;
    }
    else {
      puVar1 = (undefined4 *)*local_30;
      puVar4 = local_30;
    }
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
