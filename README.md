# lzip — Parallel LZ4-style Compressor in LisaacΩ

**lzip** compresses a **32.3 MB CSV file** down to **11.4 MB (35.2%)** in **68.13 ms (474.4 MB/s)** using **LisaacΩ**'s **COP (`-cop`)** actor model (8 active workers, 256 KB blocks, zero manual locks).

---

## Visual Performance Comparison (32.3 MB CSV)

```text
Throughput (MB/s) — Higher is better
──────────────────────────────────────────────────────────────────────
lzip (LisaacΩ -cop, 8 workers)  ████████████████████████████████████  474.4 MB/s (68.1 ms)   [9x faster!]
Python zlib (level=1, C)        ████                                   52.5 MB/s (615.4 ms)
```

| Compressor | Input → Output | Time | Throughput |
| :--- | :---: | :---: | :---: |
| **Python `zlib.compress(level=1)`** *(C)* | 33.9 MB → 7.9 MB | 615.36 ms | 52.5 MB/s |
| **`lzip` (LisaacΩ `-cop`, 8 workers)** | **33.9 MB → 11.9 MB** | **68.13 ms** | **474.4 MB/s (9.0x)** |

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lzip\lzip.li -cop -hyper_boost -cc_option "-march=native" -q
.\projects\lzip\lzip.exe path\to\file
```
