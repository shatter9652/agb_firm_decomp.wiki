# `FUN_1ff9f55c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f55c` |
| Size | `0x62` bytes |
| Kind | regular |
| Source | [`1ff9f55c_FUN_1ff9f55c.c`](../../../src/agb_arm11_boot/c/1ff9f55c_FUN_1ff9f55c.c) |

## Signature

```c
void FUN_1ff9f55c(int *param_1);
```

## Callers

- `1ff9f248 FUN_1ff9f248`
- `1ff9b42c FUN_1ff9b42c`
- `1ff9cb38 FUN_1ff9cb38`
- `1ff9c250 FUN_1ff9c250`
- `1ffa1004 FUN_1ffa1004`
- `1ff99fac FUN_1ff99fac`
- `1ffa347c FUN_1ffa347c`
- `1ffa2b08 FUN_1ffa2b08`
- `1ff9c220 FUN_1ff9c220`
- `1ff9e488 FUN_1ff9e488`
- `1ff9a930 FUN_1ff9a930`
- `1ffa0768 FUN_1ffa0768`
- `1ff9fba8 FUN_1ff9fba8`
- `1ffa2f28 FUN_1ffa2f28`
- `1ff9af9c FUN_1ff9af9c`
- `1ff9b238 FUN_1ff9b238`
- `1ff9c108 FUN_1ff9c108`
- `1ff9a890 FUN_1ff9a890`
- `1ff9bd2c FUN_1ff9bd2c`
- `1ff9d8a8 FUN_1ff9d8a8`
- `1ff9e18c FUN_1ff9e18c`
- `1ff98e9c FUN_1ff98e9c`
- `1ff9f4b0 FUN_1ff9f4b0`
- `1ffa19bc FUN_1ffa19bc`
- `1ffa1204 FUN_1ffa1204`
- `1ffa0afc FUN_1ffa0afc`
- `1ff9f41e FUN_1ff9f41e`
- `1ff99e08 FUN_1ff99e08`
- `1ff98ef0 FUN_1ff98ef0`
- `1ffa07d4 FUN_1ffa07d4`
- `1ffa3408 FUN_1ffa3408`
- `1ff9f1ac FUN_1ff9f1ac`
- `1ffa21a4 FUN_1ffa21a4`
- `1ff9b8ec FUN_1ff9b8ec`
- `1ffa0690 FUN_1ffa0690`
- `1ff9a8ec FUN_1ff9a8ec`
- `1ff9b068 FUN_1ff9b068`
- `1ff9e148 FUN_1ff9e148`
- `1ff9cc40 FUN_1ff9cc40`
- `1ffa1678 FUN_1ffa1678`
- `1ff99d50 FUN_1ff99d50`
- `1ff990bc FUN_1ff990bc`
- `1ff9d680 FUN_1ff9d680`
- `1ff9be2c FUN_1ff9be2c`
- `1ff9da50 FUN_1ff9da50`
- `1ffa2a68 FUN_1ffa2a68`
- `1ff9da08 FUN_1ff9da08`
- `1ffa0cf0 FUN_1ffa0cf0`

## Callees

- `1ff9e920 FUN_1ff9e920`
- `1ffa0c7c FUN_1ffa0c7c`
- `1ff9e928 FUN_1ff9e928`
- `1ff9ef8c FUN_1ff9ef8c`
- `1ffa5254 FUN_1ffa5254`

## Referenced data

- `1ff9f5c0 undefined4`

## Decompiled body

```c
void FUN_1ff9f55c(int *param_1)

{
  int *piVar1;
  int iVar2;
  int iVar3;
  int iVar4;
  undefined1 local_1c [8];
  
  piVar1 = DAT_1ff9f5c0;
  if (*param_1 != *DAT_1ff9f5c0) {
LAB_1ff9f572:
    do {
    } while (*param_1 != 0);
    iVar3 = *piVar1;
    iVar4 = piVar1[2];
    FUN_1ffa5254(iVar4 + 8,local_1c,0);
    iVar2 = FUN_1ff9e920(param_1);
    if (iVar2 == 0) {
      iVar2 = FUN_1ff9e928(iVar3,param_1);
      if (iVar2 == 0) goto LAB_1ff9f5b2;
    }
    else {
      FUN_1ff9e928(iVar2,param_1);
    }
    FUN_1ffa0c7c(iVar4);
    goto LAB_1ff9f572;
  }
  iVar2 = param_1[1] + 1;
LAB_1ff9f5b8:
  param_1[1] = iVar2;
  return;
LAB_1ff9f5b2:
  FUN_1ff9ef8c();
  iVar2 = 1;
  goto LAB_1ff9f5b8;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
