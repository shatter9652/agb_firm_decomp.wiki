# `FUN_1ffa1f30`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ffa1f30` |
| Size | `0x26` bytes |
| Kind | leaf |
| Source | [`1ffa1f30_FUN_1ffa1f30.c`](../../../src/agb_arm11_boot/c/1ffa1f30_FUN_1ffa1f30.c) |

## Signature

```c
void FUN_1ffa1f30(int param_1);
```

## Callers

- `1ff9ed62 FUN_1ff9ed62`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
void FUN_1ffa1f30(int param_1)

{
  char cVar1;
  
  do {
    if (*(char *)(param_1 + 0x1a) != '\0') {
      return;
    }
    cVar1 = *(char *)(param_1 + 0x18);
    if (cVar1 == '\0') {
      param_1 = *(int *)(param_1 + 4);
    }
    else if (cVar1 == '\x01') {
      param_1 = *(int *)(param_1 + 8);
    }
    else {
      if (cVar1 != '\x02') {
        return;
      }
      param_1 = *(int *)(param_1 + 0xc);
    }
  } while (param_1 != 0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
