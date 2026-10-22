# `FUN_0802aaec`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802aaec` |
| Size | `0x6a` bytes |
| Kind | regular |
| Source | [`0802aaec_FUN_0802aaec.c`](../../../src/Process9/c/0802aaec_FUN_0802aaec.c) |

## Signature

```c
undefined4 FUN_0802aaec(int param_1);
```

## Callers

- `0802a65c FUN_0802a65c`

## Callees

- `08038944 FUN_08038944`
- `080352b8 FUN_080352b8`
- `08038834 FUN_08038834`
- `08037a82 FUN_08037a82`
- `0803890c FUN_0803890c`
- `08039b40 FUN_08039b40`

## Decompiled body

```c
undefined4 FUN_0802aaec(int param_1)

{
  int iVar1;
  int iVar2;
  
  if (*(int *)(param_1 + 0x2c) == 8) {
    iVar1 = FUN_08038834(param_1,*(undefined2 *)(param_1 + 0xac));
    if (iVar1 == 0) {
      FUN_08039b40(0x41);
      return 0;
    }
    iVar2 = *(int *)(iVar1 + 0x24);
    if ((*(int *)(iVar2 + 0x1e8) != -1) || (*(int *)(iVar2 + 0x1ec) != -1)) {
      FUN_080352b8(iVar2 + 0x1e8,0xffffffff);
      FUN_080352b8(iVar2 + 0x1ec,0xffffffff);
      iVar2 = FUN_08037a82(iVar1);
      if (iVar2 == 0) {
        FUN_08039b40(0x4a);
        FUN_08038944(iVar1);
        return 0;
      }
    }
    FUN_0803890c(iVar1);
  }
  return 1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
