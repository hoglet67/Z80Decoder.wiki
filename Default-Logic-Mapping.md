**Input**|**Signal**
:-----:|:-----:
0|D0
1|D1
2|D2
3|D3
4|D4
5|D5
6|D6
7|D7
8|/M1
9|/RD
10|/WR
11|/MREQ
12|/IORQ
13|/WAIT
14|/RST
15|(CLK)

There are command-line options to change these, but above are the recommended defaults, this makes exchanging files easier.

(WAIT is only really needed to get accurate cycle counts)

If you are using synchronous capture mode, use the rising edge of CLK to take a sample, and include the --phi= argument (with no number) on the decoder command line.

If you are using asynchronous capture mode, this needs to be at least 5x the system clock rate, ideally 10x. In this case, connect CLK to Logic Analyzer Bit 15.