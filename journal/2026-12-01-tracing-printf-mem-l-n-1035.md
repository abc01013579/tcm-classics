---
title: Tracing printf("mem = %l\n", 1035)
date: 2026-12-01
tags: CS
---

The kernel's own printf, ken/prf.c. It prints the line you see at every V6 boot.

```c
printf(fmt,x1,x2,x3,x4,x5,x6,x7,x8,x9,xa,xb,xc)
char fmt[];
{
	register char *s;
	register *adx, c;

	adx = &x1;
loop:
	while((c = *fmt++) != '%') {
		if(c == '\0')
			return;
		putchar(c);
	}
	c = *fmt++;
	if(c == 'd' || c == 'l' || c == 'o')
		printn(*adx, c=='o'? 8: 10);
	if(c == 's') {
		s = *adx;
		while(c = *s++)
			putchar(c);
	}
	adx++;
	goto loop;
}
```

CC:
adx = &x1 points at the first argument, 1035. The while loop copies plain characters until it meets %. What gets printed?

shuiming:
' '

CC:
m, e, m, space, =, space. Then c = '%' stops the loop. Next, c = *fmt++. What is c, is the if true, what does printn get?

shuiming:
c = 'l', fmt → '\n', true, 1035, base 10

CC:

```c
printn(n, b)
{
	register a;

	if(a = ldiv(n, b))
		printn(a, b);
	putchar(lrem(n, b) + '0');
}
```

printn(1035): a = 103, so printn(103) first. Follow it down.

shuiming:
a=10, printn(10), printn(1) deepest, prints 1, 0, 3, 5

CC:

```
printn(1035)  a=103                    putchar('5')  4th
  printn(103)  a=10               putchar('3')       3rd
    printn(10)  a=1          putchar('0')            2nd
      printn(1)  a=0  →  putchar('1')                1st
```

Dividing finds the digits right to left. The recursion prints them left to right, no buffer needed. Then adx++ and goto loop. What happens?

shuiming:
'\n' printed, '\0' returns, x2 never read

CC:

```
mem = 1035
```

printf reads only as many arguments as the format asks for. Nothing checks they match.

shuiming:
he uses %, \n, '0' in the code, matching the printf() args

CC:
The format string is a tiny language, and printf is its interpreter. Each constant in the code is a word of that language:

```
'%'               an argument goes here
'd' 'l' 'o' 's'   what kind
'\0'              stop
'\n'              end the line (putchar adds '\r')
'0'               digit value → digit character
```

Characters are numbers: '%' = 37, '\n' = 10, '\0' = 0, '0' to '9' = 48 to 57. So c != '%' compares numbers, and 5 + '0' = 53 = '5'.
