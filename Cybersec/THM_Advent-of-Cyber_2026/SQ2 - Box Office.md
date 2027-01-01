# SQ2 - Box Office

we got a video to analyze today (I named it yeti.mp4)

I tried about 30 online tools claiming they can do video steganography to no avail (9MB video seems to destroy AI slop steganography lol)

so manually it is...

`binwalk -e yeti.mp4`

`cd _yeti.mp4.extracted` `strings *`

the following text was about 500-1000 lines from the bottom, and about 100k+ from the top:

```
?free
A video I leave for the fools who ascend,
but films become fangs when the first bytes you bend.
Strike the head from the reel, sixty-four runes overwrite,
and the elf beneath wakes to greet you tonight.
7f454c4602010100000000000000000002003e0001000000163ed60000000000de3d960000000000000000000000000000000000400038000100000000000000
;Ic:L
;Ic:L
;Ic:L
[Ic9L
;Ic9L
```

very nice!

this is very weird though [in cyberchef](https://gchq.github.io/CyberChef/#recipe=From_Hex('None')Detect_File_Type(true,true,true,true,true,true,true)&input=N2Y0NTRjNDYwMjAxMDEwMDAwMDAwMDAwMDAwMDAwMDAwMjAwM2UwMDAxMDAwMDAwMTYzZWQ2MDAwMDAwMDAwMGRlM2Q5NjAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDA0MDAwMzgwMDAxMDAwMDAwMDAwMDAwMDA)

seems like there is an ELF somehow (hah elf file for christmas - this is not a coincidence)


7f454c46 is the ELF magic number, representing the beginning of an ELF file

this means according to the poem, we will have to overwrite the first 64 bytes of the video file with the 64 characters (bytes) that we got in this hidden message.

`cp yeti.mp4 new.mp4` to make sure we dont lose the vid

we will use xxd to prep the bytes

`man xxd`

```
Use the combination -r -p to read plain hexadecimal dumps
```

`xxd -r -p bytes.txt > bytes`

now just to make sure before we continue...

`cat bytes`  
ELF>>��=�@8

`file bytes`  
bytes: ELF 64-bit LSB executable, x86-64, version 1 (SYSV)

dd to write the data

`man dd`

```
if=FILE
read from FILE instead of standard input

of=FILE
write to FILE instead of standard output

bs=BYTES
read and write up to BYTES bytes at a time (default: 512); overrides ibs and obs

CONV symbols:
...
notrunc
do not truncate the output file
...

```

on my first try with dd, I truncated the original file, but this one works:

`dd if=bytes of=new.mp4 bs=1 count=64 conv=notrunc`  
`file new.mp4`  
new.mp4: ELF 64-bit LSB executable, x86-64, version 1 (SYSV)

nicee

`ghidra`

pro-tip: I don't know if this is always the case, but at least for my kali, if ghidra freezes, you can just ps, look for java and kill java

```bash
ps                  
    PID TTY          TIME CMD
   3715 pts/2    00:00:05 zsh
  33444 pts/2    00:00:18 java
  34840 pts/2    00:00:00 ps
                                                                         kill 33444
```

but upon succesful import, we get this

```c
void processEntry entry(void)

{
  code *pcVar1;
  
  FUN_00d64168();
  syscall();
                    /* WARNING: Does not return */
  pcVar1 = (code *)invalidInstructionException();
  (*pcVar1)();
}
```

as this is my second time with ghidra, I asked deepseek and this means the binary is fighting back

this is "a classic anti-decompilation trick", so we have to escape it

```
the program has a ud2 instruction (invalid instruction) intentionally placed, and Ghidra, upon encountering it, assumes the program will crash, so it stops decompiling the subsequent code.

for the program itself, ud2 is equivalent to a nop (it is skipped over), but for Ghidra, it's a "dead end."
```


so in ghidra, (make sure to open debugger, not code viewer!!), this is how to get around this obfuscation (it is specifically made to discourage static analysis, so it will be a bit painful):

```
Open memory search: In Ghidra's menu bar, click Search -> Memory... .

Enter byte sequence: In the pop-up window, select Hex as the format, then enter 0f 0b.

then we should know which line the 0f 0b is on and right click on it -> patch instruction -> NOP 

after each patch, press d to re-disassemble

do this until there are no ud2 instructions left
```

as there are MANY ud2, this is not our path (I did spend about 45 minutes trying to do it this way though)

the much more convenient path is to actually run it, as these ud2 should not be a problem then (see the explanation, if this surprises you)

we are not x86-64 though, so we have to put it to attackbox

kali: `python3 -m http.server 9000`  
attackbox: `wget <kali_ip>:9000/yeti_elf`

I am genuinly surprised the transfer worked, as I had trouble with it earlier

running the elf there is a sokoban minigame, which I spent about 15 minutes trying to solve...

it is actually unsolvable, I just realised. we have to overwrite memory to make it look like we won (i am 99% sure this is the only way).

I tried static analysis again (on x86-64 attackbox), I tried dynamic analysis with gdb:

`pidof yeti_elf` and `sudo gdb -p <pid>` to attach to the process

then I tried dumping the memory, binary memory, stack memory, etc. but nothing gave me any progress.

The most cheeky solution is to just guess the flag, which was my final answer. 
