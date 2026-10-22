# `FUN_0032ccac`

| | |
|---|---|
| Module | [`AgbBg`](../../processes/AgbBg.md) |
| Address | `0032ccac` |
| Size | `0x1a` bytes |
| Kind | leaf |
| Source | [`0032ccac_FUN_0032ccac.c`](../../../src/AgbBg/c/0032ccac_FUN_0032ccac.c) |

## Signature

```c
int FUN_0032ccac(uint *param_1);
```

## Callers

- `003353fa FUN_003353fa`
- `0032cc98 FUN_0032cc98`
- `00334448 FUN_00334448`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
int FUN_0032ccac(uint *param_1)

{
  uint uVar1;
  
  uVar1 = *param_1;
  return (uVar1 & 3) * 0x20 + ((uVar1 & 0xf) >> 2) * 0x14 + ((uVar1 & 0x3f) >> 4) * 4;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
