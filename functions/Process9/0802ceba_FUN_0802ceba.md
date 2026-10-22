# `FUN_0802ceba`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802ceba` |
| Size | `0x24` bytes |
| Kind | leaf |
| Source | [`0802ceba_FUN_0802ceba.c`](../../../src/Process9/c/0802ceba_FUN_0802ceba.c) |

## Signature

```c
undefined4 FUN_0802ceba(int param_1);
```

## Callers

- `0802b9e8 FUN_0802b9e8`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
undefined4 FUN_0802ceba(int param_1)

{
  if ((((param_1 != 1) && (param_1 != 4)) && (param_1 != 6)) &&
     (((param_1 != 0xe && (param_1 != 0xb)) && ((param_1 != 0xc && (param_1 != 0x55)))))) {
    return 0;
  }
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
