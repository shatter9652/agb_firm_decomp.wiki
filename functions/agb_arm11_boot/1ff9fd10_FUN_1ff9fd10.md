# `FUN_1ff9fd10`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9fd10` |
| Size | `0x5a` bytes |
| Kind | regular |
| Source | [`1ff9fd10_FUN_1ff9fd10.c`](../../../src/agb_arm11_boot/c/1ff9fd10_FUN_1ff9fd10.c) |

## Signature

```c
void FUN_1ff9fd10(int param_1);
```

## Callers

- `1ff9b894 FUN_1ff9b894`

## Callees

- `1ffa0ebc FUN_1ffa0ebc`
- `1ff9efec FUN_1ff9efec`
- `1ffa0afc FUN_1ffa0afc`
- `1ffa0aee FUN_1ffa0aee`
- `1ff9dc04 FUN_1ff9dc04`

## Decompiled body

```c
void FUN_1ff9fd10(int param_1)

{
  int iVar1;
  undefined4 uVar2;
  
  iVar1 = FUN_1ff9efec();
  if (iVar1 != 0) {
    FUN_1ff9dc04(param_1);
    (**(code **)**(undefined4 **)(param_1 + 0x10))
              (*(undefined4 **)(param_1 + 0x10),(int)*(char *)(param_1 + 0xe0));
    *(undefined1 *)(param_1 + 0xe1) = 3;
    FUN_1ffa0afc(*(undefined4 *)(param_1 + 0x14));
  }
  if (*(char *)(param_1 + 0xe4) == '\0') {
    uVar2 = *(undefined4 *)(param_1 + 0x14);
    *(undefined4 *)(param_1 + 0x14) = 0;
    FUN_1ffa0aee(uVar2);
    (**(code **)(**(int **)(param_1 + 0x18) + 0x10))();
    (**(code **)(**(int **)(param_1 + 0x1c) + 0x10))();
  }
  if (*(char *)(param_1 + 0xe2) == '\0') {
    FUN_1ffa0ebc(param_1);
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
