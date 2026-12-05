# Level 13

## Check what is available at level launch
```bash
ls -la
# you will see a level13 prog

./level13
level13@SnowCrash:~$ ./level13 
UID 2013 started us but we we expect 4242
```
Nothing helpful so we decided to recover the program through the scp command and decompile it.  

## Looking at the program code
When decompiling and looking at the program code we can see this part
```c
    if (getuid() == 0x1092) {
        // 0x80485cb
        return printf("your token is %s\n", (char *)ft_des("boe]!ai0FB@.:|L6l@A?>qJ}I"));
    }
```
What's inside `ft_des` is the encrypted token. You can try to code something to decode it but we decided to use a faster and easier version.

## Resolving level
We decided to run the `getflag` program through gdb.  
You can recover the exact code through gdb logs.
```bash
(gdb) set logging file /tmp/gdb.txt
(gdb) set logging on
Copying output to /tmp/gdb.txt.
(gdb) disassemble main
[...]
(gdb) set logging off
```
You can use the scp command to transfer the log file for an easier read.  
If you check where the flag is you can see
```bash
cat /etc/passwd
[...]
flag13:x:3013:3013::/home/flag/flag13:/bin/bash
```
`3013` in hexadecimal is `BC5`, you can search for it in the gdb.txt
```
0x08048bab <+613>:	cmp    $0xbc5,%eax
0x08048bb0 <+618>:	je     0x8048dc4 <main+1150>
```
Go to the address and you will see
```
0x08048dc4 <+1150>:	mov    0x804b060,%eax
```

gdb allows to set a breakpoint at any point in our code. You can set a breakpoint before the call to `ptrace`, function that checks your rights.  
```bash
(gdb) break *0x0804894a
Breakpoint 1 at 0x804894a
(gdb) info breakpoints 
Num     Type           Disp Enb Address    What
1       breakpoint     keep y   0x0804894a <main+4>
```
You can then start the program and jump at the address indicated for `BC5`
```bash
(gdb) run
Starting program: /bin/getflag 

Breakpoint 1, 0x0804894a in main ()
(gdb) jump *0x08048dc4
Continuing at 0x08048dc4.
```
The program will crash but you will still see the password for accessing the next level.
```bash
Program received signal SIGSEGV, Segmentation fault.
0x0804b060 in stdout@@GLIBC_2.0 ()
(gdb) jump *0x08048dc4
Continuing at 0x8048dc4.
2A31L79asukciNyi8uppkEuSx
*** stack smashing detected ***: /bin/getflag terminated
```
You can use the `su level14` and enter the password to access the next level.
