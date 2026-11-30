---
title: malloc.c works on Linux
date: 2026-11-30
tags: CS
---

```c
/*
 * ken/malloc.c (Lions 2500) ported to modern C for gcc on Linux.
 * Changes from V6:
 *   =+ =-          -> += -=  (gcc reads =+ as = +, silently wrong)
 *   char * fields  -> unsigned short  (V6 used char * as a 16-bit unsigned)
 *   malloc         -> v6malloc  (a malloc() here would replace libc's,
 *                               and printf calls malloc)
 *   K&R parameter lists and implicit int -> ANSI prototypes
 */
#include <stdio.h>

struct map
{
	unsigned short m_size;
	unsigned short m_addr;
};

/*
 * Allocate size units from the given
 * map. Return the base of the allocated
 * space.
 * Algorithm is first fit.
 */
int v6malloc(struct map *mp, int size)
{
	register int a;
	register struct map *bp;

	for (bp = mp; bp->m_size; bp++) {
		if (bp->m_size >= size) {
			a = bp->m_addr;
			bp->m_addr += size;
			if ((bp->m_size -= size) == 0)
				do {
					bp++;
					(bp-1)->m_addr = bp->m_addr;
				} while (((bp-1)->m_size = bp->m_size));
			return(a);
		}
	}
	return(0);
}

/*
 * Free the previously allocated space aa
 * of size units into the specified map.
 * Sort aa into map and combine on
 * one or both ends if possible.
 */
void mfree(struct map *mp, int size, int aa)
{
	register struct map *bp;
	register int t;
	register int a;

	a = aa;
	for (bp = mp; bp->m_addr<=a && bp->m_size!=0; bp++);
	if (bp>mp && (bp-1)->m_addr+(bp-1)->m_size == a) {
		(bp-1)->m_size += size;
		if (a+size == bp->m_addr) {
			(bp-1)->m_size += bp->m_size;
			while (bp->m_size) {
				bp++;
				(bp-1)->m_addr = bp->m_addr;
				(bp-1)->m_size = bp->m_size;
			}
		}
	} else {
		if (a+size == bp->m_addr && bp->m_size) {
			bp->m_addr -= size;
			bp->m_size += size;
		} else if (size) do {
			t = bp->m_addr;
			bp->m_addr = a;
			a = t;
			t = bp->m_size;
			bp->m_size = size;
			bp++;
		} while ((size = t));
	}
}

struct map m[10];

void pmap(void)
{
	register struct map *bp;

	for (bp = m; bp->m_size; bp++)
		printf("{%d,%d} ", bp->m_size, bp->m_addr);
	printf("\n");
}

int main(void)
{
	m[0].m_size = 10; m[0].m_addr = 100;
	m[1].m_size = 5;  m[1].m_addr = 200;
	pmap();
	printf("malloc 4 = %d   ", v6malloc(m, 4)); pmap();
	printf("malloc 6 = %d   ", v6malloc(m, 6)); pmap();
	printf("malloc 9 = %d   ", v6malloc(m, 9)); pmap();
	printf("mfree 4 at 100  "); mfree(m, 4, 100); pmap();
	printf("mfree 6 at 104  "); mfree(m, 6, 104); pmap();
	return 0;
}

win@DESKTOP-MEIH88T:~/simh-v6$ cd
win@DESKTOP-MEIH88T:~$ cd webdev-projects
win@DESKTOP-MEIH88T:~/webdev-projects$ gcc -o m c-c.c && ./m
{10,100} {5,200}
malloc 4 = 100   {6,104} {5,200}
malloc 6 = 104   {5,200}
malloc 9 = 0   {5,200}
mfree 4 at 100  {4,100} {5,200}
mfree 6 at 104  {10,100} {5,200}
```
