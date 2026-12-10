# Drive Benchmark

**Drive Benchmark** measures sequential and random read/write performance on a fixed drive. It writes a temporary test file to the selected volume, runs one of two profiles, reports throughput in decimal MB/s and random performance in IOPS, and removes the test file when the run finishes.

Open it from **My Device > Storage Drives > Benchmark**. The page is also linked from [Utilities](Utilities) and [Using WMT](Using-WMT).

![Drive Benchmark window running the WMT profile](images/24-drive-benchmark.png)

*Drive Benchmark during a 64 MB WMT-profile run on two NVMe drives. The output header records the profile, block sizes, test span, cooldown, and cache caveat. Use 1024 MB for comparisons; the 64 MB size is shown to illustrate the small-test warning.*

> **The benchmark writes data.** It creates a test file as large as the selected test size, so make sure the drive has enough free space and that the data on it is backed up. Do not run storage stress tests on a drive that is failing or that contains the only copy of important data.

## What it does

- Tests **All Fixed Drives** or one selected fixed volume. Removable drives are not listed. In **All Fixed Drives** mode, WMT tests each fixed volume in sequence and skips any volume without enough free space for the selected test size plus overhead.
- Offers test sizes from **16 MB to 8192 MB**. The default is **1024 MB**, which is the recommended size for comparisons.
- Runs one of two profiles: **WMT** (warm median plus Q32T8) or **CrystalDiskMark-compatible** (1 MiB sequential, best of 3).
- Reports reads and writes separately, with MB/s for every row and IOPS for random rows.
- Shows live progress and status. **Stop Benchmark** cancels a run; closing the window also cancels and attempts cleanup. A run times out after 60 minutes.
- **Export** saves the visible results to a UTF-8 text file.

The test file is created at:

```text
<drive>:\WMT_Benchmark_Data\wmt_io_test_<guid>.dat
```

WMT creates the `WMT_Benchmark_Data` folder, removes old `wmt_io_test_*.dat` files there at the start, and deletes the tracked test file when the run ends. If a run is forcibly terminated or the process is killed, the folder may remain and can be deleted manually.

## Before you run

| Setting or condition | Recommendation |
| --- | --- |
| **Target** | Pick one drive when comparing results. **All Fixed Drives** tests every fixed volume in sequence and takes much longer. |
| **Test size** | Use **1024 MB** for normal comparisons and for CrystalDiskMark compatibility. Sizes below 256 MB are dominated by drive and controller cache. |
| **Free space** | Leave the test size plus at least 96 MB free. A nearly full SSD has less pseudo-SLC cache and often writes much more slowly. |
| **Power** | Use AC power on a laptop. Battery power and power-saving modes can limit CPU, PCIe, and drive performance. |
| **Background load** | Close games, installers, backups, virus scans, and large file copies. Background I/O adds noise and heats the drive. |
| **Temperature** | Let the drive idle if it has just finished a large write. Thermal throttling can reduce later passes. |
| **Permissions** | If WMT cannot create the test folder at the drive root, run WMT elevated or choose another drive. |

The benchmark is a performance measurement, not a health test. Use the drive health and status information on [My Device](My-Device) for SMART-style indicators, and keep independent backups.

## Profiles

The **Profile** list has two entries. Both use one discarded warm-up and three measured passes, with a 5-second idle cooldown before every warm-up and measured pass.

| Setting | **WMT** (default) | **CrystalDiskMark-compatible** |
| --- | --- | --- |
| Sequential block size | 128 KiB | 1 MiB |
| Sequential rows | `SEQ128K Q8T1`, `SEQ128K Q1T1` | `SEQ1M Q8T1`, `SEQ1M Q1T1` |
| Random block size | 4 KiB | 4 KiB |
| Random rows | `RND4K Q32T1`, `RND4K Q1T1`, plus `RND4K Q32T8` | `RND4K Q32T1`, `RND4K Q1T1` |
| Random span | The test file, capped at 1 GiB | The full test file |
| Sequential timing | 5-second windows below 512 MB; one full file pass at 512 MB and above | 5-second windows |
| Random timing | 5-second windows; Q32T8 uses one full span pass per sample | 5-second windows |
| Reported value | Median of the 3 measured passes | Best of the 3 measured passes |

