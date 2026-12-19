# tracemap 🗺️

[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Code style: ruff](https://img.shields.io/badge/code%20style-ruff-000000.svg)](https://github.com/astral-sh/ruff)

Modern traceroute visualization for the terminal — clean hop tables, a Textual TUI, and shareable HTML/SVG maps with GeoIP & ASN context.

| Interactive HTML map | Terminal TUI |
| --- | --- |
| ![HTML Map - Interactive Leaflet.js with hop markers and RTT color coding](https://raw.githubusercontent.com/adwantg/tracemap/main/docs/screenshots/html_map.png) | ![TUI Interface - Live terminal UI with map, hop table, and metadata](https://raw.githubusercontent.com/adwantg/tracemap/main/docs/screenshots/tui.png) |

## Install

> Requires **Python 3.10+** and a system `traceroute` binary (`sudo apt install traceroute` on Debian/Ubuntu; macOS includes it).

```bash
# uv (recommended)
uv tool install tracemap

# pip
pip install tracemap

# run without installing
uvx tracemap trace google.com
```

Optional extras: `tracemap[geoip]` (local MaxMind DB), `tracemap[asn]` (local ASN), `tracemap[all]`.

## Quick start

```bash
tracemap doctor                  # check prerequisites
tracemap trace google.com        # trace + save .tracemap/trace.json & trace.html
open .tracemap/trace.html        # view the interactive map (xdg-open on Linux)
```

```text
╭───┬──────────────┬────────────────────┬────────┬──────┬──────────────────┬───────────────╮
│ # │ IP           │ Host               │ RTT    │ Loss │ ASN              │ Location      │
├───┼──────────────┼────────────────────┼────────┼──────┼──────────────────┼───────────────┤
│ 1 │ 10.0.0.1     │ router.local       │ 3.2 ms │ 0%   │                  │               │
│ 2 │ 68.85.101.1  │ po-311-ar01...     │ 12 ms  │ 0%   │ AS7922 (Comcast) │ San Jose, US  │
│ 9 │ 142.251.46.1 │ sfo03s42-in-f14... │ 18.7ms │ 0%   │ AS15169 (Google) │ San Francisco │
╰───┴──────────────┴────────────────────┴────────┴──────┴──────────────────┴───────────────╯
```

## Usage

```bash
# Trace
tracemap trace <host>                        # UDP trace (default)
tracemap trace <host> --open                 # trace and open the interactive map
tracemap trace <host> -P tcp --asn           # TCP + ASN lookup
sudo tracemap trace <host> -P icmp           # ICMP (raw sockets need sudo)
tracemap trace <host> --profile private      # no external lookups, redact IPs
tracemap trace <host> --profile offline --geoip-mmdb ~/GeoLite2-City.mmdb

# Monitor, replay, compare
tracemap watch <host> --interval 30          # continuous monitoring
tracemap replay .tracemap/trace.json         # replay a saved trace
tracemap tui .tracemap/trace.json            # interactive TUI
tracemap diff morning.json evening.json      # compare two routes

# Export & inspect
tracemap export trace.json -f html -o map.html
tracemap export trace.json -f md   -o report.md
tracemap stats .tracemap/trace.json
tracemap cache stats
```

Common `trace` options: `-m/--max-hops`, `-w/--timeout`, `-q/--probes`, `-P/--protocol`, `--asn`, `--profile {default,offline,private,fast}`, `--api/--no-api`, `--redact`, `--paris`, `--discover-paths`, `-o/--out`. Run `tracemap trace --help` for the full list.

## Notes

- **Permissions:** UDP usually works without root; `-P icmp` and `-P tcp` typically need `sudo`. `--paris` uses UDP.
- **GeoIP:** real-time API lookups by default (ip-api.com → ipapi.co), with local MMDB/mock fallback. Use `--profile offline` for local-only lookups, or `--profile private` / `--no-api --redact` to avoid external calls and redact output.

## Development

```bash
git clone https://github.com/adwantg/tracemap.git
cd tracemap
uv sync --extra dev   # or: pip install -e '.[dev]'
uv run pytest
```

## License

[MIT](LICENSE)
