# torrent_scanner

A local utility to index `.torrent` files and match them against on-disk folders and files. It provides both a high-level Python API and a command-line interface.

## Features

- **High-level Python API** - `TorrentScanner` class and convenience functions for library integration
- **Command-line interface** - Subcommands for indexing, matching, querying, listing, stats, export, and reset
- **BEP-3 torrent parsing** - Computes canonical SHA-1 info hashes directly from the bencoded `info` dictionary byte span
- **SQLite persistence** - Stores torrents, per-file entries, and matches via Peewee ORM
- **Embedded Redis indexing** - Uses `redislite` for fast name-hash and file-hash lookups
- **Single-file and multi-file matching** - Matches directories by name and complete file sets (including merged folders), and root-level single files by name and size
- **Safe scanning** - Skips symlinks and ignores unreadable paths during filesystem traversal
- **Multiple output formats** - Supports table, JSON, JSONL, CSV, and info-hash list outputs

## Installation

Requires Python 3.9+.

Install as a package (exposes the `torrent-scanner` CLI command):

```bash
pip install -e .
```

Or install dependencies directly and run via `python torrent_scanner.py`:

```bash
pip install -r requirements.txt
```

Core dependencies: `peewee>=3.17.0`, `redislite>=6.0.0`. `requirements.txt` also includes `tqdm>=4.66.0` for optional CLI progress bars.

## Quick Start

### Command Line

```bash
# Index .torrent files
torrent-scanner index /path/to/torrents

# Find matching on-disk data
torrent-scanner match /path/to/data

# Full scan (index + match)
torrent-scanner update /path/to/downloads

# Check if a torrent is downloaded (exit code 0 if found, 1 otherwise)
torrent-scanner check abc123def456789abcdef0123456789abcdef01

# Find where torrent data is stored
torrent-scanner locate abc123def456789abcdef0123456789abcdef01

# Show database statistics
torrent-scanner stats

# List matched torrents
torrent-scanner list --filter matched
```

If you did not install the package entry point, substitute `python torrent_scanner.py` for `torrent-scanner`.

### Python API

```python
from pathlib import Path
from torrent_scanner import TorrentScanner, quick_check, quick_locate

scanner = TorrentScanner()

# Index .torrent files
scanner.index_torrents([Path("/path/to/torrents")])

# Find matching data
matches = scanner.find_matches([Path("/path/to/data")])

# Check if a specific torrent is downloaded
info_hash = "abc123def456789abcdef0123456789abcdef01"
if scanner.is_downloaded(info_hash):
    locations = scanner.get_data_locations(info_hash)
    print(f"Found at: {locations}")

# One-off convenience functions
if quick_check(info_hash):
    print("Downloaded at:", quick_locate(info_hash))
```

## How It Works

1. **Torrent Parsing**: Decodes bencoded `.torrent` files while tracking the byte span of the `info` dictionary to compute the SHA-1 `info_hash`. Extracts the torrent name, SHA-256 `name_hash`, file list, total length, multi-file `structure_hash`, and optional metadata (`creation date`, `created by`, `comment`).
2. **Database Storage**: Stores `Torrent`, `TorrentFile`, and `Match` records in SQLite (WAL mode) via Peewee ORM. Defaults to `~/.torrent_scanner/torrents.db`.
3. **Redis Indexing & Matching**: Indexes `name:<name_hash>`, `file:<file_hash>`, `filecount:<info_hash>`, and `info:<info_hash>` in embedded Redis (`~/.torrent_scanner/redis.db`). During matching, directories whose name matches an indexed torrent are checked to verify every expected `(relative_path, size)` file hash is present; root-level files in scan directories are checked against single-file torrents.

## Project Structure

```text
./
├── torrent_scanner.py            # Standalone CLI entry script
├── pyproject.toml                # Package metadata and `torrent-scanner` entry point
├── requirements.txt              # Runtime dependencies
├── requirements-test.txt         # Test dependencies
├── example.py                    # End-to-end API and CLI walkthrough
├── run_tests.py                  # Pytest runner script
├── torrent_scanner/
│   ├── __init__.py               # Package exports and version
│   ├── api.py                    # High-level TorrentScanner API and quick_* helpers
│   ├── cli.py                    # CLI subcommands and argument parser
│   ├── scanner.py                # Core indexing and matching orchestration
│   ├── torrent.py                # Torrent metadata parsing and persistence
│   ├── bencode.py                # BEP-3 bencode decoder with info-span tracking
│   ├── filesystem.py             # Directory traversal and hash utilities
│   └── models.py                 # Peewee ORM models and query helpers
└── tests/                        # Pytest test suite
```

## Development

Run the test suite:

```bash
./run_tests.py
```

Run a specific test file:

```bash
python -m pytest tests/test_new_api.py -v
```

See [USAGE.md](USAGE.md) for the complete CLI reference, Python API documentation, output schemas, and troubleshooting.
