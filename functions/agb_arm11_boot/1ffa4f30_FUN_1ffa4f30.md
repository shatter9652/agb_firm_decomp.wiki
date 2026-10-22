# `FUN_1ffa4f30`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa4f30` |
| Size | `0x28` bytes |
| Kind | leaf |
| Source | [`1ffa4f30_FUN_1ffa4f30.c`](../../../src/agb_arm11_boot/c/1ffa4f30_FUN_1ffa4f30.c) |

## Signature

```c
longlong FUN_1ffa4f30(uint param_1,int param_2,uint param_3);
```

## Callers

- `1ff98d88 FUN_1ff98d88`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
longlong FUN_1ffa4f30(uint param_1,int param_2,uint param_3)

{
  if ((int)(param_3 - 0x20) < 0) {
    return CONCAT44(param_2 << (param_3 & 0xff) | param_1 >> (0x20 - param_3 & 0xff),
                    param_1 << (param_3 & 0xff));
  }
  return (ulonglong)(param_1 << (param_3 - 0x20 & 0xff)) << 0x20;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
