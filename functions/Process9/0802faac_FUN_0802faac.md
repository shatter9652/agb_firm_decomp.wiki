# `FUN_0802faac`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802faac` |
| Size | `0xf8` bytes |
| Kind | regular |
| Source | [`0802faac_FUN_0802faac.c`](../../../src/Process9/c/0802faac_FUN_0802faac.c) |

## Signature

```c
void FUN_0802faac(undefined1 *param_1);
```

## Callers

- `0804c548 FUN_0804c548`

## Callees

- `08031f50 FUN_08031f50`
- `08031eb4 FUN_08031eb4`
- `080365b8 FUN_080365b8`
- `08039c22 FUN_08039c22`
- `08025e60 FUN_08025e60`
- `080365ce FUN_080365ce`
- `08033cb2 FUN_08033cb2`
- `0804b1ac FUN_0804b1ac`
- `08036a02 FUN_08036a02`
- `08033b36 FUN_08033b36`
- `0802598a FUN_0802598a`
- `0803658c FUN_0803658c`
- `08039c34 FUN_08039c34`
- `0803664c FUN_0803664c`

## Referenced data

- `0802fba4 undefined4`

## Decompiled body

```c
void FUN_0802faac(undefined1 *param_1)

{
  int iVar1;
  undefined1 *puVar2;
  int iVar3;
  char local_2c;
  char acStack_28 [4];
  char local_24 [12];
  undefined1 *local_18;
  
  puVar2 = *(undefined1 **)(param_1 + 4);
  local_18 = param_1 + 0x10;
  FUN_08039c34();
  FUN_0804b1ac(*param_1,*puVar2);
  FUN_0803664c(*param_1,0);
  FUN_08036a02(16000,0);
  FUN_0803664c(*param_1,0xb);
  FUN_080365ce(*param_1,*puVar2,local_24,acStack_28);
  FUN_08039c22(local_18);
  if ((((puVar2[8] != '\0') && (puVar2[0x2f3] == '\0')) && (puVar2[0x2f4] == '\0')) &&
     ((puVar2[0x2f8] != '\0' && (local_24[0] != '\0')))) {
    iVar3 = 0;
    while( true ) {
      FUN_0803658c(param_1,500);
      FUN_08033cb2(param_1);
      FUN_080365b8(param_1);
      iVar1 = FUN_08031f50(puVar2);
      if (iVar1 != 0) break;
      if ((*(int *)(puVar2 + 0x3c) << 0x1c < 0) && (-1 < *(int *)(puVar2 + 0x3c) << 0x1e)) {
        local_2c = '\x01';
        break;
      }
      FUN_08033b36(puVar2,DAT_0802fba4);
      if (((*(uint *)(puVar2 + 0x3c) & ~DAT_0802fba4) != 0) || (iVar3 = iVar3 + 1, 9 < iVar3))
      break;
    }
  }
  FUN_08039c34(local_18);
  FUN_08025e60(puVar2,(int)local_24[0],(int)acStack_28[0],(int)local_2c);
  if (puVar2[0x2f3] != '\0') {
    FUN_08031eb4(puVar2,0x40000000);
  }
  FUN_0802598a(*param_1,*puVar2);
  FUN_08039c22(local_18);
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
