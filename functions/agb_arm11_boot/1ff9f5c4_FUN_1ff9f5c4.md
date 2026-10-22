# `FUN_1ff9f5c4`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9f5c4` |
| Size | `0x40` bytes |
| Kind | regular |
| Source | [`1ff9f5c4_FUN_1ff9f5c4.c`](../../../src/agb_arm11_boot/c/1ff9f5c4_FUN_1ff9f5c4.c) |

## Signature

```c
void FUN_1ff9f5c4(undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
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
- `1ff9d72c FUN_1ff9d72c`
- `1ff9a930 FUN_1ff9a930`
- `1ffa0768 FUN_1ffa0768`
- `1ff9fba8 FUN_1ff9fba8`
- `1ff9af9c FUN_1ff9af9c`
- `1ff9b238 FUN_1ff9b238`
- `1ff9c108 FUN_1ff9c108`
- `1ff9a890 FUN_1ff9a890`
- `1ff9bd2c FUN_1ff9bd2c`
- `1ff9d8a8 FUN_1ff9d8a8`
- `1ffa19d0 FUN_1ffa19d0`
- `1ff9e18c FUN_1ff9e18c`
- `1ff98e9c FUN_1ff98e9c`
- `1ff9f4b0 FUN_1ff9f4b0`
- `1ffa0afc FUN_1ffa0afc`
- `1ff99e08 FUN_1ff99e08`
- `1ff98ef0 FUN_1ff98ef0`
- `1ffa07d4 FUN_1ffa07d4`
- `1ffa3408 FUN_1ffa3408`
- `1ff9f1ac FUN_1ff9f1ac`
- `1ffa21a4 FUN_1ffa21a4`
- `1ff9b8ec FUN_1ff9b8ec`
- `1ffa0690 FUN_1ffa0690`
- `1ff9a8ec FUN_1ff9a8ec`
- `1ff9d5c8 FUN_1ff9d5c8`
- `1ff9b068 FUN_1ff9b068`
- `1ff9e148 FUN_1ff9e148`
- `1ff9cc40 FUN_1ff9cc40`
- `1ffa1678 FUN_1ffa1678`
- `1ff99d50 FUN_1ff99d50`
- `1ff990bc FUN_1ff990bc`
- `1ff9be2c FUN_1ff9be2c`
- `1ff9da50 FUN_1ff9da50`
- `1ffa2a68 FUN_1ffa2a68`
- `1ff9da08 FUN_1ff9da08`
- `1ffa0cf0 FUN_1ffa0cf0`

## Callees

- `1ff9e8ac FUN_1ff9e8ac`
- `1ff9ef8c FUN_1ff9ef8c`
- `1ffa11d0 FUN_1ffa11d0`
- `1ff9c4d8 FUN_1ff9c4d8`

## Referenced data

- `1ff9f604 undefined4`

## Decompiled body

```c
void FUN_1ff9f5c4(undefined4 *param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  int iVar2;
  undefined4 uStack_10;
  
  iVar1 = param_1[1];
  param_1[1] = iVar1 + -1;
  if (iVar1 + -1 == 0) {
    uStack_10 = param_4;
    FUN_1ff9ef8c();
    *param_1 = 0;
    iVar1 = *(int *)(DAT_1ff9f604 + 8);
    if ((*(int *)(iVar1 + 8) < 2) || (iVar2 = FUN_1ffa11d0(iVar1 + 8,&uStack_10), iVar2 == 0)) {
      if (*(char *)(iVar1 + 0xe) != '\0') {
        FUN_1ff9e8ac(iVar1);
      }
      FUN_1ff9c4d8(iVar1);
    }
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