### WMT profile

The default profile is designed for repeatable day-to-day comparisons and for exposing drive-level random performance:

- **128 KiB sequential I/O** keeps the Q8 and Q1 comparisons at the same request size. It also avoids the 1 MiB queued-write behavior that can invert Q8 and Q1 results on some drives.
- **Median of 3 measured passes** reduces the effect of a single slow or fast pass.
- **RND4K Q32T8** adds an 8-thread, 32-deep-per-thread random test (256 outstanding 4 KiB requests). This measures the drive's peak random capability rather than the single-thread ceiling.
- **1 GiB random span cap** keeps random tests representative without turning an 8 GB selection into a multi-minute full-file pass.

For test sizes of 512 MB and larger, WMT runs one full pass of the test file per sequential sample. For smaller sizes it uses 5-second windows. The results header states which mode was used.

### CrystalDiskMark-compatible profile

This profile matches CrystalDiskMark's default row set and block sizes:

- `SEQ1M Q8T1` and `SEQ1M Q1T1` with 1 MiB blocks.
- `RND4K Q32T1` and `RND4K Q1T1` with 4 KiB blocks.
- Random I/O spans the entire test file, as CrystalDiskMark does.
- Reports the **best** of 3 measured passes, matching CrystalDiskMark's "best" reporting style.

Use **1024 MB** if you want to compare against a CrystalDiskMark run, because 1 GiB is CrystalDiskMark's default test size. WMT uses 3 measured passes instead of CrystalDiskMark's usual 5, so a best-of-3 result can be slightly lower than a best-of-5 result. The row names, block sizes, and test span are aligned; the repetition count and 5-second timing windows are not identical.

### Which profile should I use?

- Use **WMT** for a repeatable warm-state comparison, for checking Q8 versus Q1 behavior at a controlled block size, and for seeing the drive's multi-threaded random peak with Q32T8.
- Use **CrystalDiskMark-compatible** when comparing with CrystalDiskMark screenshots, reviews, or another machine running CrystalDiskMark.
- Compare sequential results only within the same profile. WMT's 128 KiB Q1 row and CrystalDiskMark's 1 MiB Q1 row measure different things.
- Random rows are comparable across profiles when both use a 1024 MB test file, because the block size, queue depth, and span then match. Best-of-3 versus median reporting can still cause small variations.

## Test rows

### WMT profile

| Row | Block size | Outstanding requests | What it shows |
| --- | --- | --- | --- |
| `SEQ128K Q8T1` | 128 KiB | 8, one thread | High-queue sequential throughput with 1 MiB in flight |
| `SEQ128K Q1T1` | 128 KiB | 1, one thread | Single-request sequential throughput and request overhead |
| `RND4K Q32T1` | 4 KiB | 32, one thread | High-queue random throughput through one completion thread |
| `RND4K Q1T1` | 4 KiB | 1, one thread | Latency-bound random performance, closest to light desktop use |
| `RND4K Q32T8` | 4 KiB | 32 per thread, 8 threads (256 total) | Drive-level random peak for heavy multitasking and server-like loads |

### CrystalDiskMark-compatible profile

| Row | Block size | Outstanding requests | CrystalDiskMark equivalent |
| --- | --- | --- | --- |
| `SEQ1M Q8T1` | 1 MiB | 8, one thread | `SEQ1M Q8T1` |
| `SEQ1M Q1T1` | 1 MiB | 1, one thread | `SEQ1M Q1T1` |
| `RND4K Q32T1` | 4 KiB | 32, one thread | `RND4K Q32T1` |
| `RND4K Q1T1` | 4 KiB | 1, one thread | `RND4K Q1T1` |

