# `FUN_0802dcfa`

| | |
|---|---|
| Module | [`Process9`](../../processes/Process9.md) |
| Address | `0802dcfa` |
| Size | `0x6a` bytes |
| Kind | leaf |
| Source | [`0802dcfa_FUN_0802dcfa.c`](../../../src/Process9/c/0802dcfa_FUN_0802dcfa.c) |

## Signature

```c
int FUN_0802dcfa(undefined4 *param_1);
```

## Callers

- `0802c6e0 FUN_0802c6e0`

## Callees

_Leaf: no resolved direct calls._

## Decompiled body

```c
int FUN_0802dcfa(undefined4 *param_1)

{
  int iVar1;
  char *pcVar2;
  int iVar3;
  int iVar4;
  byte *pbVar5;
  byte bVar6;
  int iVar7;
  
  pcVar2 = (char *)*param_1;
  if (pcVar2 == (char *)0x0) {
    iVar1 = 0;
    iVar7 = 0;
    do {
      pbVar5 = (byte *)param_1[iVar1 + 3];
      iVar3 = 0;
      do {
        if (*pbVar5 != 0xff) {
          bVar6 = 1;
          iVar4 = 0;
          do {
            if ((*pbVar5 & bVar6) == 0) {
              return iVar3 * 8 + iVar7 + iVar4;
            }
            iVar4 = iVar4 + 1;
            bVar6 = bVar6 << 1;
          } while (iVar4 < 8);
        }
        iVar3 = iVar3 + 1;
        pbVar5 = pbVar5 + 1;
      } while (iVar3 < 0x200);
      iVar1 = iVar1 + 1;
      iVar7 = iVar7 + 0x200;
    } while (iVar1 < 2);
  }
  else {
    iVar1 = 0;
    do {
      if (*pcVar2 == '\0') {
        return iVar1;
      }
      iVar1 = iVar1 + 1;
      pcVar2 = pcVar2 + 1;
    } while (iVar1 < 0x2000);
  }
  return -1;
}
```

> Addresses and pseudocode are Ghidra observations, not original source.
