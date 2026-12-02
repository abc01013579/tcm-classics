---
title: Tracing putchar('m')
date: 2026-12-01
tags: CS
---

The kernel's putchar, ken/prf.c. It doesn't touch data in memory. It talks to the console hardware, which sits at fixed addresses.

```c
putchar(c)
{
	register rc, s;

	rc = c;
	if(SW->integ == 0)
		return;
	while((KL->xsr&0200) == 0)
		;
	if(rc == 0)
		return;
	s = KL->xsr;
	KL->xsr = 0;
	KL->xbr = rc;
	if(rc == '\n') {
		putchar('\r');
		putchar(0177);
		putchar(0177);
	}
	putchar(0);
	KL->xsr = s;
}
```

```
KL = 0177560   console:   xsr at 177564 (status), xbr at 177566 (data)
SW = 0177570   front-panel switches
xsr bit 0200   ready: 1 = can take a character, 0 = still sending
```

CC:
SW->integ reads the switches. v6.ini sets deposit SR 1. What happens?

shuiming:
1, carry on, nothing printed at boot

CC:
Right: with the switches at 0, the kernel's printf is silent. Next, the wait loop. What does it do?

shuiming:
keeps looping, stops when ready bit is 1, 0.1 second

CC:
A tenth of a second is about 100,000 instructions spent asking "ready yet?". Then rc is not 0, xsr is saved and cleared, and the character is written to xbr. What happens?

shuiming:
no, sends 'm' to terminal, ready bit goes 0

CC:
Clearing xsr also turns off its interrupt-enable bit, so the terminal driver isn't disturbed. Then putchar calls itself with 0. Why, before restoring xsr?

shuiming:
waits until 'm' is sent, otherwise interrupt fires mid-send

CC:
putchar(0) means wait until the line is quiet, then send nothing.

```
SW = 1          carry on
wait ready      spin until the last char is out
xsr = 0         interrupts off
xbr = 'm'       'm' starts out
putchar(0)      spin until 'm' is out
xsr = s         interrupts back
```

For '\n' it also sends '\r' and two 0177 (DEL): nothing printed, just time for the teletype's print head to travel back to the left margin.
