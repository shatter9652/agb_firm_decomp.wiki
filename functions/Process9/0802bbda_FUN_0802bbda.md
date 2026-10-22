# `FUN_0802bbda`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802bbda` |
| Size | `0x6c` bytes |
| Kind | regular |
| Source | [`0802bbda_FUN_0802bbda.c`](../../../src/Process9/c/0802bbda_FUN_0802bbda.c) |

## Signature

```c
undefined4 FUN_0802bbda(int param_1,uint param_2);
```

## Callers

- `0802b576 FUN_0802b576`

## Callees

- `08039c18 FUN_08039c18`
- `0802d52e FUN_0802d52e`
- `08033d38 FUN_08033d38`
- `08039b4c FUN_08039b4c`

## Decompiled body

```c
undefined4 FUN_0802bbda(int param_1,uint param_2)

{
  int iVar1;
  undefined4 local_1c [2];
  
  if ((param_2 < 2) || (*(uint *)(param_1 + 0xa0) <= param_2)) {
    param_2 = 2;
  }
  iVar1 = FUN_08033d38(param_1,0,param_2,0,local_1c,1,1);
  if (iVar1 == 0) {
    iVar1 = FUN_08039c18();
    if (iVar1 == 6) {
      FUN_08039b4c();
      local_1c[0] = 0;
      iVar1 = FUN_0802d52e(param_1,1);
      if ((iVar1 != 0) && (iVar1 = FUN_08033d38(param_1,0,param_2,0,local_1c,1,1), iVar1 != 0)) {
        return local_1c[0];
      }
    }
    local_1c[0] = 0;
  }
  return local_1c[0];
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
