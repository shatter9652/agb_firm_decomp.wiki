# `FUN_1ff9ec28`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9ec28` |
| Size | `0x14` bytes |
| Kind | wrapper (single call) |
| Source | [`1ff9ec28_FUN_1ff9ec28.c`](../../../src/agb_arm11_boot/c/1ff9ec28_FUN_1ff9ec28.c) |

## Signature

```c
undefined4 FUN_1ff9ec28(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4);
```

## Callers

- `1ff98d24 FUN_1ff98d24`
- `1ff9cd00 FUN_1ff9cd00`
- `1ff99654 FUN_1ff99654`
- `1ff9ad88 FUN_1ff9ad88`
- `1ff9c250 FUN_1ff9c250`
- `1ff9f3ca FUN_1ff9f3ca`
- `1ff9a434 FUN_1ff9a434`
- `1ffa1004 FUN_1ffa1004`
- `1ff99fac FUN_1ff99fac`
- `1ff98130 FUN_1ff98130`
- `1ff99488 FUN_1ff99488`
- `1ffa1b04 FUN_1ffa1b04`
- `1ff97e28 FUN_1ff97e28`
- `1ff9fc0c FUN_1ff9fc0c`
- `1ff9d284 FUN_1ff9d284`
- `1ff9d7b8 FUN_1ff9d7b8`
- `1ff98450 FUN_1ff98450`
- `1ff9b920 FUN_1ff9b920`
- `1ff9da50 FUN_1ff9da50`
- `1ff98520 FUN_1ff98520`
- `1ff98730 FUN_1ff98730`
- `1ff988a4 FUN_1ff988a4`

## Callees

- `1ff9db22 FUN_1ff9db22`

## Decompiled body

```c
undefined4 FUN_1ff9ec28(undefined4 param_1,undefined4 param_2,undefined4 param_3,undefined4 param_4)

{
  undefined4 *puVar1;
  undefined4 uStack_c;
  
  uStack_c = param_4;
  puVar1 = (undefined4 *)FUN_1ff9db22(&uStack_c,0xfffffffb,param_1,1,param_2);
  return *puVar1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
