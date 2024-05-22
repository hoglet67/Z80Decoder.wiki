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
Sequences A, B and C cover the case where the preceding instruction doesn't update the flags, and sequence D covers the case where the preceding instruction does update the flags.

Note: Patrik Rak produced similar test in 2022 called [z80ccfscr](https:/github.com/raxoft/z80test/blob/master/src/z80ccfscr.asm). That test exlores a smaller state space:
* Flags in the range 40-4F
* CCF only
* Sequence A only

# Zilog NMOS Date Code 8039

[[/images/zilog_nmos_8039/cpu.jpg]]

[[/images/zilog_nmos_8039/3_5MHz/capture0.png]]
[[/images/zilog_nmos_8039/3_5MHz/capture1.png]]
[[/images/zilog_nmos_8039/3_5MHz/capture2.png]]
[[/images/zilog_nmos_8039/3_5MHz/capture3.png]]
[[/images/zilog_nmos_8039/3_5MHz/capture4.png]]
[[/images/zilog_nmos_8039/3_5MHz/capture5.png]]
[[/images/zilog_nmos_8039/3_5MHz/capture6.png]]
[[/images/zilog_nmos_8039/3_5MHz/capture7.png]]
[[/images/zilog_nmos_8039/3_5MHz/capture8.png]]
[[/images/zilog_nmos_8039/3_5MHz/capture9.png]]
[[/images/zilog_nmos_8039/3_5MHz/capture10.png]]
[[/images/zilog_nmos_8039/3_5MHz/capture11.png]]
[[/images/zilog_nmos_8039/3_5MHz/capture12.png]]
[[/images/zilog_nmos_8039/3_5MHz/capture13.png]]
[[/images/zilog_nmos_8039/3_5MHz/capture14.png]]
[[/images/zilog_nmos_8039/3_5MHz/capture15.png]]

# Zilog NMOS Date Code 8644

[[/images/zilog_nmos_8644/cpu.jpg]]

[[/images/zilog_nmos_8644/3_5MHz/capture0.png]]
[[/images/zilog_nmos_8644/3_5MHz/capture1.png]]
[[/images/zilog_nmos_8644/3_5MHz/capture2.png]]
[[/images/zilog_nmos_8644/3_5MHz/capture3.png]]
[[/images/zilog_nmos_8644/3_5MHz/capture4.png]]
[[/images/zilog_nmos_8644/3_5MHz/capture5.png]]
[[/images/zilog_nmos_8644/3_5MHz/capture6.png]]
[[/images/zilog_nmos_8644/3_5MHz/capture7.png]]
[[/images/zilog_nmos_8644/3_5MHz/capture8.png]]
[[/images/zilog_nmos_8644/3_5MHz/capture9.png]]
[[/images/zilog_nmos_8644/3_5MHz/capture10.png]]
[[/images/zilog_nmos_8644/3_5MHz/capture11.png]]
[[/images/zilog_nmos_8644/3_5MHz/capture12.png]]
[[/images/zilog_nmos_8644/3_5MHz/capture13.png]]
[[/images/zilog_nmos_8644/3_5MHz/capture14.png]]
[[/images/zilog_nmos_8644/3_5MHz/capture15.png]]

# Zilog NMOS Date Code 8811

[[/images/zilog_nmos_8811/cpu.jpg]]

[[/images/zilog_nmos_8811/3_5MHz/capture0.png]]
[[/images/zilog_nmos_8811/3_5MHz/capture1.png]]
[[/images/zilog_nmos_8811/3_5MHz/capture2.png]]
[[/images/zilog_nmos_8811/3_5MHz/capture3.png]]
[[/images/zilog_nmos_8811/3_5MHz/capture4.png]]
[[/images/zilog_nmos_8811/3_5MHz/capture5.png]]
[[/images/zilog_nmos_8811/3_5MHz/capture6.png]]
[[/images/zilog_nmos_8811/3_5MHz/capture7.png]]
[[/images/zilog_nmos_8811/3_5MHz/capture8.png]]
[[/images/zilog_nmos_8811/3_5MHz/capture9.png]]
[[/images/zilog_nmos_8811/3_5MHz/capture10.png]]
[[/images/zilog_nmos_8811/3_5MHz/capture11.png]]
[[/images/zilog_nmos_8811/3_5MHz/capture12.png]]
[[/images/zilog_nmos_8811/3_5MHz/capture13.png]]
[[/images/zilog_nmos_8811/3_5MHz/capture14.png]]
[[/images/zilog_nmos_8811/3_5MHz/capture15.png]]

