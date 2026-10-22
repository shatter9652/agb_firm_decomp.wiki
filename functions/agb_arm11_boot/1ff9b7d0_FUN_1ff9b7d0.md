# `FUN_1ff9b7d0`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9b7d0` |
| Size | `0x3a` bytes |
| Kind | regular |
| Source | [`1ff9b7d0_FUN_1ff9b7d0.c`](../../../src/agb_arm11_boot/c/1ff9b7d0_FUN_1ff9b7d0.c) |

## Signature

```c
undefined4 FUN_1ff9b7d0(void);
```

## Callers

- `1ff9ae88 FUN_1ff9ae88`

## Callees

- `1ff9efc8 FUN_1ff9efc8`
- `1ff9f3a6 FUN_1ff9f3a6`

## Referenced data

- `1ff9b80c undefined4`
- `1ff9b810 undefined4`

## Decompiled body

```c
undefined4 FUN_1ff9b7d0(void)

{
  undefined4 uVar1;
  int iVar2;
  
  iVar2 = DAT_1ff9b810;
  if (*(int *)(DAT_1ff9b80c + 8) != 0) {
    if (*(char *)(DAT_1ff9b80c + 0xc) == '\0') {
      iVar2 = DAT_1ff9b810 + 1;
    }
    else {
      if (*(char *)(DAT_1ff9b80c + 0xd) != '\0') {
        *(undefined1 *)(DAT_1ff9b80c + 0xd) = 1;
        FUN_1ff9efc8();
        return 0;
      }
      iVar2 = 0x204;
    }
  }
  uVar1 = FUN_1ff9f3a6(0xb,1,iVar2);
  return uVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
