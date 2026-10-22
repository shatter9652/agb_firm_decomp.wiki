# `FUN_1ff9c8ec`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9c8ec` |
| Size | `0x3c` bytes |
| Kind | regular |
| Source | [`1ff9c8ec_FUN_1ff9c8ec.c`](../../../src/agb_arm11_boot/c/1ff9c8ec_FUN_1ff9c8ec.c) |

## Signature

```c
void FUN_1ff9c8ec(int param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9efd8 FUN_1ff9efd8`
- `1ff9cc40 FUN_1ff9cc40`
- `1ff9f4f0 FUN_1ff9f4f0`
- `1ff98e9c FUN_1ff98e9c`
- `1ff99cfc FUN_1ff99cfc`
- `1ff99f3c FUN_1ff99f3c`
- `1ff9da50 FUN_1ff9da50`

## Referenced data

- `1ff9c928 undefined4`

## Decompiled body

```c
void FUN_1ff9c8ec(int param_1)

{
  undefined4 *puVar1;
  int iVar2;
  undefined4 uVar3;
  
  puVar1 = DAT_1ff9c928;
  uVar3 = *DAT_1ff9c928;
  FUN_1ff99cfc();
  iVar2 = FUN_1ff99f3c(param_1);
  if (iVar2 != 0) {
    FUN_1ff9efd8(0,param_1 + 0x14);
    FUN_1ff9cc40(uVar3);
    FUN_1ff9f4f0();
    return;
  }
  FUN_1ff9da50(uVar3,0x3f);
  do {
    FUN_1ff98e9c(puVar1[2]);
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
