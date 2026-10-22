# `FUN_1ffa2ce2`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa2ce2` |
| Size | `0x1a` bytes |
| Kind | regular |
| Source | [`1ffa2ce2_FUN_1ffa2ce2.c`](../../../src/agb_arm11_boot/c/1ffa2ce2_FUN_1ffa2ce2.c) |

## Signature

```c
void FUN_1ffa2ce2(int param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ff98964 FUN_1ff98964`
- `1ff9f198 FUN_1ff9f198`

## Decompiled body

```c
void FUN_1ffa2ce2(int param_1)

{
  if (*(char *)(param_1 + 0x21) == '\0') {
    FUN_1ff9f198(param_1);
  }
  FUN_1ff98964(param_1);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
