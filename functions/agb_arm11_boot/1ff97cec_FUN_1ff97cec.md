# `FUN_1ff97cec`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff97cec` |
| Size | `0x76` bytes |
| Kind | regular |
| Source | [`1ff97cec_FUN_1ff97cec.c`](../../../src/agb_arm11_boot/c/1ff97cec_FUN_1ff97cec.c) |

## Signature

```c
void FUN_1ff97cec(void);
```

## Callers

- `1ff9f4f0 FUN_1ff9f4f0`

## Callees

- `1ff9e73c FUN_1ff9e73c`
- `1ff9ca2c FUN_1ff9ca2c`
- `1ff9e730 FUN_1ff9e730`

## Referenced data

- `1ff97d64 undefined4`
- `1ff97d68 undefined4`
- `1ff97d6c undefined4`
- `1ff97d70 undefined4`
- `1ff97d74 undefined4`
- `1ff97d78 undefined4`
- `1ff97d7c undefined4`
- `1ff97d80 undefined4`

## Decompiled body

```c
void FUN_1ff97cec(void)

{
  int *piVar1;
  int iVar2;
  
  iVar2 = DAT_1ff97d74;
  piVar1 = DAT_1ff97d6c;
  if (*DAT_1ff97d64 != '\0') {
    if ((-1 < *DAT_1ff97d68 << 7) && (-1 < *DAT_1ff97d6c << 7)) {
      if ((*DAT_1ff97d70 == 0) || ((*(uint *)(*DAT_1ff97d70 + 0x68) & 0xf00) != 0x100)) {
        *DAT_1ff97d68 = DAT_1ff97d74;
      }
      else {
        *DAT_1ff97d68 = DAT_1ff97d74;
        iVar2 = DAT_1ff97d78;
      }
      *piVar1 = iVar2;
    }
  }
  FUN_1ff9e730();
  FUN_1ff9ca2c(5,0,0,0);
  piVar1 = DAT_1ff97d6c;
  do {
  } while (*DAT_1ff97d7c != DAT_1ff97d80);
  *DAT_1ff97d68 = 0;
  *piVar1 = 0;
  FUN_1ff9e73c();
  FUN_1ff9ca2c(5,0,0,0);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
