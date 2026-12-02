---
title: Tracing main.c
date: 2026-12-02
tags: CS
---

V6's ken/main.c, run once at boot. Traced with *ka6 = 640, USIZE = 16, and 1000 blocks of 64 bytes.

```c
i = *ka6 + USIZE;
for(;;) {
	UISA->r[0] = i;
	if(fuibyte(0) < 0)
		break;
	clearseg(i);
	maxmem++;
	mfree(coremap, 1, i);
	i++;
}
```

CC:
Why does i start at 656, not 0?

shuiming:
skip the kernel and u area

CC:
The kernel doesn't know how much memory there is. Where does the probe stop, and what's maxmem?

shuiming:
1000, maxmem 344

CC:
mfree one block at a time, 656 to 999. What's coremap?

shuiming:
{344, 656}, one entry, merged

CC:
Finding the clock, same trick: fuiword(lks) == -1. Why not just *lks?

shuiming:
bus error trap, kernel panics; fuiword catches it, returns -1

CC:
Then process 0 is built by hand, and:

```c
if(newproc()) {
	expand(USIZE+1);
	estabur(0, 1, 0, 0);
	copyout(icode, 0, sizeof icode);
	return;
}
sched();
```

One if, two processes. Who goes where?

shuiming:
0 runs sched, 1 copies icode; return jumps to user address 0

CC:
icode's string starts with the word 0062457, little-endian. And br . at address 6?

shuiming:
/e; br . runs if exec fails

CC:

```
probe memory      coremap {344, 656}
probe clock       lks
process 0         by hand
newproc           0 -> sched(), the swapper, forever
                  1 -> exec("/etc/init"), everyone's ancestor
```

main is the only code in V6 that builds things directly. Everything after it is made from the two processes it creates.
