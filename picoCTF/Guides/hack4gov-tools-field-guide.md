# HackForGov 2026 — Offline Tools Field Guide (Team `cyberf4lcons`)

> **100% Offline Command Reference** for Mik's verified Kali Linux toolset (19 tools). Every command below is structured for fast, zero-AI execution during the 7-hour NCR Qualifying Round.

## Quick Index
- **Forensics & File Triage:** [`exiftool`](#1-exiftool) · [`binwalk`](#2-binwalk) · [`foremost`](#3-foremost) · [`vol`](#4-vol-volatility-3) · [`pdftotext`](#18-pdftotext)
- **Network & PCAP:** [`tshark`](#5-tshark) · [`wireshark`](#6-wireshark) · [`nmap`](#7-nmap)
- **Web & Data:** [`ffuf`](#8-ffuf) · [`jq`](#17-jq) · [`searchsploit`](#19-searchsploit)
- **Crypto & Cracking:** [`openssl`](#9-openssl) · [`hashcat`](#10-hashcat) · [`john`](#11-john)
- **Reverse Engineering:** [`jadx-gui`](#12-jadx-gui) · [`ghidra`](#13-ghidra) · [`gdb`](#14-gdb) · [`ltrace`](#15-ltrace) · [`upx`](#16-upx)

---

## 1. `exiftool`
**Purpose:** Extract metadata (authors, comments, GPS coordinates, timestamps, embedded thumbnails) from images, PDFs, audio, and Office files.

```bash
# Full dump: -a (duplicates), -u (unknown tags), -g1 (group by category)
exiftool -a -u -g1 suspect.jpg

# Instant Google Maps decimal GPS coordinates + true capture date
exiftool -c "%.6f" -GPSPosition -GPSAltitude -DateTimeOriginal photo.jpg

# Extract hidden uncropped original thumbnail from a cropped JPEG
exiftool -b -ThumbnailImage photo.jpg > thumb.jpg

# Search all metadata across every file in a folder
exiftool -r . | grep -iE "h4g|hfg|dict|flag|author|comment"
```
- **CTF Tip:** Always check `Comment`, `XPComment`, `UserComment`, `Author`, `Creator`, and `LastModifiedBy`. Don't confuse `FileModifyDate` (when *you* downloaded it) with `DateTimeOriginal` / `CreateDate`.

---

## 2. `binwalk`
**Purpose:** Scan any binary, image, or firmware file for hidden embedded files (ZIPs inside PNGs, appended archives, filesystems) and carve them out.

```bash
# Scan only (see offsets and embedded file types)
binwalk image.png

# Auto-extract all detected embedded files into _image.png.extracted/
binwalk -e image.png

# Recursive extraction (nested archives inside archives)
binwalk -eM image.png

# Force-extract everything even if signatures are weird
binwalk --dd='.*' suspect.bin
```
- **CTF Tip:** Run `binwalk` whenever an image or binary looks unusually large for what it shows.

---

## 3. `foremost`
**Purpose:** Header/footer file carver—recovers embedded or deleted files (PNG, JPG, PDF, ZIP, DOC) from raw dumps, disk images, or corrupted files when `binwalk` misses.

```bash
# Carve all supported file types into ./carved/
foremost -i suspect.bin -o carved/

# Carve specific file types only (faster on big dumps)
foremost -t png,jpg,zip,pdf -i disk.img -o carved/

# Verbose mode
foremost -v -i suspect.bin -o carved/
```
- **CTF Tip:** Always check `carved/audit.txt` for a summary of everything recovered and their exact byte offsets.

---

## 4. `vol` (Volatility 3)
**Purpose:** Analyze RAM memory dumps (`.raw`, `.vmem`, `.dmp`) to uncover running processes, command lines, network connections, clipboard/files, and password hashes.

```bash
# 1. Identify OS & kernel details first
vol -f mem.raw windows.info

# 2. List processes (look for cmd.exe, powershell.exe, notepad.exe, python.exe, malware)
vol -f mem.raw windows.pslist
vol -f mem.raw windows.pstree

# 3. Inspect exact command-line arguments passed to processes
vol -f mem.raw windows.cmdline

# 4. Check active/closed network connections (C2 IPs, exfil ports)
vol -f mem.raw windows.netscan

# 5. Find files cached in memory (flags, scripts, zips on Desktop/Downloads)
vol -f mem.raw windows.filescan | grep -iE "flag|secret|desktop|downloads|\.txt|\.zip"

# 6. Dump a specific file from memory using its physical offset (from filescan)
vol -f mem.raw -o ./dumped/ windows.dumpfiles --physaddr 0x12345678

# 7. Dump SAM/NTDS password hashes or check environment variables
vol -f mem.raw windows.hashdump
vol -f mem.raw windows.envars
```
- **CTF Tip:** If `windows.filescan` is huge, save it once (`vol -f mem.raw windows.filescan > filescan.txt`) and `grep` the text file instead of re-running Volatility!

---

## 5. `tshark`
**Purpose:** Command-line Wireshark—extract fields, streams, and sneaky exfiltration (DNS, ICMP, USB, HTTP) cleanly without manual transcription typos.

```bash
# Quick protocol summary (same as Wireshark Protocol Hierarchy)
tshark -r cap.pcapng -q -z io,phs

# Search all packet text for flag prefixes
tshark -r cap.pcapng -Y 'frame matches "(?i)h4g|hfg|dict|flag"'

# Follow a specific TCP stream (stream 0, 1, 2...) in ASCII
tshark -r cap.pcapng -q -z follow,tcp,ascii,0

# DNS Exfiltration: outgoing queries only -> first subdomain -> dedup -> decode
tshark -r cap.pcapng -Y "dns.flags.response == 0 && ip.dst == 1.2.3.4" -T fields -e dns.qry.name | cut -d'.' -f1 | uniq | tr -d '\n' | base64 -d

# ICMP Ping Exfiltration: dump hex payload from Echo Requests
tshark -r cap.pcapng -Y "icmp.type == 8" -T fields -e data.data | tr -d '\n' | xxd -r -p

# HTTP POST credentials / form submissions
tshark -r cap.pcapng -Y "http.request.method == POST" -T fields -e http.file_data

# USB HID Keyboard/Mouse capture payloads
tshark -r cap.pcapng -Y "usb.capdata || usbhid.data" -T fields -e usb.capdata -e usbhid.data

# Export all HTTP objects to a folder from CLI
tshark -r cap.pcapng --export-objects http,./http_out/
```

---

## 6. `wireshark`
**Purpose:** Visual packet analyzer—best for initial PCAP recon, spotting anomalies, following streams, and exporting transferred files.

**Fast 60-Second GUI Triage Order:**
1. **Statistics -> Protocol Hierarchy:** See immediately what protocols exist (HTTP, DNS, FTP, ICMP, SMB, USB).
2. **Statistics -> Conversations:** Spot which two IPs exchanged the most bytes or unusual traffic.
3. **Display Filter Bar (top):**
   - `frame matches "(?i)h4g|hfg|dict|flag|pass"` — instant keyword search
   - `http.request.method == "POST"` — login credentials & uploads
   - `ftp || ftp-data || telnet || smtp` — cleartext passwords & file transfers
   - `dns.flags.response == 0` — outgoing DNS queries only
4. **Right-click packet -> Follow -> TCP Stream / HTTP Stream / UDP Stream** — read full conversations.
5. **File -> Export Objects -> HTTP / SMB / TFTP / IMF** — save transferred images, ZIPs, or documents.

---

## 7. `nmap`
**Purpose:** Active port scanning, service/version fingerprinting, and NSE vulnerability checks *(use strictly on authorized in-scope competition IPs only!)*.

```bash
# Fast initial scan: default scripts (-sC), version detection (-sV), skip ping (-Pn)
nmap -sC -sV -Pn -T4 <TARGET_IP>

# Full 65,535 TCP port sweep (catches flags on high non-standard ports!)
nmap -p- --min-rate 3000 -Pn <TARGET_IP>

# Deep scan on discovered ports only
nmap -sC -sV -p 22,80,8080,31337 -Pn <TARGET_IP>

# Top 20 UDP ports (SNMP 161, TFTP 69, DNS 53)
sudo nmap -sU --top-ports 20 -Pn <TARGET_IP>

# Run vulnerability detection scripts against specific ports
nmap --script=vuln -p 80,445 -Pn <TARGET_IP>
```
- **CTF Tip:** Always feed exact service versions (e.g., `Apache 2.4.49`, `vsftpd 2.3.4`) straight into `searchsploit`.

---

## 8. `ffuf`
**Purpose:** Ultra-fast web fuzzer for hidden directories, backup files, parameters, and virtual hosts.

```bash
# Directory & file discovery with common extensions
ffuf -u http://<TARGET>/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt -e .php,.txt,.bak,.zip,.html

# Filter out noisy 404/403 status codes (-fc) or identical error page sizes (-fs)
ffuf -u http://<TARGET>/FUZZ -w /usr/share/seclists/Discovery/Web-Content/raft-small-words.txt -fc 404,403 -fs 1234

# Fuzz GET parameter names
ffuf -u "http://<TARGET>/page.php?FUZZ=test" -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt -fs <DEFAULT_SIZE>

# Fuzz Virtual Hosts (subdomains on same IP)
ffuf -u http://<TARGET>/ -H "Host: FUZZ.target.local" -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -fs <DEFAULT_SIZE>
```
- **CTF Tip:** If every request returns HTTP `200` with the same byte size (e.g., `Size: 512`), re-run with `-fs 512` so only real hits show up!

---

## 9. `openssl`
**Purpose:** CLI Swiss-army knife for Base64, file hashes, AES encryption/decryption, and inspecting/decrypting RSA `.pem` keys.

```bash
# Base64 decode & SHA-256 hash
openssl base64 -d -in encoded.txt
openssl dgst -sha256 file.bin

# Decrypt AES-256-CBC file (modern OpenSSL uses -pbkdf2)
openssl enc -d -aes-256-cbc -pbkdf2 -in secret.enc -out flag.txt -pass pass:MyPassword

# Decrypt legacy AES-256-CBC file (if -pbkdf2 throws "bad decrypt")
openssl enc -d -aes-256-cbc -md md5 -in legacy.enc -out flag.txt -k MyPassword

# Inspect an RSA public key (.pem) to grab Modulus (n) and Exponent (e)
openssl rsa -pubin -in public.pem -text -modulus -noout

# Decrypt an encrypted file using an RSA private key
openssl pkeyutl -decrypt -inkey private.pem -in flag.enc -out flag.txt
```
- **CTF Tip:** If an `.enc` file starts with the ASCII text `Salted__`, it was almost certainly encrypted with `openssl enc`.

---

## 10. `hashcat`
**Purpose:** High-speed password/hash cracker using wordlists or rules.

```bash
# Dictionary attack (-a 0) with rockyou.txt
hashcat -m <MODE> -a 0 hashes.txt /usr/share/wordlists/rockyou.txt

# Show already-cracked passwords (hashcat caches results in potfile!)
hashcat -m <MODE> hashes.txt --show

# Mask/brute-force attack (-a 3) for a 4-digit PIN (?d = digit, ?l = lower, ?u = upper)
hashcat -m 0 -a 3 hashes.txt ?d?d?d?d
```

**Common Hashcat Modes (`-m`):**

| Mode | Hash Type | Example Length / Format |
| :--- | :--- | :--- |
| `0` | MD5 | 32 hex chars |
| `100` | SHA-1 | 40 hex chars |
| `1400` | SHA-256 | 64 hex chars |
| `1700` | SHA-512 | 128 hex chars |
| `1000` | NTLM (Windows) | 32 hex chars |
| `3200` | bcrypt | `$2a$` / `$2b$` / `$2y$` |
| `16500` | JWT (HS256) | `eyJ...` |

---

## 11. `john`
**Purpose:** Versatile CPU password cracker + `*2john` extractors for cracking password-protected ZIPs, SSH keys, RARs, and PDFs.

```bash
# Crack raw hashes (specify --format for raw MD5/SHA1/SHA256)
john --format=raw-md5 --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt
john --format=raw-sha256 --wordlist=/usr/share/wordlists/rockyou.txt hashes.txt

# Crack password-protected ZIP, SSH private key, or PDF
zip2john secret.zip > zip.hash && john --wordlist=/usr/share/wordlists/rockyou.txt zip.hash
ssh2john id_rsa > ssh.hash && john --wordlist=/usr/share/wordlists/rockyou.txt ssh.hash
pdf2john locked.pdf > pdf.hash && john --wordlist=/usr/share/wordlists/rockyou.txt pdf.hash

# View cracked passwords anytime
john --show zip.hash
```
- **CTF Tip:** Remember the **2-Minute Brute-Force Cap**—if `rockyou.txt` doesn't hit quickly, hunt for a clue/custom wordlist instead of waiting 30 minutes.

---

## 12. `jadx-gui`
**Purpose:** Decompile Android `.apk` and Java `.jar`/`.class` files straight into readable Java source code and XML resources.

```bash
jadx-gui app.apk
```

**Fast APK Triage Checklist:**
1. **Resources -> `AndroidManifest.xml`:** Check the entry activity (`MAIN` / `LAUNCHER`), permissions, and exported activities.
2. **Resources -> `resources.arsc` -> `res/values/strings.xml`:** Hardcoded passwords, API keys, URLs, and flags live here constantly!
3. **Source code -> `com.<org>.<app>`:** Read `MainActivity` and helper classes. Use **`Ctrl+Shift+F`** for global text search (`flag`, `H4G`, `password`, `http`).
4. **Spot `native` methods:** If you see `public static native String ...`, unzip the APK (`unzip app.apk -d unpacked/`) and open `unpacked/lib/<arch>/*.so` in **Ghidra**.

---

## 13. `ghidra`
**Purpose:** Decompile native Linux ELF, Windows PE (`.exe`/`.dll`), and Android `.so` binaries back into C pseudocode.

```bash
ghidra
```

**Fast Ghidra Workflow:**
1. Create Project -> Import binary -> Double-click -> click **Yes** to **Auto-Analyze**.
2. **Find the entry logic:**
   - Check **Symbol Tree -> Functions** for `main` (or `Java_...` for Android `.so`).
   - Or open **Window -> Defined Strings**, search for `"Correct"` / `"Wrong"` / `"flag"`, double-click the string, and follow **XREFs** (`Ctrl+Shift+F` / right-click -> References) to jump straight to the check function!
3. **Read the Decompile pane** (right side) — press **`L`** to rename confusing variables (`local_34` -> `i`, `param_1` -> `key`) so the logic becomes crystal clear.
4. **Extract raw data bytes cleanly (e.g., XOR tables at `DAT_00101a3e`):**
   - Open **Window -> Bytes: `<filename>`**.
   - Press **`G`** (Go To), type the exact address (`00101a3e`), hit Enter.
   - Highlight the exact number of bytes (check the hex length arg like `0x1e` = 30 bytes), copy, and decode in CyberChef or Python!

---

## 14. `gdb`
**Purpose:** Dynamic debugger—run a Linux binary, pause at a breakpoint (like `strcmp`), and read decrypted flags or passwords straight out of memory/registers.

```bash
gdb ./binary
```

**Essential Commands Inside `(gdb)`:**
```gdb
info functions                # List functions (find main or check_password)
disas main                    # Disassemble main
b main                        # Set breakpoint at main
b strcmp                      # Pause right when strings are compared!
r                             # Run the binary (or: r arg1 arg2)
ni                            # Next instruction (step over calls)
si                            # Step instruction (step into calls)
c                             # Continue to next breakpoint

# Inspect x86-64 function arguments (1st=$rdi, 2nd=$rsi, 3rd=$rdx)
info registers
x/s $rdi                      # Print 1st arg as a C string
x/s $rsi                      # Print 2nd arg as a C string
x/32bx $rsp                   # Print 32 hex bytes at stack pointer
```
- **CTF Tip:** Breaking on `strcmp` or `strncmp` and running `x/s $rdi` + `x/s $rsi` leaks dynamically computed passwords in seconds without reversing a single line of math!

---

## 15. `ltrace`
**Purpose:** Trace every shared library call (`strcmp`, `strlen`, `fopen`, `getenv`) a Linux binary makes at runtime—**always run this BEFORE opening Ghidra!**

```bash
# Trace library calls (use -s 200 so long flags don't get truncated!)
ltrace -s 200 ./binary

# Pass test input directly
echo "test123" | ltrace -s 200 ./binary
```
- **CTF Tip:** On Easy/Medium reversing challenges, `ltrace` frequently prints `strcmp("test123", "H4G{real_flag_here}")` on the very first run!

---

## 16. `upx`
**Purpose:** Detect and unpack UPX-compressed binaries (if `strings` shows `UPX0`, `UPX1`, or `UPX!` and Ghidra looks empty/garbled).

```bash
# Test if a binary is UPX-packed
upx -t ./binary

# Unpack it in-place (or save unpacked copy with -o)
upx -d ./binary -o ./binary_unpacked
```
- **CTF Tip:** Always run `strings`, `ltrace`, and Ghidra on `binary_unpacked`, never the packed original.

---

## 17. `jq`
**Purpose:** Slice, pretty-print, and filter JSON data from APIs, logs, `ffuf` output, or Shodan InternetDB.

```bash
# Pretty-print raw JSON
cat data.json | jq .

# Grab specific fields (-r removes quotes for clean piping)
cat users.json | jq -r '.[] | "\(.username): \(.email)"'

# Filter objects by condition
cat logs.json | jq '.[] | select(.status == 200 and .user == "admin")'

# Instant Shodan InternetDB lookup (no API key needed)
curl -s https://internetdb.shodan.io/1.1.1.1 | jq '{ports, hostnames, vulns}'
```

---

## 18. `pdftotext`
**Purpose:** Extract all text layers from a PDF to stdout—instantly reveals **white-on-white text**, text hidden behind images, or off-page text that PDF viewers hide.

```bash
# Print full PDF text to terminal
pdftotext document.pdf -

# Preserve visual layout and grep for flags/clues
pdftotext -layout document.pdf - | grep -iE "h4g|hfg|dict|flag|pass|user"
```
- **CTF Tip:** Pair `pdftotext` with `exiftool document.pdf` and `binwalk -e document.pdf` to cover all 3 PDF hiding spots (text layer, metadata, embedded objects).

---

## 19. `searchsploit`
**Purpose:** Search the local offline Exploit-DB archive for known CVEs and PoC scripts matching service versions discovered by `nmap` or web banners.

```bash
# Search by software + version
searchsploit "Apache 2.4.49"
searchsploit "vsftpd 2.3.4"

# Read an exploit script directly (-x) using its path from search results
searchsploit -x linux/remote/50383.sh

# Copy an exploit script into your current working directory (-m)
searchsploit -m linux/remote/50383.sh
```
- **CTF Tip:** Works **100% offline**—even if venue internet drops or is locked to the cyber range, you still have the entire Exploit-DB database on Kali!
