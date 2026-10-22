# `FUN_1ffa1fb2`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1fb2` |
| Size | `0x190` bytes |
| Kind | regular |
| Source | [`1ffa1fb2_FUN_1ffa1fb2.c`](../../../src/agb_arm11_boot/c/1ffa1fb2_FUN_1ffa1fb2.c) |

## Signature

```c
void FUN_1ffa1fb2(int param_1,char *param_2,int param_3);
```

## Callers

- `1ffa24b4 FUN_1ffa24b4`

## Callees

- `1ffa3838 FUN_1ffa3838`
- `1ffa37a6 FUN_1ffa37a6`
- `1ffa2774 FUN_1ffa2774`
- `1ff9f73c FUN_1ff9f73c`
- `1ffa1f56 FUN_1ffa1f56`
- `1ff9f95c FUN_1ff9f95c`
- `1ffa3e7a FUN_1ffa3e7a`
- `1ff9f7a8 FUN_1ff9f7a8`

## Decompiled body

```c
void FUN_1ffa1fb2(int param_1,char *param_2,int param_3)

{
  char cVar1;
  int iVar2;
  int *piVar3;
  int extraout_r1;
  int iVar4;
  undefined1 auStack_54 [28];
  undefined4 local_38;
  undefined4 local_34;
  uint local_30;
  char local_2c [8];
  int local_24;
  int local_1c;
  int local_18;
  
  if (param_2 != (char *)0x0) {
    *param_2 = '\0';
  }
  local_18 = param_1;
  iVar2 = FUN_1ff9f73c(auStack_54,param_3);
  *(undefined4 *)(iVar2 + 0x1c) = *(undefined4 *)(param_3 + 0x1c);
  local_34 = *(undefined4 *)(param_1 + 0x14);
  local_30 = (uint)*(byte *)(param_1 + 0x1d);
  piVar3 = *(int **)(param_1 + 4);
  if (piVar3 != (int *)0x0) {
    (**(code **)(*piVar3 + 0xc))(piVar3,0,auStack_54);
    iVar2 = FUN_1ffa3838(param_1,auStack_54,*(undefined4 *)(param_1 + 4),1,&local_34);
    if (iVar2 == 0) goto LAB_1ffa2138;
  }
  local_2c[0] = '\0';
  piVar3 = *(int **)(param_1 + 8);
  if (piVar3 != (int *)0x0) {
    (**(code **)(*piVar3 + 0xc))(piVar3,local_2c,auStack_54);
    iVar2 = FUN_1ffa3e7a(param_1);
    if (iVar2 == 0) {
      iVar4 = *(int *)(param_1 + 8);
      iVar2 = FUN_1ff9f95c(*(undefined4 *)(param_1 + 0x10),*(undefined4 *)(iVar4 + 0x10));
      if (*(char *)(param_1 + 0x18) == '\x01') {
        *(int *)(param_1 + 0x3c) = iVar2;
      }
      else {
        iVar4 = FUN_1ffa37a6(iVar4,auStack_54);
        local_1c = *(int *)(param_1 + 0x10);
        FUN_1ff9f95c(local_38);
        if (*(char *)(param_1 + 0x18) == '\0') {
          if (extraout_r1 != 0) {
            iVar2 = FUN_1ff9f95c(local_1c - extraout_r1,
                                 *(undefined4 *)(*(int *)(param_1 + 8) + 0x10));
            *(int *)(param_1 + 0x3c) = iVar2;
joined_r0x1ffa2078:
            if (iVar4 < iVar2) goto LAB_1ffa207a;
          }
        }
        else if (*(char *)(param_1 + 0x18) == '\x02') {
          if (extraout_r1 == 0) goto joined_r0x1ffa2078;
        }
        else {
LAB_1ffa207a:
          *(int *)(param_1 + 0x3c) = iVar4;
        }
      }
      iVar2 = *(int *)(param_1 + 0x3c);
      if (0 < iVar2) {
        if (local_2c[0] < '\x02') {
          if (*(char *)(*(int *)(param_1 + 8) + 0x1b) != '\0') {
            iVar2 = iVar2 + -1;
          }
          if ((*(char *)(param_1 + 0x1c) != '\0') || (*(char *)(param_1 + 0x1d) != '\0')) {
            iVar2 = iVar2 + -1;
          }
          iVar4 = FUN_1ffa2774(iVar2);
          if (0 < iVar4) {
            local_24 = (int)(char)((char)iVar4 + -1);
            iVar2 = FUN_1ff9f7a8(iVar2);
            if (iVar2 < 3) {
              iVar4 = local_24;
            }
          }
          cVar1 = '\x02' - local_2c[0];
          if (iVar4 < cVar1) {
            cVar1 = (char)iVar4;
          }
        }
        else {
          cVar1 = '\0';
        }
        *(char *)(param_1 + 0x1f) = cVar1;
      }
    }
    if ((*(int *)(param_1 + 0xc) != 0) &&
       (iVar2 = FUN_1ffa3838(param_1,auStack_54,*(undefined4 *)(param_1 + 8),
                             *(undefined4 *)(param_1 + 0x3c),&local_34), iVar2 == 0))
    goto LAB_1ffa2138;
  }
  if (param_2 != (char *)0x0) {
    *param_2 = *(char *)(param_1 + 0x1f) + local_2c[0];
  }
  if (((*(short *)(param_1 + 0x14) < 0) || (*(short *)(param_1 + 0x16) < 0)) &&
     (*(undefined1 *)(param_1 + 0x1f) = 0, param_2 != (char *)0x0)) {
    *param_2 = '\x02';
  }
  piVar3 = *(int **)(param_1 + 0xc);
  if (piVar3 != (int *)0x0) {
    (**(code **)(*piVar3 + 0xc))(piVar3,0,auStack_54);
  }
LAB_1ffa2138:
  FUN_1ffa1f56(&local_18);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
