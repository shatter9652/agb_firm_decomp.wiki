# `thunk_EXT_FUN_fff46776`

| | |
|---|---|
| Module | [`agb_arm11_entry`](../../processes/agb_arm11_entry.md) |
| Address | `1ffad08c` |
| Size | `0x4` bytes |
| Kind | thunk |
| Source | [`1ffad08c_thunk_EXT_FUN_fff46776.c`](../../../src/agb_arm11_entry/c/1ffad08c_thunk_EXT_FUN_fff46776.c) |

## Signature

```c
void thunk_EXT_FUN_fff46776(void);
```

## Callers

- `1ffac9d0 FUN_1ffac9d0`

## Callees

_Leaf: no resolved direct calls._

## Referenced data

- `1ffad090 undefined4`

## Decompiled body

```c
void thunk_EXT_FUN_fff46776(void)

{
                    /* WARNING: Could not recover jumptable at 0x1ffad08c. Too many branches */
                    /* WARNING: Treating indirect jump as call */
  (*DAT_1ffad090)();
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
