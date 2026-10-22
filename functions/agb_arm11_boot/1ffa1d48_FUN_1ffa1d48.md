# `FUN_1ffa1d48`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1d48` |
| Size | `0x28` bytes |
| Kind | regular |
| Source | [`1ffa1d48_FUN_1ffa1d48.c`](../../../src/agb_arm11_boot/c/1ffa1d48_FUN_1ffa1d48.c) |

## Signature

```c
void FUN_1ffa1d48(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff9f198 FUN_1ff9f198`
- `1ff9f538 FUN_1ff9f538`
- `1ff9b222 FUN_1ff9b222`

## Decompiled body

```c
void FUN_1ffa1d48(int param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  int iVar1;
  undefined4 uStack_18;
  undefined4 local_14;
  undefined4 local_10;
  
  uStack_18 = param_2;
  local_14 = param_3;
  local_10 = param_4;
  FUN_1ff9f198();
  local_10 = *(undefined4 *)(param_1 + 0x24);
  local_14 = 1;
  iVar1 = FUN_1ff9b222(param_1 + 0x20,&uStack_18);
  if (iVar1 != 0) {
    FUN_1ff9f538(param_1,0);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
