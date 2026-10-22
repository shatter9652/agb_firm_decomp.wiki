# `FUN_1ff98daa`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff98daa` |
| Size | `0x16` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff98daa_FUN_1ff98daa.c`](../../../src/agb_arm11_boot/c/1ff98daa_FUN_1ff98daa.c) |

## Signature

```c
undefined1 FUN_1ff98daa(undefined4 param_1,undefined1 param_2,undefined1 param_3,undefined4 param_4);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ffa507c FUN_1ffa507c`

## Decompiled body

```c
undefined1 FUN_1ff98daa(undefined4 param_1,undefined1 param_2,undefined1 param_3,undefined4 param_4)

{
  undefined1 local_8;
  undefined1 local_7;
  undefined2 local_6;
  
  local_6 = (undefined2)((uint)param_4 >> 0x10);
  _local_8 = CONCAT11(param_3,param_2);
  FUN_1ffa507c(param_1,&local_8,0);
  return (undefined1)local_6;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
