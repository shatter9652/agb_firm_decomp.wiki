# `FUN_1ff9a80c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a80c` |
| Size | `0x76` bytes |
| Kind | regular |
| Source | [`1ff9a80c_FUN_1ff9a80c.c`](../../../src/agb_arm11_boot/c/1ff9a80c_FUN_1ff9a80c.c) |

## Signature

```c
longlong FUN_1ff9a80c(int *param_1,int param_2,int param_3,undefined4 param_4);
```

## Callers

- `1ff99fac FUN_1ff99fac`

## Callees

- `1ff9d660 FUN_1ff9d660`
- `1ff9faec FUN_1ff9faec`
- `1ff9d31c FUN_1ff9d31c`
- `1ff9f3bc FUN_1ff9f3bc`

## Referenced data

- `1ff9a884 undefined4`
- `1ff9a888 undefined4`
- `1ff9a88c undefined4`

## Decompiled body

```c
longlong FUN_1ff9a80c(int *param_1,int param_2,int param_3,undefined4 param_4)

{
  int iVar1;
  int iVar2;
  uint uVar3;
  int iStack_1c;
  undefined4 uStack_18;
  
  param_1[2] = 0;
  iVar2 = DAT_1ff9a884;
  *param_1 = param_2;
  param_1[1] = param_3;
  iStack_1c = param_3;
  uStack_18 = param_4;
  iVar1 = FUN_1ff9d31c(iVar2,1,0,0x300,param_2);
  uVar3 = 1;
  FUN_1ff9faec(&iStack_1c,iVar2 + 0x48);
  FUN_1ff9d660(iVar2 + 0x30,iVar1,uVar3);
  FUN_1ff9f3bc(&iStack_1c);
  *(uint *)(((uint)(*param_1 + DAT_1ff9a888) >> 0xc) * 4 + -0x4400) =
       (iVar1 + 0x30000000U & 0xfffff000) + DAT_1ff9a88c;
  iVar2 = 0;
  do {
    iVar1 = iVar2 + 1;
    *(undefined1 *)((int)param_1 + iVar2 + 0xc) = 1;
    iVar2 = iVar1;
  } while (iVar1 < 8);
  return (ulonglong)uVar3 << 0x20;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
