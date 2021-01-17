**Input**|**Signal**|**Input**
:-----:|:-----:|:-----:|
0|D0|PB0
1|D1|PB1
2|D2|PB2
3|D3|PB3
4|D4|PB4
5|D5|PB5
6|D6|PB6
7|D7|PB7
8|/M1|PD0
9|/RD|PD1
10|/WR|PD2
11|/MREQ|PD3
12|/IORQ|PD4
13|/WAIT|PD5
14|/RST|PD6
15|(CLK)|PD7

There are command-line options to change these, but above are the recommended defaults, this makes exchanging files easier.

(WAIT is only really needed to get accurate cycle counts)

If you are using synchronous capture mode, use the rising edge of CLK to take a sample, and include the --phi= argument (with no number) on the decoder command line.

If you are using asynchronous capture mode, this needs to be at least 5x the system clock rate, ideally 10x. In this case, connect CLK to Logic Analyzer Bit 15.