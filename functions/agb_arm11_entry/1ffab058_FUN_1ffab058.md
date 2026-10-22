# `FUN_1ffab058`

| | |
|---|---|
| Module | [`agb_arm11_entry`](../../processes/agb_arm11_entry.md) |
| Address | `1ffab058` |
| Size | `0x8` bytes |
| Kind | leaf |
| Source | [`1ffab058_FUN_1ffab058.c`](../../../src/agb_arm11_entry/c/1ffab058_FUN_1ffab058.c) |

## Signature

```c
void FUN_1ffab058(void);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffab058(void)

{
  do {
    WaitForEvent();
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
