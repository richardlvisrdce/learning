# SQ5 - Silent Night

we get admin creds and this:

🎯Your Objective
 - Find the program on Clara's laptop that does not belong.
 - Find the server her laptop contacted that night.
 - Put the pieces together, free the town, and claim your provision.

Your artifacts are stored in this folder:  
C:\Users\Administrator\Desktop\artifacts
 -  memory.mem (5.2 GB)
 - capture.pcapng (16 MB)

so we connect

`xfreerdp /v:aoc /u:Administrator /p:'SilentNightP4ssw0rd' /dynamic-resolution /drive:tools,/home/richardlvisrdce/shared`

and immediately take both the files back to kali

I also reinstalled volatility3 (memory forensics fw)

We will first try and figure out which app "doesn't belong"

windows is such bloatware that I almost deleted "Microsoft Defender Antimalware Service", as it was taking over 70% CPU for a lot of time

well, I inspected task manager and resource usage thoroughly and found nothing, so let's get back to kali and vol3

syntax: `vol -f <file> <plugin>`

we start with `vol -f memory.mem windows.pslist`

again, oddly quiet

I also ran this plugin: `windows.dumpfiles.DumpFiles`, which was a big mistake, as I now have over 200 random extracted files in my folder

we'll focus on processes and running apps though

goldmine: `windows.cmdline.CmdLine` lists full path and parameters of each process

