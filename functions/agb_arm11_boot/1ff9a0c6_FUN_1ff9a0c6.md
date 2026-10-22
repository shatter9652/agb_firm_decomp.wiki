# `FUN_1ff9a0c6`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9a0c6` |
| Size | `0xda` bytes |
| Kind | regular |
| Source | [`1ff9a0c6_FUN_1ff9a0c6.c`](../../../src/agb_arm11_boot/c/1ff9a0c6_FUN_1ff9a0c6.c) |

## Signature

```c
longlong FUN_1ff9a0c6(int param_1,uint param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff98130 FUN_1ff98130`

## Callees

- `1ff9aa16 FUN_1ff9aa16`
- `1ff9fc2c FUN_1ff9fc2c`
- `1ff9e40c FUN_1ff9e40c`
- `1ff9a9f4 FUN_1ff9a9f4`
- `1ff9aa0a FUN_1ff9aa0a`
- `1ff9faec FUN_1ff9faec`
- `1ff9f3bc FUN_1ff9f3bc`

## Decompiled body

```c
longlong FUN_1ff9a0c6(int param_1,uint param_2,undefined4 param_3,undefined4 param_4)

{
  uint uVar1;
  uint uVar2;
  char *pcVar3;
  uint uStack_20;
  uint local_1c;
  uint local_18;
  
  uStack_20 = param_2;
  local_1c = param_3;
  local_18 = param_4;
  FUN_1ff9faec(&uStack_20,param_1 + 0x520);
  pcVar3 = (char *)(param_1 + 0xe0);
  uVar1 = FUN_1ff9fc2c((int)*pcVar3);
  local_1c = FUN_1ff9a9f4((int)*pcVar3,0);
  local_18 = FUN_1ff9a9f4((int)*pcVar3,1);
  FUN_1ff9aa0a((int)*pcVar3);
  FUN_1ff9aa16((int)*pcVar3);
  FUN_1ff9e40c((int)*pcVar3);
  uVar2 = (*(int *)(param_1 + 0xd8) - *(int *)(param_1 + 0xac)) + *(int *)(param_1 + 0xb0);
  if (*(char *)(param_1 + 0xe1) != '\x02') {
    if (*(char *)(param_1 + 0xe1) != '\x01') {
      FUN_1ff9f3bc(&uStack_20);
      return CONCAT44(uStack_20,4);
    }
    if (((uVar2 != 0) &&
        ((*(byte *)(param_1 + 0xdc) == 0 || (*(byte *)(param_1 + 0xdc) <= local_1c)))) &&
       ((*(byte *)(param_1 + 0xdd) == 0 || (*(byte *)(param_1 + 0xdd) <= local_18)))) {
      if (uVar1 < uVar2) {
        FUN_1ff9f3bc(&uStack_20);
        return (ulonglong)uStack_20 << 0x20;
      }
      if (uVar1 == uVar2) {
        if (*(char *)(param_1 + 0x74) != '\0') {
          FUN_1ff9f3bc(&uStack_20);
          return CONCAT44(uStack_20,1);
        }
      }
      else if (((uVar1 != uVar2 + 2) || (*(char *)(param_1 + 0x74) == '\0')) ||
              (*(char *)(param_1 + 0x75) == '\0')) goto LAB_1ff9a196;
      FUN_1ff9f3bc(&uStack_20);
      return CONCAT44(uStack_20,2);
    }
  }
LAB_1ff9a196:
  FUN_1ff9f3bc(&uStack_20);
  return CONCAT44(uStack_20,3);
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
