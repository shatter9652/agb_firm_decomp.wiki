# `FUN_1ff9a26c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a26c` |
| Size | `0x3a` bytes |
| Kind | regular |
| Source | [`1ff9a26c_FUN_1ff9a26c.c`](../../../src/agb_arm11_boot/c/1ff9a26c_FUN_1ff9a26c.c) |

## Signature

```c
int FUN_1ff9a26c(void);
```

## Callers

- `1ff98520 FUN_1ff98520`

## Callees

- `1ff9f446 FUN_1ff9f446`
- `1ff9d230 FUN_1ff9d230`
- `1ff9d254 FUN_1ff9d254`

## Referenced data

- `1ff9a2a8 undefined4`
- `1ff9a2ac undefined4`

## Decompiled body

```c
int FUN_1ff9a26c(void)

{
  int iVar1;
  int iVar2;
  int *piVar3;
  
  iVar2 = FUN_1ff9f446(DAT_1ff9a2a8);
  if (iVar2 != 0) {
    if (iVar2 != 0) {
      piVar3 = (int *)FUN_1ff9d230();
      iVar1 = DAT_1ff9a2ac;
      piVar3[7] = -1;
      piVar3[6] = 0;
      *piVar3 = iVar1;
      piVar3[5] = iVar1 + 0x4c;
      piVar3[8] = 0;
    }
    FUN_1ff9d254(iVar2);
  }
  return iVar2;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