# SGS NMOS

[[/images/sgs_nmos/cpu.jpg]]

[[/images/sgs_nmos/3_5MHz/capture0.png]]
[[/images/sgs_nmos/3_5MHz/capture1.png]]
[[/images/sgs_nmos/3_5MHz/capture2.png]]
[[/images/sgs_nmos/3_5MHz/capture3.png]]
[[/images/sgs_nmos/3_5MHz/capture4.png]]
[[/images/sgs_nmos/3_5MHz/capture5.png]]
[[/images/sgs_nmos/3_5MHz/capture6.png]]
[[/images/sgs_nmos/3_5MHz/capture7.png]]
[[/images/sgs_nmos/3_5MHz/capture8.png]]
[[/images/sgs_nmos/3_5MHz/capture9.png]]
[[/images/sgs_nmos/3_5MHz/capture10.png]]
[[/images/sgs_nmos/3_5MHz/capture11.png]]
[[/images/sgs_nmos/3_5MHz/capture12.png]]
[[/images/sgs_nmos/3_5MHz/capture13.png]]
[[/images/sgs_nmos/3_5MHz/capture14.png]]
[[/images/sgs_nmos/3_5MHz/capture15.png]]

# NEC NMOS

[[/images/nec_nmos/cpu.jpg]]

[[/images/nec_nmos/3_5MHz/capture0.png]]
[[/images/nec_nmos/3_5MHz/capture1.png]]
[[/images/nec_nmos/3_5MHz/capture2.png]]
[[/images/nec_nmos/3_5MHz/capture3.png]]
[[/images/nec_nmos/3_5MHz/capture4.png]]
[[/images/nec_nmos/3_5MHz/capture5.png]]
[[/images/nec_nmos/3_5MHz/capture6.png]]
[[/images/nec_nmos/3_5MHz/capture7.png]]
[[/images/nec_nmos/3_5MHz/capture8.png]]
[[/images/nec_nmos/3_5MHz/capture9.png]]
[[/images/nec_nmos/3_5MHz/capture10.png]]
[[/images/nec_nmos/3_5MHz/capture11.png]]
[[/images/nec_nmos/3_5MHz/capture12.png]]
[[/images/nec_nmos/3_5MHz/capture13.png]]
[[/images/nec_nmos/3_5MHz/capture14.png]]
[[/images/nec_nmos/3_5MHz/capture15.png]]

# Zilog CMOS

[[/images/zilog_cmos/cpu.jpg]]

[[/images/zilog_cmos/3_5MHz/capture0.png]]
[[/images/zilog_cmos/3_5MHz/capture1.png]]
[[/images/zilog_cmos/3_5MHz/capture2.png]]
[[/images/zilog_cmos/3_5MHz/capture3.png]]
[[/images/zilog_cmos/3_5MHz/capture4.png]]
[[/images/zilog_cmos/3_5MHz/capture5.png]]
[[/images/zilog_cmos/3_5MHz/capture6.png]]
[[/images/zilog_cmos/3_5MHz/capture7.png]]
[[/images/zilog_cmos/3_5MHz/capture8.png]]
[[/images/zilog_cmos/3_5MHz/capture9.png]]
[[/images/zilog_cmos/3_5MHz/capture10.png]]
[[/images/zilog_cmos/3_5MHz/capture11.png]]
[[/images/zilog_cmos/3_5MHz/capture12.png]]
[[/images/zilog_cmos/3_5MHz/capture13.png]]
[[/images/zilog_cmos/3_5MHz/capture14.png]]
[[/images/zilog_cmos/3_5MHz/capture15.png]]

# ST CMOS

[[/images/st_cmos/cpu.jpg]]

[[/images/st_cmos/3_5MHz/capture0.png]]
[[/images/st_cmos/3_5MHz/capture1.png]]
[[/images/st_cmos/3_5MHz/capture2.png]]
[[/images/st_cmos/3_5MHz/capture3.png]]
[[/images/st_cmos/3_5MHz/capture4.png]]
[[/images/st_cmos/3_5MHz/capture5.png]]
[[/images/st_cmos/3_5MHz/capture6.png]]
[[/images/st_cmos/3_5MHz/capture7.png]]
[[/images/st_cmos/3_5MHz/capture8.png]]
[[/images/st_cmos/3_5MHz/capture9.png]]
[[/images/st_cmos/3_5MHz/capture10.png]]
[[/images/st_cmos/3_5MHz/capture11.png]]
[[/images/st_cmos/3_5MHz/capture12.png]]
[[/images/st_cmos/3_5MHz/capture13.png]]
[[/images/st_cmos/3_5MHz/capture14.png]]
[[/images/st_cmos/3_5MHz/capture15.png]]

