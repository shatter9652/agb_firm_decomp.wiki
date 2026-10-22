# `FUN_1ffa438c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa438c` |
| Size | `0x10` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffa438c_FUN_1ffa438c.c`](../../../src/agb_arm11_boot/c/1ffa438c_FUN_1ffa438c.c) |

## Signature

```c
void FUN_1ffa438c(undefined4 param_1);
```

## Callers

- `1ffa2b08 FUN_1ffa2b08`
- `1ffa2a68 FUN_1ffa2a68`

## Callees

- `1ff9faec FUN_1ff9faec`

## Referenced data

- `1ffa439c undefined4`

## Decompiled body

```c
void FUN_1ffa438c(undefined4 param_1)

{
  int iVar1;
  int iVar2;
  
  iVar1 = DAT_1ffa439c;
  iVar2 = FUN_1ff9faec(param_1,DAT_1ffa439c + 0xc);
  *(int *)(iVar2 + 4) = iVar1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
