# `FUN_0800aeac`

| | |
|---|---|
| Module | [`agb_arm9_stub`](../../processes/agb_arm9_stub.md) |
| Address | `0800aeac` |
| Size | `0x4a` bytes |
| Kind | regular |
| Source | [`0800aeac_FUN_0800aeac.c`](../../../src/agb_arm9_stub/c/0800aeac_FUN_0800aeac.c) |

## Signature

```c
void FUN_0800aeac(int param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `0800cb1c FUN_0800cb1c`
- `08009154 FUN_08009154`

## Callees

- `0800d77c FUN_0800d77c`
- `0800d684 FUN_0800d684`
- `0800d6b4 FUN_0800d6b4`
- `0800cae4 FUN_0800cae4`

## Decompiled body

```c
void FUN_0800aeac(int param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  undefined1 uVar1;
  
  FUN_0800cae4(*(undefined4 *)(param_1 + 0xac),0x100,param_3,param_4,param_4);
  FUN_0800d684((int)*(char *)(param_1 + 0xe0));
  FUN_0800d6b4((int)*(char *)(param_1 + 0xe0),*(undefined4 *)(param_1 + 0xb0),1);
  if (param_2 != 0) {
    FUN_0800d77c(param_1);
  }
  if (*(char *)(param_1 + 0xe1) == '\0') {
    uVar1 = 1;
  }
  else {
    if (*(char *)(param_1 + 0xe1) != '\x01') {
      return;
    }
    uVar1 = 2;
  }
  *(undefined1 *)(param_1 + 0xe1) = uVar1;
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
