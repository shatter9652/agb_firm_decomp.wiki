# `FUN_1ff9a20c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a20c` |
| Size | `0x2a` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9a20c_FUN_1ff9a20c.c`](../../../src/agb_arm11_boot/c/1ff9a20c_FUN_1ff9a20c.c) |

## Signature

```c
int * FUN_1ff9a20c(void);
```

## Callers

- `1ff97e28 FUN_1ff97e28`
- `1ff98130 FUN_1ff98130`

## Callees

- `1ff9d3b0 FUN_1ff9d3b0`

## Referenced data

- `1ff9a238 undefined4`

## Decompiled body

```c
int * FUN_1ff9a20c(void)

{
  int *piVar1;
  int iVar2;
  
  piVar1 = (int *)FUN_1ff9d3b0();
  if ((piVar1 != (int *)0x0) &&
     (iVar2 = (**(code **)(*piVar1 + 0x18))(piVar1,*DAT_1ff9a238), iVar2 == 0)) {
    (**(code **)(*piVar1 + 0x10))(piVar1);
    piVar1 = (int *)0x0;
  }
  return piVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
