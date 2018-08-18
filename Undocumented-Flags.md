# Introduction

In developing and testing the Z80 Decoder, it's become apparent there are still a few wrinkles in the way the Z80 sets the undocumented X (bit 3) and Y (bit 5) flags.

My starting point for the undocumented flags was Sean Riddle's excellent document titled: [The Undocumented Z80 Documented](http://www.z80.info/zip/z80-documented.pdf). Specifically section 4.

In this page I'll summarise the new information I have discovered (or possibly rediscovered)

# Interrupted block instructions

When an LDxR / CPxR / INxR / OTxR completes normally, the flags are exactly as described in the reference above.

However, when they are interrupted, the interrupt handler sees the flags in a different state.

## LDxR / CPxR interrupted

When LDxR or CPxR is interrupted:
```
YF = PC.13
XF = PC.11
```
where PC is the address of the start of the instruction (i.e. the 0xED prefix)

## OTxR interrupted

When OTxR is interrupted:
```
YF = PC.13
XF = PC.11
```
In addition, the P and V flags are set differently to what is described in the reference above.

The normal behaviour is:
```
tmp



# SCF/CCF

In 2012 Patrik Rak [discovered](https://www.worldofspectrum.org/forums/discussion/41704/scf-ccf-flags-new-discovery) that the setting of the X and Y flags depends on whether the preceding instruction modified the flags or not. Specifically:

If the previous instruction modified the flags, then:
```
if <previous instruction modified the flags> then
   YF = A.5
   XF = A.3
else
   YF = YF | A.5
   XF = XF | A.3
endif
```
I verified this to be the case with the Zilog NMOS Z80 (and second sources).

But with the NEC NMOS Z80 it is always:
```
   YF = A.5
   XF = A.3
```

And with the ST CMOS Z80 it is:
```
XF = A.3
if <previous instruction modified the flags> then
   YF = A.5
else
   YF = YF | A.5
endif
```
Note: For this behaviour, POP AF is not in the class of flag modifying instructions.