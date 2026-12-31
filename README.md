# DankMiner v1.5.6

**Public pre-release for Windows, Linux and HiveOS** · [Release notes](https://github.com/DankMiner/DankMiner/releases/tag/DankMinerV1.5.6) · [Monitoring API](API.md) · [HiveOS setup](#hiveos) · [Test results](#validation)

Mine CapStash, Xelis, Warthog or Quantus on a GPU. Run Monero (XMR) or Kvanta5 (KV5) on the CPU, independently or alongside any one of the four GPU algorithms. Warthog also uses CPU resources.

This version adds KV5, supports TLS on all six Stratum clients, updates Warthog CPU scheduling and reports GPU and CPU work separately. **Coin mode has been removed.** Remove `-a coin`, `--coin-*` and `--wallet-interval` from old settings. [v1.5.5](https://github.com/DankMiner/DankMiner/releases/tag/DankMinerV1.5.5) remains the stable release for users who need Coin.

## Downloads

| Platform | Package | Requirements |
| --- | --- | --- |
| Windows x64 | [DankMiner-v1.5.6-Windows.zip](https://github.com/DankMiner/DankMiner/releases/download/DankMinerV1.5.6/DankMiner-v1.5.6-Windows.zip) | Includes 14 editable batch launchers. Windows supplies TLS through Schannel. |
| Linux x86-64 | [DankMiner-v1.5.6-Linux.tar.gz](https://github.com/DankMiner/DankMiner/releases/download/DankMinerV1.5.6/DankMiner-v1.5.6-Linux.tar.gz) | glibc 2.29 or later. For TLS install system CA certificates and OpenSSL 3 or 1.1.1. |
| HiveOS | [dankminer-1.5.6.tar.gz](https://github.com/DankMiner/DankMiner/releases/download/DankMinerV1.5.6/dankminer-1.5.6.tar.gz) | Same Linux executable and requirements, plus Bash and Python 3 for the custom miner scripts. |

**Upgrading from an earlier 1Miner v1.5.6 build?** The version string stayed the same across updates. Download the package again and compare it with [SHA256SUMS.txt](https://github.com/DankMiner/DankMiner/releases/download/DankMinerV1.5.6/SHA256SUMS.txt). Keep your settings, extract to an empty directory and copy back only the settings you need. Reinstall cached HiveOS packages. GitHub's automatic source archives contain only these public docs and screenshots.

Check the file you downloaded before extracting it. On Windows, compare the PowerShell output with the matching line in the checksum file.

```powershell
Get-FileHash .\DankMiner-v1.5.6-Windows.zip -Algorithm SHA256
```

On Linux, put the checksum file beside your download and check the files present.

```bash
sha256sum --check --ignore-missing SHA256SUMS.txt
```

## Quick start

Install the vendor driver for each GPU. Use your own payout address in place of each `YOUR_...` placeholder. Run commands from the extracted directory.

**Windows** — Edit `WALLET`, `POOL` and `WORKER` in a `mine_*.bat` launcher, or run the executable from PowerShell. The launchers ship with TCP defaults. Enter the full SSL pool URL for TLS.

```powershell
.\dankminer.exe -a capstash -w YOUR_CAP_ADDRESS -p stratum+ssl://1miner.net:3690 --worker rig1
```

**Linux** — Run the miner directly. The same arguments work on Windows.

```bash
./dankminer -a quantus -w YOUR_QUANTUS_ADDRESS -p stratum+ssl://1miner.net:19838 --worker rig1 --quantus-exact
```

For a JSON configuration, edit `examples/quantus.example.config.txt` and run `./dankminer -c examples/quantus.example.config.txt`. Use `worker` for the rig label. Specifying a primary algorithm (`-a`), wallet (`-w`) or pool (`-p`) selects command-line mode and bypasses the JSON file. Use `--help` for all options.

## Algorithms and pools

These [1Miner](https://1miner.net/pools) PPLNS examples use SSL. Choose the payout address for the selected algorithm.

| Algorithm | CLI name | Hardware | SSL pool | Developer fee |
| --- | --- | --- | --- | ---: |
| CapStash | `capstash` | CUDA or OpenCL GPU | `stratum+ssl://1miner.net:3690` | 2% |
| Xelis | `xelis` | NVIDIA CUDA GPU | `stratum+ssl://1miner.net:4073` | 1% |
| Warthog | `warthog` | Dedicated CUDA or OpenCL GPU plus CPU | `stratum+ssl://1miner.net:4200` | 1% |
| Quantus | `quantus` | Dedicated CUDA or OpenCL GPU | `stratum+ssl://1miner.net:19838` | 1% |
| Monero | `xmr` | x86-64 CPU, RandomX rx/0 | `stratum+ssl://1miner.net:3333` | 2% |
| Kvanta5 | `kv5` | x86-64 CPU, RandomX v2 | `stratum+ssl://1miner.net:9838` | 1% |

- **TLS** verifies the server certificate and hostname. Specify the full SSL URL for every primary, backup and companion pool. Defaults, bare addresses and separate developer endpoints can use TCP. CapStash solo RPC uses HTTP. If TLS login fails, check the hostname, port, clock and CA certificates.
- **Fees** apply independently to each active algorithm. Over each 30-minute period, 2% corresponds to 36 seconds and 1% to 18 seconds. At startup CapStash and XMR also use 72 seconds, and Xelis and Warthog use 36 seconds. Quantus and KV5 have no startup charge. The first KV5 fee interval starts after five minutes. Pool fees are separate.
- **Devices** can be selected with a single list, such as `--cuda=0,1` or `--ocl=0,1`. Use `--force-opencl` only for an algorithm that supports OpenCL. Warthog and Quantus exclude integrated graphics and CPU-class OpenCL devices.
- **Quantus** checks candidate shares on the CPU. Fast CUDA arithmetic can miss some valid shares. Use `--quantus-exact` for exact arithmetic. `--quantus-password` applies only to Quantus.
- **Warthog** can use AVX-512, VAES and VPCLMULQDQ on supported CPUs. Run `./dankminer -a warthog --warthog-self-test` to check the selected devices offline.

## Dual mining

Choose one CPU companion. For example, run CapStash with KV5 on Linux. Allow about 2.4 GB of available memory for full-memory KV5.

```bash
./dankminer -a capstash -w YOUR_CAP_ADDRESS -p stratum+ssl://1miner.net:3690 --worker rig1 \
  --kv5-wallet YOUR_KV5_ADDRESS --kv5-pool stratum+ssl://1miner.net:9838 --kv5-threads 4
```

For Monero, replace the KV5 options with the following line. Windows also includes eight `mine_dual_*.bat` launchers.

```text
--xmr-wallet YOUR_XMR_ADDRESS --xmr-pool stratum+ssl://1miner.net:3333 --xmr-threads 4
```

If Warthog is the primary, set `--cpu-threads` for Warthog separately from `--xmr-threads` or `--kv5-threads`. Check both rates as you adjust CPU allocation. Keep each algorithm's rates and share counts separate.

## HiveOS

Use the **Custom** miner option. The following flight sheet runs CapStash with SSL. Copy the installation URL into the custom miner configuration.

```text
https://github.com/DankMiner/DankMiner/releases/download/DankMinerV1.5.6/dankminer-1.5.6.tar.gz
```

| Field | CapStash example |
| --- | --- |
| Miner name | `dankminer` |
| Hash algorithm | `whirlpool` |
| Wallet and worker template | `%WAL%` with your CapStash wallet. The launcher uses the HiveOS rig name as worker. |
| Pool URL | `stratum+ssl://1miner.net:3690` |
| Pass | `x` |
| Extra config arguments | Leave blank for the example. Add device, tuning or CPU companion options here. |

For Warthog choose `warthog`, set a Warthog wallet and use `stratum+ssl://1miner.net:4200`. The tested NVIDIA rig had two logical CPUs and used `--no-ocl --cpu-threads 1`. The launcher can increase CUDA batch size on eligible multi-GPU rigs.

Use the flight sheet fields for the primary algorithm, wallet and pool. Avoid repeating `-a`, `-w`, `-p` or `-c` in extra arguments. Keep the manifest and all four `h-*.sh` scripts beside the executable. The [1Miner mirror](https://1miner.net/downloads/dankminer-1.5.6.tar.gz) carries the same archive.

## Monitoring

Open `http://127.0.0.1:4068/` on the worker. The local, read-only [monitoring API](API.md) documents every response field, units, dual mining, stale statistics and the [HiveOS callback](API.md#hiveos-custom-miner).

```bash
curl --noproxy '*' -fsS --max-time 2 http://127.0.0.1:4068/api/stats
```

Check the algorithm, device count and increments in `accepted` and `rejected`. Confirm share credit with the pool. In v1.5.6 the KV5 companion can underestimate time between shares in `secondary.est_tbs`. Use observed changes in `secondary.accepted` over time.

## Validation

| Check | Result |
| --- | --- |
| Local integration | 38 HiveOS tests passed on Linux under WSL. All six clients completed local TLS reconnect checks. All eight GPU/CPU pairs completed TLS startup checks. |
| Live HiveOS, 11 NVIDIA GPUs | The public 1Miner package passed the Warthog device self-test. Over 602 seconds on SSL the pool accepted one share and rejected none. The miner reconnected twice after 90 seconds without inbound pool data. |
| CapStash restoration | All 11 GPUs recorded new shares over SSL. The final [API sample](API.md#live-capstash-sample) showed 1,893 accepted and zero rejected. |

These are functional checks. Sustained dual mining and physical mixed AMD/NVIDIA rigs still need validation.

[Report an issue](https://github.com/DankMiner/DankMiner/issues) with the platform, driver, algorithm and sanitized log excerpt. Remove addresses, credentials and private rig details first. See `legal/NOTICES.txt` in each package for third-party license terms.

© 2026 DankMiner / 1Miner.net
