# droids1 — CTF Write-up

| | | | |
|---|---|---|---|
| **Challenge** | droids1 | **Category** | Reverse Engineering |
| **Event** | picoCTF (CyLab Academy) | **Difficulty** | Medium |
| **Platform** | CyLab Academy | **Solved** | 2026-12-09 |
| **Artifact** | `one.apk` (Android app) | **Tools** | `jadx-gui`, `unzip`, Ghidra, CyberChef |

> **Flag:** `academy{pining.for.the.fjords}`

## 1. TL;DR
We were given an Android app (`one.apk`) that asks for a password and returns a flag. Instead of booting an Android emulator, we opened the APK in **JADX-GUI** to find the hardcoded password (`opossum`), unzipped the APK to grab its compiled C library (`libhellojni.so`), used **Ghidra** to see that it **XOR-decrypts 30 hidden bytes using `opossum`**, and decoded those 30 bytes in **CyberChef**.

---

## 2. The Challenge
An Android `.apk` file (`one.apk`) prompts the user for a password. Typing the right password unlocks and displays the flag. Running an emulator is slow—especially in a timed competition like Hack4Gov—so we solved it **100% statically** on Linux.

---

## 3. Background (Plain-English Mental Model)
- **An `.apk` is just a ZIP file:** Inside it are the app's compiled Java code (`classes.dex`), resource files (`strings.xml`), and optional native C/C++ libraries (`lib/<arch>/*.so`).
- **JADX-GUI** decompiles the Java side of an APK back into readable Java source + XML resources.
- **`native` functions (JNI):** Sometimes an Android app delegates work to C code stored in a `.so` file (shared library). JADX can only show the declaration (`public static native String fenugreek(String str);`)—to read what `fenugreek` actually does, we open the `.so` file in **Ghidra**.
- **Repeating-key XOR:** Each byte of ciphertext is XORed (`^`) with the next character of a key, looping back to the start of the key (`i % key_len`). Because `A ^ B = C` implies `C ^ B = A`, running the exact same XOR with the same key decrypts the flag.

---

## 4. Step 1 — Reading the Java & Resources in JADX-GUI
Open the APK:
```bash
jadx-gui one.apk
```

1. Under **Source code -> `com.hellocmu.picoctf` -> `FlagstaffHill`**, we see the app compares user input against a string loaded from `R.string.password`, and then passes that password into a **`native`** function called `fenugreek(input)`.
2. Under **Resources -> `resources.arsc` -> `res` -> `values` -> `strings.xml`**, we find the exact password:
   ```xml
   <string name="password">opossum</string>
   ```
   *(Watch the spelling: one `p`, two `s`'s — a single wrong character breaks XOR!)*

---

## 5. Step 2 — Reversing the Native Library in Ghidra
Because `fenugreek` is `native`, its real code lives inside the `.so` library packaged inside the APK.

1. Unzip the APK:
   ```bash
   unzip one.apk -d unpacked/
   ```
2. Open `unpacked/lib/x86_64/libhellojni.so` in **Ghidra** and let it auto-analyze.
3. In **Symbol Tree -> Functions**, open `Java_com_hellocmu_picoctf_FlagstaffHill_fenugreek`:
   ```c
   bVar1 = nutmeg(uVar2);          // Checks if input == "opossum"
   if ((bVar1 & 1) == 0) {
       local_50 = "try again";
   } else {
       local_50 = (char *)anise(uVar2);  // Computes and returns the flag!
   }
   ```
4. Double-click **`anise`**:
   ```c
   pcVar1 = strdup(param_1);       // Copies "opossum"
   sVar2 = strlen(param_1);        // Length = 7
   unscramble(&DAT_00101a3e, 0x1e, pcVar1, sVar2 & 0xffffffff);
   ```
   Look at the 4 arguments passed to `unscramble`:
   - `&DAT_00101a3e` — memory address where the scrambled flag bytes are stored.
   - `0x1e` — length in hex (`0x1e` = **30 bytes** = 30 characters).
   - `pcVar1` — the key (`"opossum"`).
   - `sVar2` — key length (`7`).
5. Double-click **`unscramble`**:
   ```c
   for (local_34 = 0; local_34 < param_2; local_34 = local_34 + 1) {
       *(byte *)((long)pvVar1 + (long)local_34) =
           *(byte *)(param_1 + local_34) ^ *(byte *)(param_3 + local_38 % param_4);
       local_38 = local_38 + 1;
   }
   ```
   That loop is textbook **repeating-key XOR**: for each byte `i` from `0` to `29`, it computes `data[i] ^ key[i % 7]`.

---

## 6. Step 3 — Extracting the 30 Bytes & Decoding
To grab the 30 raw hex bytes cleanly from Ghidra (without fighting the Listing view):
1. In Ghidra's top menu, open **Window -> Bytes: libhellojni.so**.
2. Click inside the Bytes window, press **`G`** (Go To), type **`00101a3e`**, and hit Enter.
3. Highlight **30 bytes** (30 two-digit hex pairs) starting right at `00101a3e` and copy them (`Ctrl+C`).
4. Open **CyberChef** with this recipe:
   - **From Hex** (Delimiter: Auto)
   - **XOR** -> Key: `opossum` (**UTF8**), Scheme: Standard
5. Paste the **30 hex bytes** into the **Input** box.

**Output:**
```text
academy{pining.for.the.fjords}
```

---

## 7. Gotchas We Hit (and How to Avoid Them in Hack4Gov)

| Mistake / Confusion | What Happened | Fix / Habit |
|---|---|---|
| Typo in password (`opposum` vs `opossum`) | Repeating-key XOR shifted every byte and produced gibberish | Always copy-paste keys straight from `strings.xml` / Ghidra |
| Swapped CyberChef **Input** and **Key** | Putting `opossum` in Input + hex in Key broke `From Hex` | **Input** = ciphertext hex; **Key** = password (`UTF8`) |
| Copied only 4 bytes (`0e050000`) | Only decoded 4 characters instead of 30 | Check the length argument (`0x1e` = **30 bytes** = 60 hex chars) |
| Copied from the wrong address (`...7a 52...`) | Grabbed `.eh_frame` metadata instead of `DAT_00101a3e` | In **Window -> Bytes**, always press **`G`** and type the exact address (`00101a3e`) |

---

## 8. Takeaways
**For Hack4Gov (Mik's APK / Reversing Lane):**
- **No emulator required:** `jadx-gui` + `unzip` + Ghidra solves most Android native-lib challenges in minutes.
- **Follow the chain:** `MainActivity` -> helper class -> `strings.xml` -> `native` function -> `.so` in `lib/` -> Ghidra -> extract data bytes (`Window -> Bytes` + `G`) -> CyberChef/Python.
- **Recognize XOR instantly:** Whenever you see `data[i] ^ key[i % key_len]` in Ghidra, you don't need to run the binary—just grab the bytes + key and XOR them yourself.

**Security Lesson:**
- Client-side secrets stored in `strings.xml` or XOR-obfuscated inside a `.so` binary are never truly hidden—anyone with `jadx` and `Ghidra` can read both the key and the ciphertext offline.