# Test Program

The above tests were run on a 6MHz Acorn Z80 Second processor using the following program.
```
   10 MODE 4
   20 INPUT "CPU NAME ";CPU$
   30 INPUT "DATE CODE ";DATE$
   40 INPUT "CLOCK SPEED ";SPEED$
   50 FOR F=0 TO 1
   60   FOR INSTR=0 TO 3
   70     FOR CF=0 TO 1
   80       code%=&E000
   90       OSWRCH=&FFEE
  100       FOR I%=0 TO 2 STEP 2
  110         P%=code%
  120         [OPT I%
  130         .test
  140         \ SET Y/X FLAGS
  150         LD DE,&0000
  160         .loop
  170         PUSH DE
  180         PUSH DE
  190         POP AF
  200         NOP
  210         NOP
  220         POP AF
  230         ]
  240         IF INSTR=1 THEN [OPT I%:NOP:]
  250         IF INSTR=2 THEN [OPT I%:LD R,A:]
  260         IF INSTR=3 THEN [OPT I%:XOR &00:]
  270         IF CF=0 THEN [OPT I%:CCF:]
  280         IF CF=1 THEN [OPT I%:SCF:]
  290         [OPT I%
  300         \ SAVE FLAGS
  310         PUSH AF
  320         POP HL
  330         LD A,L
  340         ]
  350         IF F=1 THEN [OPT I%:RRCA:RRCA:]
  360         [OPT I%
  370         AND &08
  380         JR NZ skip
  390         LD A,25
  400         CALL OSWRCH
  410         LD A,71
  420         CALL OSWRCH
  430         LD L,D
  440         LD H,&00
  450         ADD HL,HL
  460         ADD HL,HL
  470         LD A,L
  480         CALL OSWRCH
  490         LD A,H
  500         CALL OSWRCH
  510         LD L,E
  520         LD H,&00
  530         ADD HL,HL
  540         ADD HL,HL
  550         LD A,L
  560         CALL OSWRCH
  570         LD A,H
  580         CALL OSWRCH
  590         .skip
  600         INC E
  610         JR NZ,loop
  620         INC D
  630         JR NZ,loop
  640         RET
  650         ]
  660         NEXT
  670       MODE 4
  680       MOVE 0,0
  690       MOVE 1023,0
  700       PLOT 85,0,1023
  710       PLOT 85,1023,1023
  720       VDU 23,1,0;0;0;0;
  730       MOVE 1100,250
  740       DRAW 1100,100
  750       DRAW 1250,100
  760       MOVE 1100,250:DRAW 1080,230
  770       MOVE 1100,250:DRAW 1120,230
  780       MOVE 1250,100:DRAW 1230,120
  790       MOVE 1250,100:DRAW 1230,80
  800       VDU 31,33,26,ASC"F"
  810       VDU 31,36,29,ASC"A"
  820       VDU 28,32,31,39,0,30
  830       PRINT "CPU:"'CPU$
  840       VDU 31,0,3
  850       PRINT "DATE:"'DATE$'
  860       PRINT "CLOCK:"'SPEED$'
  870       PRINT "TESTING:";
  880       IF INSTR=0 PRINT "POP AF"
  890       IF INSTR=1 PRINT "POP AF"'"NOP"
  900       IF INSTR=2 PRINT "POP AF"'"LD R,A"
  910       IF INSTR=3 PRINT "POP AF"'"XOR &00"
  920       IF CF=0 PRINT "CCF" ELSE PRINT "SCF"
  930       PRINT "PUSH AF"'
  940       PRINT "GRAPH:"'CHR$(ASC("X")+F);" FLAG"'
  950       PRINT "X AXIS:"'"A:00-FF"'
  960       PRINT "Y AXIS:"'"F:00-FF"'
  970       CALL test
  980       REM TAKE A SCREEN SHOT
  990       *MOTOR 1
 1000       T=TIME
 1010       REPEAT UNTIL TIME>T+20
 1020       *MOTOR 0
 1030       TIME=T
 1040       REPEAT UNTIL TIME>T+100
 1050       NEXT
 1060     NEXT
 1070   NEXT
```