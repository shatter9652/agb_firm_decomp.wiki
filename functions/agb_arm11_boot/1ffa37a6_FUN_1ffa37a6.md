# `FUN_1ffa37a6`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa37a6` |
| Size | `0x92` bytes |
| Kind | regular |
| Source | [`1ffa37a6_FUN_1ffa37a6.c`](../../../src/agb_arm11_boot/c/1ffa37a6_FUN_1ffa37a6.c) |

## Signature

```c
int FUN_1ffa37a6(int param_1,int *param_2);
```

## Callers

- `1ffa1fb2 FUN_1ffa1fb2`

## Callees

- `1ffa338e FUN_1ffa338e`
- `1ffa4194 FUN_1ffa4194`
- `1ff9f86e FUN_1ff9f86e`
- `1ff9f718 FUN_1ff9f718`
- `1ff9f73c FUN_1ff9f73c`
- `1ffa3ed4 FUN_1ffa3ed4`
- `1ff9f6fe FUN_1ff9f6fe`

## Decompiled body

```c
int FUN_1ffa37a6(int param_1,int *param_2)

{
  int iVar1;
  int iVar2;
  int local_50;
  undefined1 auStack_4c [12];
  undefined1 auStack_40 [12];
  int local_34;
  undefined1 auStack_30 [12];
  undefined1 auStack_24 [12];
  int local_18;
  
  local_18 = param_1 + 0x20;
  FUN_1ff9f73c(&local_50);
  FUN_1ff9f73c(&local_34,param_2);
  FUN_1ff9f6fe(auStack_4c,(int)*(short *)(param_1 + 0x16));
  FUN_1ff9f6fe(auStack_40,(int)*(short *)(param_1 + 0x14));
  iVar1 = FUN_1ffa4194(&local_34,&local_50);
  FUN_1ffa338e(&local_50,iVar1);
  FUN_1ff9f86e(&local_50,local_18);
  local_34 = local_50;
  FUN_1ff9f718(auStack_30,auStack_4c);
  FUN_1ff9f718(auStack_24,auStack_40);
  if (((local_34 <= *param_2) && (iVar2 = FUN_1ffa3ed4(auStack_30,param_2 + 1), iVar2 != 0)) &&
     (iVar2 = FUN_1ffa3ed4(auStack_24,param_2 + 4), iVar2 != 0)) {
    iVar1 = iVar1 + 1;
  }
  return iVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
