# `FUN_1ff9d9a6`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9d9a6` |
| Size | `0x62` bytes |
| Kind | regular |
| Source | [`1ff9d9a6_FUN_1ff9d9a6.c`](../../../src/agb_arm11_boot/c/1ff9d9a6_FUN_1ff9d9a6.c) |

## Signature

```c
int FUN_1ff9d9a6(int param_1,undefined4 param_2,int param_3,undefined4 param_4,undefined4 param_5,undefined4 param_6,undefined4 param_7);
```

## Callers

- `1ff9c108 FUN_1ff9c108`
- `1ff9bd2c FUN_1ff9bd2c`
- `1ff99d50 FUN_1ff99d50`
- `1ff99e08 FUN_1ff99e08`

## Callees

- `1ffa0848 FUN_1ffa0848`
- `1ffa07d4 FUN_1ffa07d4`
- `1ffa0808 FUN_1ffa0808`
- `1ffa0768 FUN_1ffa0768`

## Decompiled body

```c
int FUN_1ff9d9a6(int param_1,undefined4 param_2,int param_3,undefined4 param_4,undefined4 param_5,
                undefined4 param_6,undefined4 param_7)

{
  int iVar1;
  int iVar2;
  int iVar3;
  
  iVar2 = param_1;
  iVar3 = param_3;
  iVar1 = FUN_1ffa0808();
  iVar2 = FUN_1ffa0848(param_1,param_2,iVar1,param_4,param_5,param_6,param_7,iVar2,param_2,iVar3);
  if ((-1 < iVar2) && (iVar2 = FUN_1ffa0768(param_1,iVar1), -1 < iVar2)) {
    if ((*(uint *)(iVar1 + 8) & 1) != 0) {
      *(short *)(param_1 + 0x94) = *(short *)(param_1 + 0x94) + 1;
    }
    if (param_3 == 0) {
      iVar2 = 0;
    }
    else {
      *(undefined1 *)(iVar1 + 0xd) = 1;
      *(undefined1 *)(iVar1 + 0xf) = 0;
      iVar2 = FUN_1ffa07d4(param_1,iVar1);
    }
  }
  return iVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
