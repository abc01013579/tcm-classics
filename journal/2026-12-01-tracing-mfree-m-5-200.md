---
title: Tracing mfree(m, 5, 200)
date: 2026-12-01
tags: CS
---

Giving back the 200 that malloc(m, 5) returned.

```
m[0]  {3,100}
m[1]  {8,300}
m[2]  {0, - }    terminator
m[3]  {0, - }
```

CC:
Find the spot. The loop only moves bp:

```c
for (bp = mp; bp->m_addr<=a && bp->m_size!=0; bp++);
```

m[0]: 100 <= 200, go on. m[1]: 300 <= 200?

shuiming:
false, stop. bp-1 = m[0], bp = m[1]

CC:
Does it touch the block below?

```c
if (bp>mp && (bp-1)->m_addr+(bp-1)->m_size == a)
```

shuiming:
true, 103 ≠ 200, false, goes to else

CC:
Does it touch the block above?

```c
if (a+size == bp->m_addr && bp->m_size)
```

shuiming:
205 ≠ 300, false, goes to the insert loop

CC:
The carry loop. a and size are your hands: put down what you hold, pick up what was there, move on.

```c
do {
    t = bp->m_addr;
    bp->m_addr = a;
    a = t;
    t = bp->m_size;
    bp->m_size = size;
    bp++;
} while (size = t);
```

First pass: m[1] gets {5,200}, holding {8,300}, the test sees 8, go again. Second pass?

shuiming:
m[2] gets {8,300}, holding {0}, stop

CC:
The map is back to where it was before malloc(m, 5).

```
before            after
m[0]  {3,100}     m[0]  {3,100}
m[1]  {8,300}     m[1]  {5,200}
m[2]  {0, - }     m[2]  {8,300}
m[3]  {0, - }     m[3]  {0, - }
```

malloc took it out and shifted down. mfree put it back and shifted up.
