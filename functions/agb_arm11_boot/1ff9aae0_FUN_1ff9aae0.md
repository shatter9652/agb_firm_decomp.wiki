# `FUN_1ff9aae0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9aae0` |
| Size | `0x78` bytes |
| Kind | regular |
| Source | [`1ff9aae0_FUN_1ff9aae0.c`](../../../src/agb_arm11_boot/c/1ff9aae0_FUN_1ff9aae0.c) |

## Signature

```c
void FUN_1ff9aae0(int param_1,int *param_2);
```

## Callers

- `1ff99f3c FUN_1ff99f3c`

## Callees

- `1ff9b3e0 FUN_1ff9b3e0`
- `1ff9c250 FUN_1ff9c250`
- `1ff9b3d8 FUN_1ff9b3d8`
- `1ff9b3e8 FUN_1ff9b3e8`
- `1ff9d410 FUN_1ff9d410`
- `1ff9f3bc FUN_1ff9f3bc`
- `1ff9efb6 FUN_1ff9efb6`

## Referenced data

- `1ff9ab58 undefined4`

## Decompiled body

```c
void FUN_1ff9aae0(int param_1,int *param_2)

{
  int iVar1;
  int *piVar2;
  undefined1 auStack_28 [8];
  undefined4 *local_20;
  undefined1 auStack_1c [8];
  
  do {
    FUN_1ff9b3e8(auStack_28,DAT_1ff9ab58);
    FUN_1ff9b3d8(auStack_1c,auStack_28);
    FUN_1ff9b3e0(&local_20,auStack_28);
    while (iVar1 = FUN_1ff9efb6(&local_20,auStack_1c), piVar2 = (int *)0x0, iVar1 != 0) {
      piVar2 = (int *)local_20[2];
      if (((piVar2[0x20] == param_1) && (piVar2 != param_2)) &&
         ((*(byte *)(piVar2 + 0xd) & 0xf) != 2)) {
        FUN_1ff9d410(piVar2);
        break;
      }
      local_20 = (undefined4 *)*local_20;
    }
    FUN_1ff9f3bc(auStack_28);
    if (piVar2 == (int *)0x0) {
      return;
    }
    FUN_1ff9c250(piVar2);
    (**(code **)(*piVar2 + 0x10))(piVar2);
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
