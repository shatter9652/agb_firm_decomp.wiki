# `FUN_1ffac558`

| | |
|---|---|
| Module | [`agb_arm11_entry`](../../processes/agb_arm11_entry.md) |
| Address | `1ffac558` |
| Size | `0xd8` bytes |
| Kind | wrapper (single call) |
| Source | [`1ffac558_FUN_1ffac558.c`](../../../src/agb_arm11_entry/c/1ffac558_FUN_1ffac558.c) |

## Signature

```c
uint FUN_1ffac558(int param_1);
```

## Callers

_No resolved direct callers (entry point, callback or indirect-only)._ 

## Callees

- `1ffac264 FUN_1ffac264`

## Referenced data

- `1ffac794 undefined *`
- `1ffac7a9 undefined1`
- `1ffac7aa undefined1`
- `1ffac79c undefined4`
- `1ffac798 undefined *`
- `1ffac7a0 undefined4`
- `1ffac788 undefined4`
- `1ffac7a4 undefined4`

## Decompiled body

```c
/* WARNING: Removing unreachable block (ram,0x1ffac584) */

uint FUN_1ffac558(int param_1)

{
  uint uVar1;
  
  if (param_1 == 0) {
    do {
    } while( true );
  }
  coproc_moveto_Invalidate_unified_TLB_unlocked(0);
  coproc_moveto_Translation_table_base_0(DAT_1ffac7a0);
  coproc_moveto_Translation_table_base_1(DAT_1ffac7a0);
  coproc_moveto_Translation_table_control(3);
  coproc_moveto_Context_ID(0);
  coproc_moveto_Domain_Access_Control(1);
  FUN_1ffac264(param_1,DAT_1ffac7a0);
  *DAT_1ffac788 = *DAT_1ffac788 | 1;
  uVar1 = coproc_movefrom_Auxiliary_Control();
  coproc_moveto_Auxiliary_Control(uVar1 | 0x2f);
  uVar1 = coproc_movefrom_Control();
  coproc_moveto_Control(uVar1 | DAT_1ffac7a4);
  coproc_moveto_Flush_Prefetch_Buffer(0);
  coproc_moveto_Invalidate_Entire_Instruction(0);
  coproc_moveto_Invalidate_Entire_Data_cache(0);
  coproc_moveto_Invalidate_unified_TLB_unlocked(0);
  coproc_moveto_Data_Memory_Barrier(0);
  coproc_moveto_Flush_Prefetch_Buffer(0);
  coproc_moveto_Invalidate_Entire_Data_Cache(0);
  coproc_moveto_Data_Memory_Barrier(0);
  coproc_moveto_Invalidate_Entire_Instruction(0);
  coproc_moveto_Instruction_cache(0,6);
  coproc_moveto_Data_Synchronization(0);
  coproc_moveto_Flush_Prefetch_Buffer(0);
  return uVar1 | DAT_1ffac7a4;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
