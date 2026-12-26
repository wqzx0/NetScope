<h1 align="center">NetScope</h1>

<p align="center">Run network diagnostics using only the Python standard library.</p>

<p align="center">Python 3.15+ · CLI · <a href="https://github.com/wqzx0">WQZX</a></p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#commands">Commands</a> ·
  <a href="#export-results">Export results</a> ·
  <a href="LICENSE">MIT license</a>
</p>

<p align="center"><img src="assets/screenshots/netscope-cli.webp" alt="NetScope help and sample results in Windows PowerShell"></p>

## Quick start

Use Python 3.15 or later. No pip packages are required.

```bash
git clone https://github.com/wqzx0/NetScope.git
cd NetScope
python main.py subnet 192.168.1.0/24
```

This first command runs offline. For this network, you should see **256 addresses** and **254 usable hosts**, from `192.168.1.1` through `192.168.1.254`.

If your system uses `python3` or the Windows `py` launcher, substitute it for `python` in the examples.

## Commands

Run `python main.py --help` for the full list or add `--help` after a command to see its options.

| Task | Command |
| --- | --- |
| Show local network details | `python main.py local` |
| Look up your public IP via ipify | `python main.py public-ip` |
| Calculate a subnet range | `python main.py subnet 192.168.1.0/24` |
| Resolve a hostname | `python main.py dns example.com` |
| Look up a hostname by IP | `python main.py rdns 127.0.0.1` |
| Check an HTTP response | `python main.py http https://example.com` |
| Review HTTP security headers | `python main.py headers https://example.com` |
| Inspect a TLS certificate | `python main.py ssl example.com` |
| Test local connectivity | `python main.py ping 127.0.0.1 -c 3` |
| Trace a network route | `python main.py trace <host>` |
| Check TCP ports and optional service banners | `python main.py scan --help` |

The `ping` and `trace` commands call system utilities. For route tracing, NetScope uses `tracert` on Windows and `traceroute` on other platforms.

## Export results

Use `-o` or `--output` to save a report. JSON is the default even if the filename ends in `.txt`. Choose `--format txt` for plain text.

```bash
python main.py subnet 192.168.1.0/24 -o subnet.json
python main.py subnet 192.168.1.0/24 -o subnet.txt --format txt
```

> [!NOTE]
> Only test systems you own or have permission to assess. Firewalls and network conditions can affect results. Review reports for private addresses and hostnames before sharing them.
