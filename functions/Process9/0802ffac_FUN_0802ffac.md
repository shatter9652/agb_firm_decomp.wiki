# `FUN_0802ffac`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802ffac` |
| Size | `0x1a` bytes |
| Kind | regular |
| Source | [`0802ffac_FUN_0802ffac.c`](../../../src/Process9/c/0802ffac_FUN_0802ffac.c) |

## Signature

```c
void FUN_0802ffac(int param_1,uint param_2);
```

## Callers

- `0804c548 FUN_0804c548`
- `0804c7a8 FUN_0804c7a8`

## Callees

- `08039c22 FUN_08039c22`
- `08039c34 FUN_08039c34`

## Decompiled body

```c
void FUN_0802ffac(int param_1,uint param_2)

{
  FUN_08039c34(param_1 + 4);
  *(uint *)(param_1 + 0x3c) = *(uint *)(param_1 + 0x3c) | param_2;
  FUN_08039c22(param_1 + 4);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
