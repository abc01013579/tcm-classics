---
title: Tracing panic("out of swap space")
date: 2026-12-01
tags: CS
---

The kernel's panic, ken/prf.c. Five lines, called when the kernel can't go on.

```c
panic(s)
char *s;
{
	panicstr = s;
	update();
	printf("panic: %s\n", s);
	for(;;)
		idle();
}
```

A real one, from xswap in ken/text.c, which swaps a process out to disk:

```c
a = malloc(swapmap, (rp->p_size+7)/8);
if(a == NULL)
	panic("out of swap space");
```

CC:
malloc(swapmap, …) returned 0 while memory is full. Why panic?

shuiming:
no free swap blocks, nowhere to go, no caller to return to

CC:
First line: panicstr = s, a global. printf prints the same message right after. Why save it?

shuiming:
switches at 0, examine panicstr in memory

CC:
Next, update(), the kernel's sync: super blocks, inodes, then bflush. Why first?

shuiming:
delayed writes, save them first, file system corrupted

CC:
Then printf("panic: %s\n", s), the %s branch:

```c
if(c == 's') {
	s = *adx;
	while(c = *s++)
		putchar(c);
}
```

shuiming:
a pointer, stops at '\0', panic: out of swap space

CC:
Last, for(;;) idle(). idle lowers the priority and runs wait, not halt. update started its disk writes without waiting for them. Why idle?

shuiming:
writes lost, lets disk interrupts in, waits for writes to finish

CC:

```
panicstr = s      the reason survives a silent console
update()          memory saved to disk
printf            the operator is told
for(;;) idle()    update's writes get to finish
```

Each line limits the damage once the kernel has decided to stop.
