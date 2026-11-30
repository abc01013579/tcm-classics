---
title: Ken Thompson's 1975 kernel allocator on V6
date: 2026-11-30
tags: CS
---

```c
win@DESKTOP-MEIH88T:~/simh-v6$ pdp11 v6.ini

PDP-11 simulator V3.8-1
Disabling XQ
@rkunix
mem = 1035
RESTRICTED RIGHTS

Use, duplication or disclosure is subject to
restrictions stated in Contract with Western
Electric Company, Inc.

login: root
# cat >/tmp/m.c
struct map
{
        char *m_size;
        char *m_addr;
};
malloc(mp, size)
struct map *mp;
{
        register int a;
        register struct map *bp;

        for (bp = mp; bp->m_size; bp++) {
                if (bp->m_size >= size) {
                        a = bp->m_addr;
                        bp->m_addr =+ size;
                        if ((bp->m_size =- size) == 0)
                                do {
                                        bp++;
                                        (bp-1)->m_addr = bp->m_addr;
                                } while ((bp-1)->m_size = bp->m_size);
                        return(a);
                }
        }
        return(0);
}
mfree(mp, size, aa)
struct map *mp;
{
        register struct map *bp;
        register int t;
        register int a;

        a = aa;
        for (bp = mp; bp->m_addr<=a && bp->m_size!=0; bp++);
        if (bp>mp && (bp-1)->m_addr+(bp-1)->m_size == a) {
                (bp-1)->m_size =+ size;
                if (a+size == bp->m_addr) {
                        (bp-1)->m_size =+ bp->m_size;
                        while (bp->m_size) {
                                bp++;
                                (bp-1)->m_addr = bp->m_addr;
                                (bp-1)->m_size = bp->m_size;
                        }
                }
        } else {
                if (a+size == bp->m_addr && bp->m_size) {
                        bp->m_addr =- size;
                        bp->m_size =+ size;
                } else if (size) do {
                        t = bp->m_addr;
                        bp->m_addr = a;
                        a = t;
                        t = bp->m_size;
                        bp->m_size = size;
                        bp++;
                } while (size = t);
        }
}# cc /tmp/m.c
Undefined:
_main
# struct map m[10];
No match
#
# pmap()
 not foundor
# , malloc(m, 6)); pmap();
syntax er       printf("malloc 9 = %d   ", malloc(m, 9)); pmap();
        printf("mfree 4 at 100  "); mfree(m, 4, 100); pmap();
        printf("mfree 6 at 104  "); mfree(m, 6, 104); pmap();
}ror
# syntax error
# syntax error
# syntax error
# cat >>/tmp/m.c
}cat: not found
# cat >>/tmp/m.c
struct map m[10];

pmap()
{
        register struct map *bp;

        for (bp = m; bp->m_size; bp++)
                printf("{%d,%d} ", bp->m_size, bp->m_addr);
        printf("\n");
}

main()
{
        m[0].m_size = 10; m[0].m_addr = 100;
        m[1].m_size = 5;  m[1].m_addr = 200;
        pmap();
        printf("malloc 4 = %d   ", malloc(m, 4)); pmap();
        printf("malloc 6 = %d   ", malloc(m, 6)); pmap();
        printf("malloc 9 = %d   ", malloc(m, 9)); pmap();
        printf("mfree 4 at 100  "); mfree(m, 4, 100); pmap();
        printf("mfree 6 at 104  "); mfree(m, 6, 104); pmap();
}# cc /tmp/m.c
# a.out
{10,100} {5,200}
malloc 4 = 100   {6,104} {5,200}
malloc 6 = 104   {5,200}
malloc 9 = 0   {5,200}
mfree 4 at 100  {4,100} {5,200}
mfree 6 at 104  {10,100} {5,200}
#
```

malloc.c worked on simh-v6