We will look for mainly for programs/processes that:
 - are not ran by SYSTEM or Admin
 - their path is unusual (eg. not in "C:\Windows\system32" or "C:\Program Files\windows-something\")
 - emit malicious patterns (eg. high network usage, many instances, ...)


interesting, this is not malicious, but we will keep an eye on clara.frost

```
6000    OneDrive.exe    "C:\Users\clara.frost\AppData\Local\Microsoft\OneDrive\OneDrive.exe" /background
```

in fact let's check her out right now (context of 3 lines)

`vol -f memory.mem windows.cmdline.CmdLine | grep -C 3 "clara.frost"`

clara runs OneDrive, FTK imager but also something very suspicious:

```
8844    DepotView.exe   "C:\Users\clara.frost\AppData\Local\CypherCreek\DepotView\DepotView.exe"
```

we got our weird app, it has PID 8844

which DLL was loaded?: `vol -f memory.mem windows.dlllist --pid 8844`

**Proces:** `DepotView.exe` (PID: `8844`) | **LoadTime:** `2026-11-25 14:15:19 UTC` | **File output:** `Disabled`

| Name | Base | Size | LoadCount | Path |
| --- | --- | --- | --- | --- |
| DepotView.exe | 0x7ff63fd20000 | 0x7000 | -1 | `"C:\Users\clara.frost\AppData\Local\CypherCreek\DepotView\DepotView.exe` |
| ntdll.dll | 0x7fff20490000 | 0x1f8000 | -1 | `System32\ntdll.dll` |
| KERNEL32.DLL | 0x7fff1f270000 | 0xbd000 | -1 | `System32\KERNEL32.DLL` |
| KERNELBASE.dll | 0x7fff1dd50000 | 0x2ce000 | -1 | `System32\KERNELBASE.dll` |
| apphelp.dll | 0x7fff1b400000 | 0x90000 | -1 | `System32\apphelp.dll` |
| **VERSION.dll** | 0x7fff00690000 | 0x7000 | 6 | `"C:\Users\clara.frost\AppData\Local\CypherCreek\DepotView\VERSION.dll` |
| version.dll | 0x7fff17310000 | 0xa000 | 6 | `System32\version.dll` |
| msvcrt.dll | 0x7fff1ed60000 | 0x9e000 | 6 | `System32\msvcrt.dll` |

one dll stands out...

"C:\Users\clara.frost\AppData\Local\CypherCreek\DepotView\VERSION.dll"

because there is also "C:\Windows\system32\version.dll", the suspicious DLL hints towards DLL side-loading


as I never worked with volatility, I filtered for other interesting things to do right now. But in the most dumb way possible...

`vol -h | grep -C 1 windows | grep -C 1 process`

we get these topics:
 - env variables
 - open handles (the output seemed unusual, but a quick search told me it was standard stuff)
 - malware finder (not very useful for us though)
 - suspicious userland threads (found none)

we will first extract the DLL to look at it more closely though

`vol -f memory.mem windows.dlllist.DllList --pid 8844 --name "VERSION.dll" --dump`

cause we get a .dmp, we have to run strings -el on it...

`strings -el pid.8844.VERSION.dll.0x17b34097a00.0x7fff00690000.dmp`
```
\version.dll
\StringFileInfo\040904b0\DepotToken
```

token? yes please

let's import the dump to ghidra and analyse it (hopefully PE headers pose no trouble)

very very interesting...

```C
BOOL __stdcall VerQueryValueW(LPCVOID pBlock,LPCWSTR lpSubBlock,LPVOID *lplpBuffer,PUINT puLen)
{
  int iVar1;
  BOOL BVar2;
  DWORD DVar3;
  ulonglong uVar4;
  byte local_70 [64];
  
                    /* 0x1140  3  VerQueryValueW */
  if (DAT_7fff00693030 == 0) {
    FUN_7fff00691000();
  }
  iVar1 = lstrcmpiW(lpSubBlock,L"\\StringFileInfo\\040904b0\\DepotToken");
  if (iVar1 != 0) {
                    /* WARNING: Could not recover jumptable at 0x7fff0069119c. Too many branches */
                    /* WARNING: Treating indirect jump as call */
    BVar2 = (*_DAT_7fff00693018)(pBlock,lpSubBlock,lplpBuffer,puLen);
    return BVar2;
  }
  DVar3 = GetEnvironmentVariableA("DEPOT_SESSION",(LPSTR)local_70,0x40);
  BVar2 = 0;
  if (DVar3 - 1 < 0x3f) {
    uVar4 = 0;
    do {
      (&DAT_7fff00693000)[uVar4] =
           local_70[(int)((longlong)
                          ((ulonglong)(uint)((int)uVar4 >> 0x1f) << 0x20 | uVar4 & 0xffffffff) %
                         (longlong)(int)DVar3)] ^ (&DAT_7fff006920b0)[uVar4];
      uVar4 = uVar4 + 1;
    } while (uVar4 != 0x17);
    DAT_7fff00693017 = 0;
    BVar2 = 1;
    *lplpBuffer = &DAT_7fff00693000;
    *puLen = 0x17;
  }
  return BVar2;
```

jackpot!

we should find DEPOT_SESSION when looking for environment variables later (A = ANSI format):
>DVar3 = GetEnvironmentVariableA("DEPOT_SESSION",(LPSTR)local_70,0x40);

Also, the code has a do-while,which runs exactly 23 times

local_70[... % DVar3] takes a byte from DEPOT_SESSION cyclically (if env is shorter than 23, it just repeats)

>(&DAT_7fff00693000)[uVar4] = local_70[...] ^ (&DAT_7fff006920b0)[uVar4];

DAT_7fff006920b0 is adress of the input table  
DAT_7fff00693000 is the output buffer

basically `out_buffer[uVar4]  =  env[uVar4 % len]  XOR  input_table[uVar4]`

so, what I wanted to say it that we would like to access the input table

btw...

`vol -f memory.mem windows.envars --pid 8844`

>DEPOT_SESSION   CC7F-4E2A-91D3

now we will use python to read 23 bytes (the full input table) from offset 0x20b0 (as seen in DAT_7fff006920b0)

```python
from pathlib import Path
b = Path("pid.8844.VERSION.dll.0x17b34097a00.0x7fff00690000.dmp").read_bytes()
tab = b[0x20B0:0x20B0+23]
print("hex:", tab.hex(" "))
print("len:", len(tab))
```

hex: 17 0b 7a 3d 79 5c 76 6d 0f 1c 5e 59 30 6c 0b 03 44 19 6a 04 2b 01 1e  
len: 23

now we need to do the XOR magic the code did

remember the DEPOT_SESSION is going to be read cyclically, so we have to make it 23 characters long - that means the first 9 chars are repeated

>DEPOT_SESSION   "CC7F-4E2A-91D3" + "CC7F-4E2A"

it is just XOR with a hex key, lol... [cyberchef](https://gchq.github.io/CyberChef/#recipe=XOR(%7B'option':'Hex','string':'17%200b%207a%203d%2079%205c%2076%206d%200f%201c%205e%2059%2030%206c%200b%2003%2044%2019%206a%2004%202b%2001%201e%20'%7D,'Standard',false)&input=Q0M3Ri00RTJBLTkxRDNDQzdGLTRFMkE)

so we get the first part of the fLaG: THM{Th3_N1ght_

🎯Your Objective
 - <strike>Find the program on Clara's laptop that does not belong.</strike>
 - Find the server her laptop contacted that night.
 - Put the pieces together, free the town, and claim your provision.

ok, now wireshark

`wireshark capture.pcapng`


from IPv4 statistics, there is a slim list of IPs to check out

| IP 	     | count | rate (ms) | percent | Burst rate   | Burst start
|-----------|-------|----------|---------|--------------|------------
| **10.0.0.15**  | 16438 | 0.1543  | **99.99%**  | 10.4600 | 75.312
| **23.220.206.29** | 5338  | 0.0501  | **32.47%**  | 7.7600  | 47.925
| **23.220.206.24**| 4506  | 0.0423  | **27.41%**  | 7.1900  | 46.430
| 208.80.154.224 | 1070  | 0.0100  | 6.51%   | 4.7400  | 64.119
| 64.239.109.193 | 1066  | 0.0100  | 6.48%   | 10.4600 | 75.312
| 142.251.157.4 | 996   | 0.0094  | 6.06%   | 8.2400  | 110.515

I also found the IP 192.168.1.141 there at the end, which means internal/LAN adress, and it is the only one...

🎯Your Objective
 - <strike>Find the program on Clara's laptop that does not belong.</strike>
 - <strike>Find the server her laptop contacted that night.</strike>
 - Put the pieces together, free the town, and claim your provision.

In packet 14240, the "Server Hello, Certificate, Server Hello Done" packet from this internal IP to 10.0.0.15 (the largest traffic contributor), we find modulus and pub exponent of the RSA key
 
```
RSA Public Key
    modulus: 0x00d01de98c727c5d457e5d7679dfcf1c5949253441ce00d5231da34c0684166058fea001...
    publicExponent: 65537
```

full modulus:
```
00d01de98c727c5d457e5d7679dfcf1c5949253441ce00d5231da34c0684166058fea001d1308c059ff15d3947007c54fe08692f4e375c1d6d257ffd340559f1ec0a903e19327dcd0dd861d424cf0a9d064206276d83271dce55d08cd22c53f97a4623522f7e13abf9e1d8710cc270c02fbbe7a6a490e67bf27b6651e95580ad07
```

we can use Fermat factorization

```python
from math import isqrt

n = int("d01de98c727c5d457e5d7679dfcf1c5949253441ce00d5231da34c0684166058fea001d1308c059ff15d3947007c54fe08692f4e375c1d6d257ffd340559f1ec0a903e19327dcd0dd861d424cf0a9d064206276d83271dce55d08cd22c53f97a4623522f7e13abf9e1d8710cc270c02fbbe7a6a490e67bf27b6651e95580ad07", 16)
e = 65537
a = isqrt(n) + 1
while True:
    b2 = a * a - n
    b = isqrt(b2)
    if b * b == b2:
        p, q = a - b, a + b
        break
    a += 1

assert p * q == n, "p*q != n!"        
print(f"p = {p}")
print(f"q = {q}")
```

I then used deepseek to compute the key

now we go to wireshark and use it

Edit → Preferences → Protocols → TLS

RSA keys list -> Edit -> add new key

IP: 192.168.1.141

Port: 443

Protocol: http

Key File: <path to key file>

now we save and see a decrypted http GET request to /manifest/latest

{"depot": "Cypher Creek Supply Depot", "manifest": "2.3", "cipher": "rc4", "key": "depot token", "encoding": "hex", "sealed": "dc1d91063867819b6ed4940a6eba2ded[REDACTED, sorry]"}

RC4 is not plaintext though :/

[cyberchef](https://gchq.github.io/CyberChef/#recipe=From_Hex('Auto')RC4(%7B'option':'Latin1','string':'THM%7BTh3_N1ght_H@s_G0n3_'%7D,'Latin1','Latin1')&input=ZGMxZDkxMDYzODY3ODE5YjZlZDQ5NDBhNmViYTJkZWQ)

note: final 8 characters of the flag were redacted

🎯Your Objective
 - <strike>Find the program on Clara's laptop that does not belong.</strike>
 - <strike>Find the server her laptop contacted that night.</strike>
 - <strike>Put the pieces together, free the town, and claim your provision.</strike>

Oh my god, this was insanely hard

