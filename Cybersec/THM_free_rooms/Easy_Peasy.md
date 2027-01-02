
I will just include used tools and techniques here.

we used `rustcan -a target` and gave it's output to an `nmap -sC -sV -p <ports> target` scan.

we found 2 web servers (port 80 and port 65524) and an SSH service on a non-standard port.

we used `dirbuster` with 500 threads (that's a lot), with the wordlist `directory-list-2.3-medium.txt` and found /hidden and /hidden/whatever/ directories


then there were multiple weird encoding/encryption/hash challenges

we used mainly [dcode.fr - cipher identifier](https://www.dcode.fr/cipher-identifier) to identify ciphers and encodings (good for identifying which base-XX the text was in)

of course, we also used [CyberChef](https://gchq.github.io/CyberChef/) to actually decode and encode stuff (base64, base62, ROT13 bruteforce, ...)

we then used [hashes.com](https://hashes.com/en/decrypt/hash) to crack 1 hash (then they wanted money) and then used AI chatbots to identify the other hashes (we had a hash that looked like SHA256, but it was some weird "GOST (GOST R 34.11-94)" hash format)

note: [crackstation](https://crackstation.net/) had trouble identifying any hashes (it was useless)

that's also how we got a password for a steganography extraction (`steghide extract -sf <file>`)

we extracted SSH creds, so we got user flag

there was a super vulnerable cron job, that just ran a script as root, and the script was writable by us, so we just added a reverse shell to it (bash -i shell to our attacker_ip) and got root flag.

pretty fun CTF
