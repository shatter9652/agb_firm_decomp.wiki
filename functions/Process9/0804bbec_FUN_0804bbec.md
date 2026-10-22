# `FUN_0804bbec`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0804bbec` |
| Size | `0x42` bytes |
| Kind | regular |
| Source | [`0804bbec_FUN_0804bbec.c`](../../../src/Process9/c/0804bbec_FUN_0804bbec.c) |

## Signature

```c
undefined4 FUN_0804bbec(int param_1,int param_2,undefined4 param_3);
```

## Callers

- `0803c330 FUN_0803c330`

## Callees

- `0804bbc0 FUN_0804bbc0`
- `0803964c FUN_0803964c`
- `0803963c FUN_0803963c`

## Referenced data

- `0804bc30 undefined4`
- `0805d090 undefined4`
- `0805d08c undefined4`
- `0804bc34 undefined4`

## Decompiled body

```c
undefined4 FUN_0804bbec(int param_1,int param_2,undefined4 param_3)

{
  int iVar1;
  int iVar2;
  uint uVar3;
  
  FUN_0803964c();
  iVar1 = FUN_0804bbc0(param_1);
  if ((iVar1 != 0) && (iVar2 = FUN_0803963c(), iVar1 = DAT_0804bc30, iVar2 == 0)) {
    *(undefined4 *)(DAT_0804bc30 + 8) = param_3;
    *(int *)(iVar1 + 4) = param_2;
    if (param_2 == 0) {
      uVar3 = 0;
    }
    else {
      uVar3 = 2;
    }
    *DAT_0804bc34 = param_1 << 4 | uVar3 | 1;
    return 1;
  }
  return 0;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
