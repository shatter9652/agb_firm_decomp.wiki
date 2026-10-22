# `FUN_0802cfbe`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802cfbe` |
| Size | `0x122` bytes |
| Kind | regular |
| Source | [`0802cfbe_FUN_0802cfbe.c`](../../../src/Process9/c/0802cfbe_FUN_0802cfbe.c) |

## Signature

```c
undefined4 FUN_0802cfbe(undefined4 param_1,byte *param_2,int param_3,byte param_4,byte param_5,undefined4 param_6);
```

## Callers

- `0802c2de FUN_0802c2de`

## Callees

- `08038fb8 FUN_08038fb8`
- `08035790 FUN_08035790`
- `08030b46 FUN_08030b46`

## Decompiled body

```c
undefined4
FUN_0802cfbe(undefined4 param_1,byte *param_2,int param_3,byte param_4,byte param_5,
            undefined4 param_6)

{
  bool bVar1;
  byte *pbVar2;
  byte *pbVar3;
  int iVar4;
  byte *local_20;
  int local_1c;
  
  bVar1 = false;
  local_20 = param_2;
  local_1c = param_3;
  do {
    if ((local_1c == 0) || (bVar1)) {
      return param_1;
    }
    pbVar2 = local_20 + 1;
    iVar4 = 0;
LAB_0802cfda:
    FUN_08030b46(pbVar2,param_1,param_6);
    param_1 = FUN_08038fb8(param_1,param_6);
    pbVar3 = pbVar2;
    if ((*pbVar2 == 0) && (pbVar2[1] == 0)) {
      bVar1 = true;
    }
    while( true ) {
      iVar4 = iVar4 + 2;
      pbVar2 = pbVar3 + 2;
      if (9 < iVar4) break;
      if (!bVar1) goto LAB_0802cfda;
      pbVar3[3] = 0xff;
      *pbVar2 = 0xff;
      pbVar3 = pbVar2;
    }
    pbVar2 = local_20 + 0xe;
    iVar4 = 0;
    do {
      if (bVar1) {
        pbVar2[1] = 0xff;
        *pbVar2 = 0xff;
      }
      else {
        FUN_08030b46(pbVar2,param_1,param_6);
        param_1 = FUN_08038fb8(param_1,param_6);
        if ((*pbVar2 == 0) && (pbVar2[1] == 0)) {
          bVar1 = true;
        }
      }
      iVar4 = iVar4 + 2;
      pbVar2 = pbVar2 + 2;
    } while (iVar4 < 0xc);
    pbVar2 = local_20 + 0x1c;
    iVar4 = 0;
    do {
      if (bVar1) {
        pbVar2[1] = 0xff;
        *pbVar2 = 0xff;
      }
      else {
        FUN_08030b46(pbVar2,param_1,param_6);
        param_1 = FUN_08038fb8(param_1,param_6);
        if ((*pbVar2 == 0) && (pbVar2[1] == 0)) {
          bVar1 = true;
        }
      }
      iVar4 = iVar4 + 2;
      pbVar2 = pbVar2 + 2;
    } while (iVar4 < 4);
    iVar4 = FUN_08035790(param_1,param_6);
    if (iVar4 == 0) {
      if (bVar1) goto LAB_0802d092;
    }
    else {
      bVar1 = true;
LAB_0802d092:
      param_5 = param_5 | 0x40;
    }
    *local_20 = param_5;
    local_20[0xb] = 0xf;
    local_20[0xc] = 0;
    local_20[0xd] = param_4;
    local_20[0x1a] = 0;
    local_20[0x1b] = 0;
    local_1c = local_1c + -1;
    local_20 = local_20 + -0x20;
    param_5 = param_5 + 1;
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
