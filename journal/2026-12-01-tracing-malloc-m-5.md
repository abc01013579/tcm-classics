---
title: Tracing malloc(m, 5)
date: 2026-12-01
tags: CS
---

```
m[0]  {3,100}
m[1]  {5,200}
m[2]  {8,300}
m[3]  {0, - }    terminator
```

CC:
bp starts at m[0]. Is 3 >= 5?

shuiming:
false, so bp++ moves to m[1]

CC:
5 >= 5 is true. Then:

```c
a = bp->m_addr;
bp->m_addr =+ size;
if ((bp->m_size =- size) == 0)
```

What are a, m_addr, m_size?

shuiming:
a = 200, m_addr = 205, m_size = 0, true

CC:
m[1] is now {0,205}, a second terminator that would hide m[2]. So the delete loop shifts everything down:

```c
do {
    bp++;
    (bp-1)->m_addr = bp->m_addr;
} while ((bp-1)->m_size = bp->m_size);
```

First pass: m[2] copied into m[1], the test sees 8, go again. Second pass?

shuiming:
bp → m[3], m[2] gets {0}, test 0, stop

CC:
return 200.

```
before            after
m[0]  {3,100}     m[0]  {3,100}
m[1]  {5,200}     m[1]  {8,300}
m[2]  {8,300}     m[2]  {0, - }
m[3]  {0, - }     m[3]  {0, - }
```

shuiming:
this makes better sense.
