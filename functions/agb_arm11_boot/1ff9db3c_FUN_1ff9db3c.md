# `FUN_1ff9db3c`

| | |
|---|---|
| Module | [`agb_arm11_boot`](../../processes/agb_arm11_boot.md) |
| Address | `1ff9db3c` |
| Size | `0x7c` bytes |
| Kind | regular |
| Source | [`1ff9db3c_FUN_1ff9db3c.c`](../../../src/agb_arm11_boot/c/1ff9db3c_FUN_1ff9db3c.c) |

## Signature

```c
void FUN_1ff9db3c(int param_1,undefined4 param_2);
```

## Callers

- `1ff9dbb8 FUN_1ff9dbb8`
- `1ff98e9c FUN_1ff98e9c`
- `1ff9a328 FUN_1ff9a328`
- `1ff9c4d8 FUN_1ff9c4d8`

## Callees

- `1ffa55a0 FUN_1ffa55a0`
- `1ffa0bac FUN_1ffa0bac`

## Decompiled body

```c
void FUN_1ff9db3c(int param_1,undefined4 param_2)

{
  int iVar1;
  undefined4 unaff_r4;
  undefined4 unaff_r5;
  undefined4 unaff_r6;
  undefined4 unaff_r7;
  undefined4 unaff_r8;
  undefined4 unaff_r9;
  undefined4 unaff_r10;
  undefined4 unaff_r11;
  code *in_lr;
  undefined4 in_fpexc;
  undefined4 UNRECOVERED_JUMPTABLE;
  
  if (*(char *)(param_1 + 0xc) != '\0') {
    *(undefined1 *)(param_1 + 0xc) = 0;
    *(undefined4 *)(param_1 + 8) = 1;
    enableIRQinterrupts();
    iVar1 = (((uint)&stack0x00000000 >> 0xc) + 1) * 0x1000;
    *(undefined4 *)(iVar1 + -0xb0) = unaff_r4;
    *(undefined4 *)(iVar1 + -0xac) = unaff_r5;
    *(undefined4 *)(iVar1 + -0xa8) = unaff_r6;
    *(undefined4 *)(iVar1 + -0xa4) = unaff_r7;
    *(undefined4 *)(iVar1 + -0xa0) = unaff_r8;
    *(undefined4 *)(iVar1 + -0x9c) = unaff_r9;
    *(undefined4 *)(iVar1 + -0x98) = unaff_r10;
    *(undefined4 *)(iVar1 + -0x94) = unaff_r11;
    *(BADSPACEBASE **)(iVar1 + -0x90) = register0x00000054;
    *(code **)(iVar1 + -0x8c) = in_lr;
    *(undefined4 *)(iVar1 + -8) = in_fpexc;
    UNRECOVERED_JUMPTABLE = in_lr;
    while( true ) {
      iVar1 = FUN_1ffa0bac(param_1,param_2);
      if (iVar1 != 0) {
        UNRECOVERED_JUMPTABLE = (code *)0x1ff9db88;
        FUN_1ffa55a0();
      }
      disableIRQinterrupts();
      if (*(char *)(param_1 + 0xc) == '\0') break;
      *(undefined1 *)(param_1 + 0xc) = 0;
      enableIRQinterrupts();
      param_2 = 0;
    }
    *(undefined4 *)(param_1 + 8) = 0;
                    /* WARNING: Could not recover jumptable at 0x1ff9db9c. Too many branches */
                    /* WARNING: Treating indirect jump as call */
    (*UNRECOVERED_JUMPTABLE)();
    return;
  }
  return;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
