# Contents

* [Introduction](#introduction)
* [Zilog NMOS Date Code 8039](#zilog-nmos-date-code-8039)
* [Zilog NMOS Date Code 8644](#zilog-nmos-date-code-8644)
* [Zilog NMOS Date Code 8811](#zilog-nmos-date-code-8811)
* [SGS NMOS](#sgs-nmos)
* [NEC NMOS](#nec-nmos)
* [Zilog CMOS](#zilog-cmos)
* [ST CMOS](#st-cmos)
* [Test Program](#test-program)

# Introduction

This page documents the observed behaviour of the undocumented X/Y flags on several Z80 CPUs.

The test generates a 256x256 pixel graphic, showing the X or Y flag value for all values of F (Y axis) and A (X axis)

For each CPU, a total of 16 runs were done, varying the following:
- plotting the X flag (bit 3) and the Y flag (bit 5)
- testing CCF and SCF
- testing with four different instruction sequences

The four different instruction sequences were

Sequence A:
```
POP AF
CCF or SCF
PUSH AF
```
Sequence B:
```
POP AF
NOP
CCF or SCF
PUSH AF
```
Sequence C:
```
POP AF
LD R,A
CCF or SCF
PUSH AF
```
Sequence D:
```
POP AF
XOR &00
CCF or SCF
PUSH AF
```
Of these, sequences A, B, and C cover the case where the preceding instruction doesn't update the flags, and sequence D covers the case where the preceding instruction does update the flags.

Note: Patrik Rak produced similar test in 2022 called [z80ccfscr](https://github.com/raxoft/z80test/blob/master/src/z80ccfscr.asm). That test exlores a smaller state space:
* Flags in the range 40-4F, CCF
* CCF only
* Sequence A only

# Zilog NMOS Date Code 8039

[[/images/zilog_8039_nmos/cpu.jpg]]

[[/images/zilog_8039_nmos/capture0.png]]
[[/images/zilog_8039_nmos/capture1.png]]
[[/images/zilog_8039_nmos/capture2.png]]
[[/images/zilog_8039_nmos/capture3.png]]
[[/images/zilog_8039_nmos/capture4.png]]
[[/images/zilog_8039_nmos/capture5.png]]
[[/images/zilog_8039_nmos/capture6.png]]
[[/images/zilog_8039_nmos/capture7.png]]
[[/images/zilog_8039_nmos/capture8.png]]
[[/images/zilog_8039_nmos/capture9.png]]
[[/images/zilog_8039_nmos/capture10.png]]
[[/images/zilog_8039_nmos/capture11.png]]
[[/images/zilog_8039_nmos/capture12.png]]
[[/images/zilog_8039_nmos/capture13.png]]
[[/images/zilog_8039_nmos/capture14.png]]
[[/images/zilog_8039_nmos/capture15.png]]

# Zilog NMOS Date Code 8644

[[/images/zilog_8644_nmos/cpu.jpg]]

[[/images/zilog_8644_nmos/capture0.png]]
[[/images/zilog_8644_nmos/capture1.png]]
[[/images/zilog_8644_nmos/capture2.png]]
[[/images/zilog_8644_nmos/capture3.png]]
[[/images/zilog_8644_nmos/capture4.png]]
[[/images/zilog_8644_nmos/capture5.png]]
[[/images/zilog_8644_nmos/capture6.png]]
[[/images/zilog_8644_nmos/capture7.png]]
[[/images/zilog_8644_nmos/capture8.png]]
[[/images/zilog_8644_nmos/capture9.png]]
[[/images/zilog_8644_nmos/capture10.png]]
[[/images/zilog_8644_nmos/capture11.png]]
[[/images/zilog_8644_nmos/capture12.png]]
[[/images/zilog_8644_nmos/capture13.png]]
[[/images/zilog_8644_nmos/capture14.png]]
[[/images/zilog_8644_nmos/capture15.png]]

# Zilog NMOS Date Code 8811

[[/images/zilog_8811_nmos/cpu.jpg]]

[[/images/zilog_8811_nmos/capture0.png]]
[[/images/zilog_8811_nmos/capture1.png]]
[[/images/zilog_8811_nmos/capture2.png]]
[[/images/zilog_8811_nmos/capture3.png]]
[[/images/zilog_8811_nmos/capture4.png]]
[[/images/zilog_8811_nmos/capture5.png]]
[[/images/zilog_8811_nmos/capture6.png]]
[[/images/zilog_8811_nmos/capture7.png]]
[[/images/zilog_8811_nmos/capture8.png]]
[[/images/zilog_8811_nmos/capture9.png]]
[[/images/zilog_8811_nmos/capture10.png]]
[[/images/zilog_8811_nmos/capture11.png]]
[[/images/zilog_8811_nmos/capture12.png]]
[[/images/zilog_8811_nmos/capture13.png]]
[[/images/zilog_8811_nmos/capture14.png]]
[[/images/zilog_8811_nmos/capture15.png]]

# SGS NMOS

[[/images/sgs_nmos/cpu.jpg]]

[[/images/sgs_nmos/capture0.png]]
[[/images/sgs_nmos/capture1.png]]
[[/images/sgs_nmos/capture2.png]]
[[/images/sgs_nmos/capture3.png]]
[[/images/sgs_nmos/capture4.png]]
[[/images/sgs_nmos/capture5.png]]
[[/images/sgs_nmos/capture6.png]]
[[/images/sgs_nmos/capture7.png]]
[[/images/sgs_nmos/capture8.png]]
[[/images/sgs_nmos/capture9.png]]
[[/images/sgs_nmos/capture10.png]]
[[/images/sgs_nmos/capture11.png]]
[[/images/sgs_nmos/capture12.png]]
[[/images/sgs_nmos/capture13.png]]
[[/images/sgs_nmos/capture14.png]]
[[/images/sgs_nmos/capture15.png]]

# NEC NMOS

[[/images/nec_nmos/cpu.jpg]]

[[/images/nec_nmos/capture0.png]]
[[/images/nec_nmos/capture1.png]]
[[/images/nec_nmos/capture2.png]]
[[/images/nec_nmos/capture3.png]]
[[/images/nec_nmos/capture4.png]]
[[/images/nec_nmos/capture5.png]]
[[/images/nec_nmos/capture6.png]]
[[/images/nec_nmos/capture7.png]]
[[/images/nec_nmos/capture8.png]]
[[/images/nec_nmos/capture9.png]]
[[/images/nec_nmos/capture10.png]]
[[/images/nec_nmos/capture11.png]]
[[/images/nec_nmos/capture12.png]]
[[/images/nec_nmos/capture13.png]]
[[/images/nec_nmos/capture14.png]]
[[/images/nec_nmos/capture15.png]]

# Zilog CMOS

[[/images/zilog_cmos/cpu.jpg]]

[[/images/zilog_cmos/capture0.png]]
[[/images/zilog_cmos/capture1.png]]
[[/images/zilog_cmos/capture2.png]]
[[/images/zilog_cmos/capture3.png]]
[[/images/zilog_cmos/capture4.png]]
[[/images/zilog_cmos/capture5.png]]
[[/images/zilog_cmos/capture6.png]]
[[/images/zilog_cmos/capture7.png]]
[[/images/zilog_cmos/capture8.png]]
[[/images/zilog_cmos/capture9.png]]
[[/images/zilog_cmos/capture10.png]]
[[/images/zilog_cmos/capture11.png]]
[[/images/zilog_cmos/capture12.png]]
[[/images/zilog_cmos/capture13.png]]
[[/images/zilog_cmos/capture14.png]]
[[/images/zilog_cmos/capture15.png]]

# ST CMOS

[[/images/st_cmos/cpu.jpg]]

[[/images/st_cmos/capture0.png]]
[[/images/st_cmos/capture1.png]]
[[/images/st_cmos/capture2.png]]
[[/images/st_cmos/capture3.png]]
[[/images/st_cmos/capture4.png]]
[[/images/st_cmos/capture5.png]]
[[/images/st_cmos/capture6.png]]
[[/images/st_cmos/capture7.png]]
[[/images/st_cmos/capture8.png]]
[[/images/st_cmos/capture9.png]]
[[/images/st_cmos/capture10.png]]
[[/images/st_cmos/capture11.png]]
[[/images/st_cmos/capture12.png]]
[[/images/st_cmos/capture13.png]]
[[/images/st_cmos/capture14.png]]
[[/images/st_cmos/capture15.png]]

# Test Program

The above tests were run on a 6MHz Acorn Z80 Second processor using the following program.
```
   10 INPUT "CPU NAME ";CPU$
   20 FOR F=0 TO 1
   30   FOR INSTR=0 TO 3
   40     FOR CF=0 TO 1
   50       code%=&E000
   60       OSWRCH=&FFEE
   70       FOR I%=0 TO 2 STEP 2
   80         P%=code%
   90         [OPT I%
  100         .test
  110         \ SET Y/X FLAGS
  120         LD DE,&0000
  130         .loop
  140         PUSH DE
  150         POP AF
  160         ]
  170         IF INSTR=1 THEN [OPT I%:NOP:]
  180         IF INSTR=2 THEN [OPT I%:LD R,A:]
  190         IF INSTR=3 THEN [OPT I%:XOR &00:]
  200         IF CF=0 THEN [OPT I%:CCF:]
  210         IF CF=1 THEN [OPT I%:SCF:]
  220         [OPT I%
  230         \ SAVE FLAGS
  240         PUSH AF
  250         LD A,25
  260         CALL OSWRCH
  270         POP HL
  280         LD A,L
  290         ]
  300         IF F=0 THEN [OPT I%:AND &08:RRCA:RRCA:]
  310         IF F=1 THEN [OPT I%:AND &20:RRCA:RRCA:RRCA:RRCA:]
  320         [OPT I%
  330         OR &45
  340         XOR &02
  350         CALL OSWRCH
  360         LD L,D
  370         LD H,&00
  380         ADD HL,HL
  390         ADD HL,HL
  400         LD A,L
  410         CALL OSWRCH
  420         LD A,H
  430         CALL OSWRCH
  440         LD L,E
  450         LD H,&00
  460         ADD HL,HL
  470         ADD HL,HL
  480         LD A,L
  490         CALL OSWRCH
  500         LD A,H
  510         CALL OSWRCH
  520         .skip
  530         INC E
  540         JR NZ,loop
  550         INC D
  560         JR NZ,loop
  570         RET
  580         ]
  590         NEXT
  600       MODE 4
  610       VDU 23,1,0;0;0;0;
  620       MOVE 1100,250
  630       DRAW 1100,100
  640       DRAW 1250,100
  650       MOVE 1100,250:DRAW 1080,230
  660       MOVE 1100,250:DRAW 1120,230
  670       MOVE 1250,100:DRAW 1230,120
  680       MOVE 1250,100:DRAW 1230,80
  690       VDU 31,33,26,ASC"F"
  700       VDU 31,36,29,ASC"A"
  710       VDU 28,32,31,39,0,30
  720       PRINT "CPU:"'CPU$''
  730       PRINT "TESTING:";
  740       IF INSTR=0 PRINT "POP AF"
  750       IF INSTR=1 PRINT "POP AF"'"NOP"
  760       IF INSTR=2 PRINT "POP AF"'"LD R,A"
  770       IF INSTR=3 PRINT "POP AF"'"XOR &00"
  780       IF CF=0 PRINT "CCF" ELSE PRINT "SCF"
  790       PRINT "PUSH AF"'
  800       PRINT '"GRAPH:"'CHR$(ASC("X")+F);" FLAG"
  810       PRINT '"X AXIS:"'"A:00-FF"
  820       PRINT '"Y AXIS:"'"F:00-FF"
  830       CALL test
  840       REM TAKE A SCREEN SHOT
  850       *MOTOR 1
  860       T=TIME
  870       REPEAT UNTIL TIME>T+20
  880       *MOTOR 0
  890       NEXT
  900     NEXT
  910   NEXT
```