# `FUN_1ff9dc04`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9dc04` |
| Size | `0x3a` bytes |
| Kind | regular |
| Source | [`1ff9dc04_FUN_1ff9dc04.c`](../../../src/agb_arm11_boot/c/1ff9dc04_FUN_1ff9dc04.c) |

## Signature

```c
void FUN_1ff9dc04(int param_1);
```

## Callers

- `1ff99654 FUN_1ff99654`
- `1ff9fd10 FUN_1ff9fd10`
- `1ff9fd6a FUN_1ff9fd6a`
- `1ff9f000 FUN_1ff9f000`

## Callees

- `1ffa0e6c FUN_1ffa0e6c`
- `1ff9e40c FUN_1ff9e40c`
- `1ffa0e58 FUN_1ffa0e58`
- `1ff9f4f0 FUN_1ff9f4f0`

## Decompiled body

```c
void FUN_1ff9dc04(int param_1)

{
  int iVar1;
  char *pcVar2;
  
  pcVar2 = (char *)(param_1 + 0xe0);
  do {
    iVar1 = FUN_1ffa0e6c();
    if (iVar1 == 0) {
      iVar1 = FUN_1ffa0e58((int)*pcVar2);
      if (iVar1 != 0) {
        iVar1 = (int)*pcVar2;
        goto LAB_1ff9dc2c;
      }
    }
    else {
LAB_1ff9dc2c:
      FUN_1ff9f4f0(iVar1);
    }
    iVar1 = FUN_1ff9e40c((int)*pcVar2);
    if (iVar1 == 0) {
      return;
    }
  } while( true );
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