WMT does not run `RND4K Q32T8` in the CrystalDiskMark-compatible profile because CrystalDiskMark's default profile does not include that row.

## Methodology

The benchmark uses the following sequence for every row:

1. Wait 5 seconds with no benchmark I/O.
2. Run one warm-up pass and discard its result.
3. Wait 5 seconds again.
4. Run measured pass 1.
5. Wait 5 seconds and run measured pass 2.
6. Wait 5 seconds and run measured pass 3.
7. Report the **median** of the three measured passes in WMT mode, or the **best** of the three in CrystalDiskMark-compatible mode.

The warm-up is a preconditioning pass, not an operating-system cache warm-up. The test file is opened with unbuffered I/O (`FILE_FLAG_NO_BUFFERING`), so Windows file cache does not satisfy the requests. The warm-up puts the drive into a working state. The cooldowns let pending pseudo-SLC and garbage-collection work settle before each measured sample.

The cooldown is important on SSDs:

- A fresh drive may write faster into empty pseudo-SLC blocks.
- A drive that has been writing for a while may need to fold SLC data into TLC, which reduces later write speed.
- A hot drive may throttle.
- A drive that has just been idle may behave differently from one that has been under load.

Median reporting is intended to show a representative warm result. Best-of-three reporting is intended to show the drive's best observed result and to align with CrystalDiskMark's style. Neither method predicts how a drive will behave during a long sustained write.

## Reading the results

- **MB/s** means decimal megabytes per second: 1,000,000 bytes per second. It is not MiB/s.
- **IOPS** means input/output operations per second.
- For 4 KiB random rows, `IOPS = MB/s × 244.14` (approximately). For example, 400 MB/s at 4 KiB is about 97,700 IOPS.
- Sequential rows are throughput tests. Random rows are both throughput and latency tests: the same MB/s at a larger block size means fewer, larger operations.
- Writes include the drive's SLC or controller cache. A 1 GiB write test can fit entirely in pseudo-SLC cache on many SSDs, so the result may be much higher than the drive's sustained TLC write speed after the cache fills.

The output header repeats the key methodology details for the run, including the profile, block sizes, test span, cooldown, and cache caveat. The **Export** button writes those lines and the results to a text file.

## Example results

These results are from one test system, using a **1024 MB** test file and the default settings. They are examples, not expected values for other hardware.

| Drive | Model | Capacity | Notes |
| --- | --- | --- | --- |
| C: | SK hynix `HFS512GEM4X182N` | 512 GB | PCIe 4.0 NVMe, DRAM-less with HMB; about 72 GB free (roughly 15%) during the test |
| D: | ORICO NVMe SSD | 1.9 TB | About 185 GB free during the test |

The C: drive's low free space can reduce its pseudo-SLC cache and make its write results less representative of a freshly formatted drive. Both drives were tested on the same Windows system.

### WMT profile (MB/s)

| Row | C: read | C: write | D: read | D: write |
| --- | ---: | ---: | ---: | ---: |
| `SEQ128K Q8T1` | 5,066.1 | 3,032.2 | 3,502.8 | 3,347.4 |
| `SEQ128K Q1T1` | 1,591.1 | 1,390.5 | 1,046.6 | 1,119.9 |
| `RND4K Q32T1` | 287.9 | 414.0 | 262.9 | 464.5 |
| `RND4K Q1T1` | 57.1 | 95.4 | 45.1 | 88.7 |
| `RND4K Q32T8` | 1,929.1 | 1,767.6 | 2,012.2 | 1,675.8 |

### CrystalDiskMark-compatible profile (MB/s)

| Row | C: read | C: write | D: read | D: write |
| --- | ---: | ---: | ---: | ---: |
| `SEQ1M Q8T1` | 6,152.2 | 2,034.7 | 3,560.8 | 3,457.7 |
| `SEQ1M Q1T1` | 3,448.0 | 2,197.3 | 2,442.6 | 2,295.8 |
| `RND4K Q32T1` | 276.5 | 423.0 | 264.7 | 443.6 |
| `RND4K Q1T1` | 52.5 | 83.7 | 46.7 | 89.5 |

