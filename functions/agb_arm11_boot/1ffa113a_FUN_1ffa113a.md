# `FUN_1ffa113a`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa113a` |
| Size | `0x34` bytes |
| Kind | regular |
| Source | [`1ffa113a_FUN_1ffa113a.c`](../../../src/agb_arm11_boot/c/1ffa113a_FUN_1ffa113a.c) |

## Signature

```c
void FUN_1ffa113a(undefined4 param_1);
```

## Callers

- `1ff9e37c FUN_1ff9e37c`

## Callees

- `1ff9e832 FUN_1ff9e832`
- `1ff9e848 FUN_1ff9e848`
- `1ff9e824 FUN_1ff9e824`
- `1ff9e856 FUN_1ff9e856`

## Decompiled body

```c
void FUN_1ffa113a(undefined4 param_1)

{
  int iVar1;
  undefined4 *local_20;
  undefined1 auStack_1c [16];
  undefined4 local_c;
  
  local_20 = (undefined4 *)FUN_1ff9e824();
  while( true ) {
    local_c = FUN_1ff9e848(param_1);
    iVar1 = FUN_1ff9e856(&local_20,&local_c);
    if (iVar1 == 0) break;
    FUN_1ff9e832(auStack_1c,local_20[2]);
    local_20 = (undefined4 *)*local_20;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
