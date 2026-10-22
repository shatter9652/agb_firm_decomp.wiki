# `FUN_0800fbca`

| | |
|---|---|
| Module | [`agb_arm9_stub`](../../processes/agb_arm9_stub.md) |
| Address | `0800fbca` |
| Size | `0x6e` bytes |
| Kind | regular |
| Source | [`0800fbca_FUN_0800fbca.c`](../../../src/agb_arm9_stub/c/0800fbca_FUN_0800fbca.c) |

## Signature

```c
void FUN_0800fbca(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `0800e676 FUN_0800e676`

## Callees

- `0800c7fc FUN_0800c7fc`
- `0800fb2e FUN_0800fb2e`
- `0800cf7c FUN_0800cf7c`
- `0800b5f4 FUN_0800b5f4`
- `0800b872 FUN_0800b872`
- `0800c820 FUN_0800c820`

## Decompiled body

```c
void FUN_0800fbca(undefined4 param_1,int param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 uVar1;
  int iVar2;
  int iVar3;
  int iStack_20;
  undefined4 uStack_1c;
  undefined4 uStack_18;
  
  iStack_20 = param_2;
  uStack_1c = param_3;
  uStack_18 = param_4;
  uVar1 = FUN_0800cf7c();
  iVar2 = FUN_0800b5f4(param_2);
  iVar3 = FUN_0800b872(param_2);
  if ((iVar2 != 0) &&
     (FUN_0800c7fc(uVar1,*(int *)(param_2 + 4) + 0x30), *(int *)(param_2 + 0x3c) != 0 || iVar3 != 0)
     ) {
    FUN_0800c820(uVar1,(int)*(short *)(param_2 + 0x14));
  }
  if (*(int *)(param_2 + 0x3c) == 0) {
    if (iVar3 == 0) {
      return;
    }
  }
  else {
    FUN_0800fb2e(&iStack_20,*(undefined4 *)(param_2 + 8));
    FUN_0800c7fc(uVar1,&iStack_20);
    if (iVar3 == 0) {
      return;
    }
    FUN_0800c820(uVar1,(int)*(short *)(param_2 + 0x14));
  }
  FUN_0800c7fc(uVar1,*(int *)(param_2 + 0xc) + 0x30);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