### What the examples show

- The C: drive reaches about 6.15 GB/s on `SEQ1M Q8T1` read, close to its 6,500 MB/s rated sequential read. Its write results are much lower, especially with only about 15% free space.
- The D: drive reaches about 3.5 GB/s on high-queue sequential read and write. Its Q32T8 random result is about 2.0 GB/s read and 1.7 GB/s write, roughly 491,000 and 409,000 IOPS at 4 KiB.
- Random Q32T1 results are around 64,000 to 113,000 IOPS across both drives. Q1T1 results are around 11,000 to 23,000 IOPS, showing the cost of serializing 4 KiB requests.
- The random rows are close between the two profiles on the same drive. The sequential Q1 rows do not agree, because the block sizes differ. That difference is explained below.

### D: profile comparison

| Row | WMT profile | CrystalDiskMark-compatible |
| --- | ---: | ---: |
| Sequential Q8T1 read / write | 3,502.8 / 3,347.4 MB/s | 3,560.8 / 3,457.7 MB/s |
| Sequential Q1T1 read / write | 1,046.6 / 1,119.9 MB/s | 2,442.6 / 2,295.8 MB/s |
| RND4K Q32T1 read / write | 262.9 / 464.5 MB/s | 264.7 / 443.6 MB/s |
| RND4K Q1T1 read / write | 45.1 / 88.7 MB/s | 46.7 / 89.5 MB/s |
| RND4K Q32T8 read / write | 2,012.2 / 1,675.8 MB/s | not run |

The high-queue sequential numbers are much closer because eight 128 KiB requests put the same 1 MiB in flight as one 1 MiB request. Eight separate requests still carry more per-request overhead, so Q8 does not always match 1 MiB exactly. The random numbers are close because both profiles use 4 KiB blocks and the same 1024 MB span. The Q1 sequential numbers diverge because one profile sends 128 KiB requests and the other sends 1 MiB requests.

## Why CDM's sequential Q1 result is much faster

The difference between WMT's `SEQ128K Q1T1` and CrystalDiskMark's `SEQ1M Q1T1` is mostly request size, not a different queue depth. Both issue one request at a time.

At queue depth 1, throughput is approximately:

```text
throughput = request size / (fixed cost per request + transfer time)
```

A 1 MiB request carries 8 times as much data as a 128 KiB request. It also takes longer to complete, but the extra data is much cheaper than 8 times the fixed per-request cost. That fixed cost includes driver and completion overhead, command processing, FTL mapping, and the drive's internal latency.

Using the D: results:

| D: 1 GiB row | Throughput | IOPS | Effective latency per I/O |
| --- | ---: | ---: | ---: |
| WMT `SEQ128K Q1T1` read | 1,046.6 MB/s | ~7,985 | ~125 microseconds |
| CDM `SEQ1M Q1T1` read | 2,442.6 MB/s | ~2,329 | ~429 microseconds |
| WMT `SEQ128K Q1T1` write | 1,119.9 MB/s | ~8,544 | ~117 microseconds |
| CDM `SEQ1M Q1T1` write | 2,295.8 MB/s | ~2,189 | ~457 microseconds |

The 1 MiB request is about 3.4 to 3.9 times slower per I/O, but it moves 8 times more data, so net throughput is about 2 times higher.

A simple two-point model of fixed cost plus streaming rate gives roughly:

- **69 to 82 microseconds** of fixed cost per request.
- **2.7 to 3.0 GB/s** of marginal streaming rate once the request is large enough.

Those numbers are only a rough model of this drive, not a specification. The effective latency includes software and driver overhead, not just NAND latency.

Why does the drive behave this way?

