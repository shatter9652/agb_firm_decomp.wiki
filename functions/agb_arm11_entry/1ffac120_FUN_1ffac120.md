# `FUN_1ffac120`

| | |
|---|---|
| Module | [`agb_arm11_entry`](../../processes/agb_arm11_entry.md) |
| Address | `1ffac120` |
| Size | `0x6c` bytes |
| Kind | regular |
| Source | [`1ffac120_FUN_1ffac120.c`](../../../src/agb_arm11_entry/c/1ffac120_FUN_1ffac120.c) |

## Signature

```c
void FUN_1ffac120(void);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ffac7ac FUN_1ffac7ac`
- `1ffac24c FUN_1ffac24c`

## Referenced data

- `1ffac190 undefined4`
- `1ffac18c undefined4`
- `1ffac194 undefined4`
- `1ffac198 undefined4`
- `1ffac19c undefined4`
- `1ffac1a0 undefined4`

## Decompiled body

```c
void FUN_1ffac120(void)

{
  int iVar1;
  uint uVar2;
  uint uVar3;
  undefined4 in_cr0;
  undefined4 in_cr1;
  
  FUN_1ffac24c();
  uVar2 = coprocessor_movefromRt(0xe,0,0,in_cr0,in_cr1);
  coprocessor_moveto(0xe,0,0,uVar2 | 0x1000,in_cr0,in_cr1);
  uVar2 = coprocessor_movefromRt(0xe,7,0,in_cr1,in_cr0);
  coprocessor_moveto(0xe,7,0,uVar2 & 0xfffffffc | 1,in_cr1,in_cr0);
  *DAT_1ffac190 = DAT_1ffac18c;
  iVar1 = DAT_1ffac194;
  uVar2 = DAT_1ffac198 - DAT_1ffac194;
  for (uVar3 = 0; uVar3 < uVar2 >> 2; uVar3 = uVar3 + 1) {
    *(undefined4 *)(iVar1 + uVar3 * 4) = 0;
  }
  FUN_1ffac7ac();
  *DAT_1ffac19c = DAT_1ffac1a0;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
