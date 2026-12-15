# NetScope

![Python](https://img.shields.io/badge/Python-3.15%2B-555555) ![Type](https://img.shields.io/badge/Type-CLI-555555)

A compact Python command-line toolkit for network diagnostics and authorized defensive checks. Developed by [wqzx0](https://github.com/wqzx0).

## Features

- TCP port checks and optional service banners
- DNS and reverse DNS, HTTP status and security headers
- TLS certificates, ping, traceroute and network information
- Subnet calculations and text/JSON exports

## Quick start

Recommended interpreter: Python 3.15.3 (`.python-version`).

Requires Python 3.15+; standard library only. Ping and traceroute also depend on platform utilities.

```bash
git clone https://github.com/wqzx0/NetScope.git
cd NetScope
```

## Usage

```bash
python main.py dns example.com
python main.py ssl example.com
python main.py headers https://example.com
python main.py subnet 192.168.1.0/24
python main.py --help
```

## Limitations and responsible use

For educational and authorized defensive use only. This is a focused utility, not a replacement for a comprehensive security review. Results depend on network conditions, operating-system permissions and firewalls. Protect exported network information.

## Preview

![NetScope command overview](assets/screenshots/help.png)

![NetScope TCP port scan output](assets/screenshots/scan.png)

Screenshots by @wxwreak.

[MIT License](LICENSE)
