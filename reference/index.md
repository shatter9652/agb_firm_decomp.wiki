# AGB_FIRM reference

Generated reference for the 3DS `agb.firm` modules recovered by the
export pipeline in this tree. Every number here is measured from the
Ghidra program or from `firms/agb.firm` itself, and `make wiki`
rewrites this page - do not edit it.

## Processes

- **[AgbBg](../processes/AgbBg.md)** — ARM11 application/back-end: FCRAM and AXI-WRAM reconfiguration, GBA frame capture and scaling, input, LGY11 and LGYCAP programming. (1013 functions)
- **[Process9](../processes/Process9.md)** — ARM9 system module: the AGB save-bus proxy, ARM7 stub install, title/media services and FIRM checking. (1960 functions)
- **[agb_arm11_boot](../processes/agb_arm11_boot.md)** — Raw ARM11 boot strap (FIRM section 1): brings up AgbBg. (669 functions)
- **[agb_arm11_entry](../processes/agb_arm11_entry.md)** — Raw ARM11 entry stub (FIRM section 2): a jump table, 19 functions. (19 functions)
- **[agb_arm9_stub](../processes/agb_arm9_stub.md)** — ARM9 stub that runs ahead of the Process9 NCCH in FIRM section 3. (484 functions)

## Reference

- [Memory map](memory-map.md)
- [Supervisor calls](svc.md)
- [Function index](../functions/Process9/index.md)

## Source and build

The matching source tree is `src/<module>/c/*.c` with headers in
`include/`. See `docs/` for the pipeline, the compiler, and how to
patch a module.

## See also

- [Overview](../Overview.md)
- [Naming and symbols](../Naming-and-Symbols.md)
- [Tools](../Tools.md)

> Decompiler output is a reconstruction. Names, types and statement
> shapes are inferred; addresses are exact.
