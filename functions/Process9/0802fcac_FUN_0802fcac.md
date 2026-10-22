# `FUN_0802fcac`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802fcac` |
| Size | `0x1e` bytes |
| Kind | wrapper (single call) |
| Source | [`0802fcac_FUN_0802fcac.c`](../../../src/Process9/c/0802fcac_FUN_0802fcac.c) |

## Signature

```c
undefined4 FUN_0802fcac(undefined1 *param_1,undefined1 *param_2);
```

## Callers

- `08039f58 FUN_08039f58`
- `0804c718 FUN_0804c718`
- `0804c662 FUN_0804c662`

## Callees

- `080259ac FUN_080259ac`

## Decompiled body

```c
undefined4 FUN_0802fcac(undefined1 *param_1,undefined1 *param_2)

{
  int iVar1;
  undefined4 uVar2;
  
  if ((param_2[0x2f1] == '\0') || (iVar1 = FUN_080259ac(*param_1,*param_2), uVar2 = 0, iVar1 != 0))
  {
    uVar2 = 1;
  }
  return uVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