- At **QD1 with 128 KiB**, one small request is in flight. The controller finishes it, then waits for the next one. Per-request overhead and internal latency dominate.
- At **QD1 with 1 MiB**, the controller receives a larger contiguous chunk and can use more internal parallelism before it has to wait again.
- At **QD8 with 128 KiB**, eight requests are in flight, so the drive can overlap and coalesce them. The internal parallelism is largely filled, which is why WMT and CDM Q8 numbers are much closer than their Q1 numbers.
- The C: drive is DRAM-less and uses Host Memory Buffer. Mapping-table accesses go through HMB, so larger requests can amortize FTL and mapping overhead more effectively.

The ordering is:

```text
128K QD1  <  1M QD1  <  128K QD8  approximately equal to  1M QD8
```

A larger request helps at QD1, but queue depth is still the bigger lever. That is why the WMT profile keeps 128 KiB for a controlled Q8-versus-Q1 comparison and provides the CrystalDiskMark-compatible profile for 1 MiB comparisons.

### The C: Q8 write inversion

On the C: drive, the CrystalDiskMark-compatible profile produced a **lower** Q8 write result than its Q1 write result: 2,034.7 MB/s versus 2,197.3 MB/s. The WMT profile did not show that inversion because it uses 128 KiB blocks: 3,032.2 MB/s at Q8 versus 1,390.5 MB/s at Q1.

This is a drive-specific interaction between 1 MiB queued writes, write coalescing, and the pseudo-SLC cache. The D: drive did not show it (Q8 write 3,457.7 MB/s versus Q1 write 2,295.8 MB/s). Because the CrystalDiskMark-compatible profile uses the same 1 MiB block size, it can show the same behavior a CrystalDiskMark run would see; it is not a benchmark bug. Do not assume that Q8 will always beat Q1 on every drive and every block size.

## Comparing with CrystalDiskMark

For the closest comparison:

1. Select **CrystalDiskMark-compatible**.
2. Select **1024 MB**. CrystalDiskMark's default test size is 1 GiB.
3. Use the same drive and a similar amount of free space.
4. Close background applications and let the drive cool down.
5. Run WMT and CrystalDiskMark one after the other, not at the same time.
6. Compare the four matching rows: `SEQ1M Q8T1`, `SEQ1M Q1T1`, `RND4K Q32T1`, and `RND4K Q1T1`.
7. Expect small differences from best-of-3 versus best-of-5, 5-second timing windows, test-file layout, and drive cache state.

Do not compare WMT's `SEQ128K` rows directly with CrystalDiskMark's `SEQ1M` rows. They use different request sizes and, at QD1, can differ by a factor of two or more. The random rows are the directly comparable part of the two profiles when the test size is 1024 MB.

## Notes and limits

- **Writes include cache.** The reported write speed may be pseudo-SLC speed, not sustained TLC speed. Use a test size larger than the drive's cache, or repeat the write test, to see the sustained behavior. Results after the cache fills depend on free space, garbage collection, and temperature.
- **Small tests are cache tests.** A 16 MB to 128 MB test can fit entirely in drive or controller cache. Use 1024 MB or larger for representative results.
- **SSD performance changes with free space.** A drive with little free space has less room for pseudo-SLC caching and garbage collection. Record free space when sharing results.
- **Temperature matters.** A hot drive may throttle. A cold drive may also perform differently. Let the drive return to a normal temperature between runs.
- **Background I/O adds noise.** Windows Update, indexing, antivirus scans, Steam downloads, and backups can all change the result.
- **The benchmark is not a failure prediction.** A drive can pass every benchmark and still fail later. Keep backups and check health indicators separately.
- **All Fixed Drives writes to every eligible fixed volume.** Volumes without enough free space are skipped. Make sure each volume has enough free space before selecting it.
- **Leftover files are safe to remove.** If an interrupted run leaves `WMT_Benchmark_Data`, delete the folder after confirming that no benchmark is running.

## Related pages

- [My Device](My-Device)
- [Utilities](Utilities)
- [System Health](System-Health)
- [Disk Usage Analyzer](Disk-Usage-Analyzer)
- [Settings and Data](Settings-and-Data)
- [Using WMT](Using-WMT)
