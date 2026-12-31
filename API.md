# DankMiner v1.5.6 monitoring API

[Setup and downloads](README.md) · [HTTP fields](#http-example) · [HiveOS callback](#hiveos-custom-miner) · [Live sample](#live-capstash-sample)

This reference covers the v1.5.6 pre-release and its packaged HiveOS custom miner. It expands the included guide with callback examples and notes about estimated rates, sensor readings and the KV5 time estimate.

## Quick check

While the miner is running, request `GET http://127.0.0.1:4068/api/stats` on the same machine and in the same network namespace. The service listens on IPv4 loopback only. The dashboard is available at `/`, `/index` and `/index.html`. The service supplies read-only telemetry without authentication. Keep it local. It cannot change miner configuration.

```sh
curl --noproxy '*' -fsS --max-time 2 http://127.0.0.1:4068/api/stats |
  python3 -c 'import json,sys; s=json.load(sys.stdin); print(s["version"], s["algo"], s["hashrate"], "H/s", s["secondary"])'
```

```powershell
$s = Invoke-RestMethod -Uri http://127.0.0.1:4068/api/stats -TimeoutSec 2
$s | Select-Object version,algo,hashrate,accepted,rejected,share_unit,secondary
```

A successful request returns HTTP 200, JSON encoded in UTF-8 and `Cache-Control: no-store`. The server reads up to 8,192 bytes of request headers, including the request line and final blank line. It allows two seconds each for reading and writing, then closes the connection. A partial, oversized or timed-out request can close without a response. Query strings are ignored. Unknown routes, a trailing slash on the stats route and unsupported methods return HTTP 404. A port conflict disables this instance's server. Check the startup log and verify that the version, algorithm and device inventory are the ones expected.

A five-second polling interval is a reasonable starting point. Treat connection refusal, timeout, invalid JSON and non-200 status as missing data. Use a short retry delay with backoff. Startup and job changes can produce zero rates. Keep track of elapsed time and cumulative counters. Reset baselines when the process restarts, uptime decreases, the algorithm changes or counters reset. Polling a snapshot cannot prove that the pool is receiving work.

## HTTP example

This illustrative dual-mode response shows two GPU rows and a CPU companion. All rates in this response are in H/s. Units in the Hive callback differ.

```json
{
  "version": "1.5.6", "algo": "quantus", "mining": true,
  "pool": "pool.example:1234", "uptime": 43,
  "hashrate": 50000.0, "total_hashes": 2150000,
  "accepted": 7, "rejected": 2, "share_unit": "shares",
  "new_share": true, "new_reject": false,
  "cpu_model": "Example CPU", "cpu_threads": 0,
  "gpu_count": 2, "gpu_name": "2x Example GPU",
  "gpu_names": ["Example GPU A","Example GPU B"],
  "gpu_hashrates": [32000.0,18000.0], "gpu_rates_estimated": false,
  "gpu_accepted": [5,2], "gpu_rejected": [1,1],
  "gpu_temps": [61,58], "gpu_fans": [65,60], "gpu_powers": [195.2,171.7],
  "gpu_bus_numbers": [1,4], "quantus_kernel": "fast",
  "secondary": {
    "algo": "xmr", "pool": "cpu.example:3333", "threads": 4,
    "hashrate": 1200.0, "total_hashes": 12000, "uptime": 10,
    "accepted": 3, "rejected": 1, "share_unit": "shares",
    "difficulty": 4096.0, "latency_ms": 17.0, "est_tbs": 3.41, "reconnects": 0
  }
}
```

| Fields | Type and interpretation |
| --- | --- |
| `version`, `algo`, `pool` | Strings. The pool display omits credentials, URL paths and query strings. The configured algorithm may be an alias. |
| `mining`, `uptime` | Boolean activity indicator and integer seconds for the primary. Activity is independent of individual pool acknowledgments. |
| `hashrate`, `total_hashes` | Primary rate as a number and cumulative work counter as an unsigned integer. The counter can exceed the exact range of a JavaScript number. The rate is in H/s for conventional hash counters. For Warthog the counter tracks SHA work and the rate is the effective Janus score. |
| `accepted`, `rejected`, `share_unit` | Integer counts and a string. CapStash solo RPC reports `blocks`. Pool work reports `shares`. Do not infer payouts from these values. |
| `new_share`, `new_reject` | Boolean hints relative to the previous HTTP serialization across all readers. Compute deltas from the cumulative counts for reliable per-reader events. |
| `gpu_count`, `gpu_name`, `gpu_names` | Number of primary rows (0–32), summary name and per-row names. Standalone XMR and KV5 use one CPU compatibility row with bus number zero. Check `algo` before counting physical GPUs. |
| `gpu_hashrates`, `gpu_rates_estimated` | H/s per primary row, and a boolean indicating estimated splits. Sampling times and moving averages can differ from the primary total. Active multi-GPU Warthog rows estimate each device’s share of the effective Janus rate from its batch size. |
| `gpu_accepted`, `gpu_rejected` | Integers per row when attribution is available. Use primary counters as the authoritative totals. |
| `gpu_bus_numbers` | Decimal PCI bus numbers in row order. Zero can mean unavailable. Bus alone cannot uniquely identify all domains. |
| `gpu_temps`, `gpu_fans`, `gpu_powers` | Celsius, fan percent and watts in row order. Negative values mean unavailable. Only supported devices supply telemetry. |
| `cpu_model`, `cpu_threads`, `quantus_kernel` | CPU description, primary CPU worker count where provided and a Quantus kernel description. Empty strings or zero are possible. |
| `secondary` | Null when inactive. Otherwise a CPU-only object with independent algorithm, pool, thread count, rate, total work, counters, work unit and uptime. Difficulty, round-trip latency in ms, estimated seconds per share and reconnect count may be zero when unavailable. |

The supported GPU primaries are CapStash, Xelis, Warthog and Quantus. Each can run with XMR or KV5 as its CPU companion, one at a time. The companion `algo` is `xmr` or `kv5`. Keep rates, uptimes and counts separate. Do not add hash rates across algorithms. Ignore new optional fields for forward compatibility.

### CPU companion fields

When `secondary` is an object, use its own fields even when the primary rate is zero.

| Fields | Interpretation |
| --- | --- |
| `algo`, `pool`, `share_unit` | Strings. The companion uses `xmr` or `kv5`, a display endpoint and `shares`. |
| `threads`, `uptime` | Integer worker count and elapsed seconds for this companion. |
| `hashrate`, `total_hashes` | Rate in H/s and cumulative hash count. |
| `accepted`, `rejected`, `reconnects` | Integer counts for the companion only. |
| `difficulty`, `latency_ms`, `est_tbs` | Numeric job difficulty, round-trip time in milliseconds and estimated seconds per share. Zero may mean unavailable. |

**KV5 limitation in v1.5.6.** The companion's `est_tbs` calculation omits the KV5 difficulty scale and can significantly underestimate the time between shares. Ignore it for KV5. For an observed average, divide the change in `secondary.uptime` by the change in `secondary.accepted` across a stable interval with at least one new acceptance. Discard intervals that span resets or pool changes.

## HiveOS custom miner

The packaged launcher runs in the miner directory. A primary writer periodically replaces `stats.json` there. Sample the packaged callback from that directory in Bash. Sourcing the file sets two shell variables.

```bash
source ./h-stats.sh
printf 'Primary kH/s %s\n' "$khs"
printf '%s\n' "$stats" | python3 -m json.tool
```

The callback keeps a parseable `stats.json` snapshot up to 30 seconds old when either algorithm reports a positive rate. If the GPU rate drops to zero while XMR or KV5 continues, `$khs` stays zero and `total_khs2` reports the CPU rate. A fresh snapshot with `mining: false` forces the primary rate to zero and prevents HTTP fallback. The companion reports its own state independently.

The callback tries the loopback endpoint when the file is missing, expired, future-dated or unreadable, or when neither algorithm reports work and the primary has not explicitly stopped. The default timeout is two seconds. `DANKMINER_API_URL` overrides only the fallback URL for integration testing. The miner still listens on loopback. With neither source available the callback returns zero. A zero primary rate alone cannot distinguish a stopped worker from missing telemetry.

### Mapping the same sample through HiveOS

The raw file uses `hs` in kH/s, `ar` for counters and `ver` for version. Its aggregate `hashrate` and nested `secondary.hashrate` are H/s. The file omits primary `total_khs`. In dual mode it includes both the nested `secondary` object and fields ending in `2` for the same CPU work. Count that work once.

For the HTTP example above, the corresponding `stats.json` would look like this.

```json
{
  "hs": [32.0,18.0], "hs_units": "khs", "temp": [61,58],
  "fan": [65,60], "bus_numbers": [1,4], "ar": [7,2], "uptime": 43,
  "ver": "1.5.6", "algo": "quantus", "hashrate": 50000.0,
  "mining": true, "cpu_threads": 0, "share_unit": "shares",
  "gpu_rates_estimated": false,
  "secondary": {
    "algo": "xmr", "pool": "cpu.example:3333", "threads": 4,
    "hashrate": 1200.0, "total_hashes": 12000, "uptime": 10,
    "accepted": 3, "rejected": 1, "share_unit": "shares",
    "difficulty": 4096.0, "latency_ms": 17.0, "est_tbs": 3.41, "reconnects": 0
  },
  "algo2": "xmr", "hs2": [1.2], "hs_units2": "khs",
  "total_khs2": 1.2, "ar2": [3,1], "uptime2": 10,
  "cpu_threads2": 4, "share_unit2": "shares"
}
```

With either input the packaged `h-stats.sh` sets `$khs` to `50.0` and `$stats` to the following JSON. Key order and whitespace are immaterial.

```json
{
  "ver": "1.5.6", "algo": "quantus", "hs": [32.0,18.0],
  "hs_units": "khs", "total_khs": 50.0, "ar": [7,2], "uptime": 43,
  "bus_numbers": [1,4], "fan": [65,60], "temp": [61,58], "cpu_threads": 0,
  "share_unit": "shares", "gpu_rates_estimated": false,
  "algo2": "xmr", "hs2": [1.2], "hs_units2": "khs",
  "total_khs2": 1.2, "ar2": [3,1], "uptime2": 10,
  "cpu_threads2": 4, "share_unit2": "shares",
  "bus_numbers2": [], "temp2": [], "fan2": []
}
```

### How to interpret the callback

- **Rates.** `$khs` equals `total_khs`, the sum of the normalized primary `hs` rows. A positive aggregate can supply missing rows. Row sampling, smoothing and rounding can make this sum differ from the HTTP `hashrate / 1000`. The companion is separate. Here the primary is 50 kH/s and the CPU is 1.2 kH/s.
- **Sensors.** HTTP uses negative readings for unavailable sensors. The file and callback map negative temperature and fan readings to zero. A fan at 0% may also be stopped. Use HTTP for watts or to distinguish a missing sensor from a real zero.
- **Counters.** `ar` and `ar2` each contain accepted then rejected work. The second algorithm uses its own suffixed fields. Its CPU row has no GPU temperature, fan or bus mapping.
- The callback maps CapStash to `whirlpool-xorfold`. Other standard output labels are `xelis`, `warthog`, `quantus`, `xmr` and `kv5`. If the primary rows are absent or all zero while the active aggregate is positive, the callback preserves that aggregate and identifies an estimated multi-device split.
- Keep the scripts and binary from one archive together. Verify a positive live sample, device order, both sets of counters in dual mode and a zero result after stopping. Confirm these on each installed rig before enabling a low-rate watchdog. This guide covers the packaged custom integration. A separately maintained HiveOS adapter can differ.

## Live CapStash sample

These selected HTTP fields came from an 11-GPU NVIDIA HiveOS rig running the [published v1.5.6 package](https://github.com/DankMiner/DankMiner/releases/tag/DankMinerV1.5.6) over SSL. This is a single observation after switching back from Warthog. It is not a performance guarantee.

```json
{
  "algo": "whirlpool", "pool": "1miner.net:3690",
  "accepted": 1893, "rejected": 0, "hashrate": 42282556087.9,
  "gpu_accepted": [174,173,179,158,187,150,169,157,175,201,170]
}
```

The device counts sum to 1,893 in this snapshot. The callback reports the CapStash label `whirlpool-xorfold` and counters `ar: [1893, 0]` for matching input. Use aggregate counters when individual device attribution is unavailable.
