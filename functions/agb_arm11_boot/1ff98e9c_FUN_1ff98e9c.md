# `FUN_1ff98e9c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff98e9c` |
| Size | `0x4c` bytes |
| Kind | regular |
| Source | [`1ff98e9c_FUN_1ff98e9c.c`](../../../src/agb_arm11_boot/c/1ff98e9c_FUN_1ff98e9c.c) |

## Signature

```c
void FUN_1ff98e9c(int param_1);
```

## Callers

- `1ff9c8ec FUN_1ff9c8ec`

## Callees

- `1ffa1308 FUN_1ffa1308`
- `1ffa1944 FUN_1ffa1944`
- `1ff9e3b8 FUN_1ff9e3b8`
- `1ff9f55c FUN_1ff9f55c`
- `1ff9f5c4 FUN_1ff9f5c4`
- `1ff9e730 FUN_1ff9e730`
- `1ff9db3c FUN_1ff9db3c`

## Referenced data

- `1ff98ee8 undefined4`
- `1ff98eec undefined4`

## Decompiled body

```c
void FUN_1ff98e9c(int param_1)

{
  undefined4 uVar1;
  int iVar2;
  
  iVar2 = *DAT_1ff98ee8;
  FUN_1ff9f55c(DAT_1ff98eec);
  FUN_1ffa1308(param_1,iVar2,*(undefined4 *)(iVar2 + 0x6c));
  FUN_1ffa1944(param_1,iVar2,(int)*(short *)(param_1 + 0x10));
  *(undefined4 *)(param_1 + 8) = 2;
  FUN_1ff9f5c4(DAT_1ff98eec);
  uVar1 = FUN_1ff9e730();
  *(undefined4 *)(param_1 + 8) = 0;
  *(undefined1 *)(param_1 + 0xc) = 1;
  FUN_1ff9db3c(param_1,0);
  FUN_1ff9e3b8(uVar1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
