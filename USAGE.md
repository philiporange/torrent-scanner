# torrent_scanner Usage Guide

Practical reference for the `torrent_scanner` CLI and Python API.

## Installation & Invocation

Requires Python 3.9+.

```bash
# Install package and `torrent-scanner` console script
pip install -e .

# Or install dependencies only (includes optional tqdm)
pip install -r requirements.txt
```

Ways to invoke the CLI:

```bash
# Installed console script (defined in pyproject.toml)
torrent-scanner <command> [options]

# Direct script execution from the repository root
python torrent_scanner.py <command> [options]
```

## Global Storage Paths

By default, `torrent_scanner` stores its SQLite database and embedded Redis file under `~/.torrent_scanner/`:

- SQLite database: `~/.torrent_scanner/torrents.db`
- Embedded Redis database: `~/.torrent_scanner/redis.db`

Override them globally on the CLI before the subcommand:

```bash
torrent-scanner --db /custom/torrents.db --redis /custom/redis.db stats
```

Or pass `Path` objects to `TorrentScanner`:

```python
from pathlib import Path
from torrent_scanner import TorrentScanner

scanner = TorrentScanner(
    db_path=Path("/custom/torrents.db"),
    redis_path=Path("/custom/redis.db"),
)
```

Parent directories for `db_path` and `redis_path` are created automatically.

## CLI Reference

General syntax:

```text
torrent-scanner [--db PATH] [--redis PATH] <command> [command-options]
```

### Indexing & Matching Commands

#### `index`

Scan directories recursively for `.torrent` files and index them into SQLite and Redis.

```bash
torrent-scanner index PATH [PATH ...] [-q | --quiet]
```

- `PATH`: One or more directories to scan for `.torrent` files.
- `-q, --quiet`: Suppress progress and summary output.

Example:

```bash
torrent-scanner index ~/Downloads/torrents ~/backup/torrents
# Processed 1250 torrents, 47 new
```

#### `match`

Scan directories for on-disk data matching indexed torrents.

```bash
torrent-scanner match PATH [PATH ...] [-o FILE | --output FILE] [-q | --quiet]
```

- `PATH`: One or more directories to scan for downloaded data.
- `-o, --output FILE`: Write matched records to `FILE` (JSONL if filename ends with `.jsonl`, otherwise pretty-printed JSON).
- `-q, --quiet`: Suppress progress and summary output.

Example:

```bash
torrent-scanner match ~/Downloads ~/Media -o matches.jsonl
```

#### `update`

Run `index` followed by `match` on the same set of directories.

```bash
torrent-scanner update PATH [PATH ...] [-o FILE | --output FILE] [-q | --quiet]
```

- `PATH`: One or more directories to scan for both `.torrent` files and downloaded data.
- `-o, --output FILE`: Write matched records to `FILE` (JSONL if `.jsonl`, otherwise JSON).
- `-q, --quiet`: Suppress progress and summary output.

Example:

```bash
torrent-scanner update ~/Downloads -o matches.json
# Indexed 23 new torrents
# Found 1005 matches
# Exported matches to matches.json
```

### Query Commands

#### `check`

Check whether a torrent has at least one recorded on-disk match.

```bash
torrent-scanner check TORRENT [-v | --verbose]
```

- `TORRENT`: 40-character hexadecimal `info_hash` or path to a `.torrent` file.
- `-v, --verbose`: Print all matched data locations when downloaded.
- Exit codes: `0` if matched, `1` if not matched.

Examples:

```bash
torrent-scanner check 1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b
torrent-scanner check /path/to/file.torrent --verbose
```

Use in shell scripts:

```bash
if torrent-scanner check "$INFO_HASH" >/dev/null; then
    echo "Already downloaded"
else
    echo "Not downloaded"
fi
```

#### `locate`

Print filesystem paths where a torrent's data was matched.

```bash
torrent-scanner locate TORRENT [-f {lines,json} | --format {lines,json}]
```

- `TORRENT`: 40-character hex `info_hash` or path to a `.torrent` file.
- `-f, --format`: `lines` (default, one path per line) or `json` (JSON array of path strings).
- Exit codes: `0` if at least one location is found, `1` if not found (`Not found` printed to stderr).

Examples:

```bash
torrent-scanner locate 1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b
torrent-scanner locate /path/to/file.torrent --format json
```

#### `identify`

Find which indexed torrent a matched data file or directory belongs to.

```bash
torrent-scanner identify PATH [-f {simple,json} | --format {simple,json}]
```

- `PATH`: Path to a data file or directory (resolved before lookup).
- `-f, --format`: `simple` (default, human-readable lines) or `json` (JSON object, or `null` when unmatched).
- Exit codes: `0` if matched, `1` if no torrent matches that path.

Examples:

```bash
torrent-scanner identify ~/Downloads/ubuntu-20.04.iso
torrent-scanner identify ~/Downloads/ubuntu-20.04.iso --format json
```

### Listing & Database Commands

#### `list`

List torrents in the database.

```bash
torrent-scanner list [--filter {all,matched,unmatched}] [--format {table,json,jsonl,info-hash}] [-o FILE | --output FILE]
```

- `--filter`: `all` (default), `matched`, or `unmatched`.
- `--format`: `table` (default), `json`, `jsonl`, or `info-hash` (one 40-char hash per line).
- `-o, --output FILE`: Write output to `FILE` instead of stdout (applies to `json`, `jsonl`, and `info-hash`).

Examples:

```bash
torrent-scanner list --filter matched
torrent-scanner list --filter unmatched --format info-hash -o unmatched_hashes.txt
torrent-scanner list --filter all --format json -o all_torrents.json
```

#### `stats`

Display database statistics.

```bash
torrent-scanner stats [--json]
```

- `--json`: Output statistics as a JSON object.

JSON fields:

```json
{
  "total_torrents": 1250,
  "matched_torrents": 980,
  "unmatched_torrents": 270,
  "total_matches": 1150,
  "single_file_torrents": 450,
  "multi_file_torrents": 800,
  "total_size_bytes": 5497558138880
}
```

#### `export`

Export database records to a file.

```bash
torrent-scanner export --output FILE [--format {json,jsonl,csv}] [--matches-only]
```

- `-o, --output FILE` (required): Destination file path.
- `--format`: `json` (default), `jsonl`, or `csv`.
- `--matches-only`: Export matched torrents with their `matches` path lists (from `export_matches()`) instead of all torrents (from `list_torrents("all")`).

Examples:

```bash
torrent-scanner export --format json -o backup.json
torrent-scanner export --format jsonl -o matched.jsonl --matches-only
torrent-scanner export --format csv -o torrents.csv
```

#### `reset`

Drop and recreate all SQLite tables, and delete the Redis database file if it exists.

```bash
torrent-scanner reset [--confirm]
```

- `--confirm`: Skip the interactive `[y/N]` confirmation prompt.

## Python API Reference

All high-level symbols are exported from `torrent_scanner`.

### `TorrentScanner`

```python
from pathlib import Path
from torrent_scanner import TorrentScanner

scanner = TorrentScanner(
    db_path: Optional[Path] = None,
    redis_path: Optional[Path] = None,
)
```

Pass `Path` instances (not `str`) for `db_path`, `redis_path`, and directory lists.

#### Methods

| Method | Signature | Returns |
|---|---|---|
| `index_torrents` | `(directories: List[Path], quiet: bool = True)` | `{'processed': int, 'new': int}` |
| `find_matches` | `(directories: List[Path], quiet: bool = True)` | `List[Dict[str, Any]]` (matched torrents with `matches` paths) |
| `update` | `(directories: List[Path], quiet: bool = True)` | `{'indexed': {'processed': int, 'new': int}, 'matches': List[Dict], 'match_count': int}` |
| `is_downloaded` | `(info_hash: str)` | `bool` (also accepts a `.torrent` file path) |
| `get_data_locations` | `(info_hash: str)` | `List[Path]` (also accepts a `.torrent` file path) |
| `get_torrent_info` | `(identifier: str)` | `Optional[Dict[str, Any]]` (by 40-char `info_hash` or `.torrent` file path) |
| `check_directory` | `(directory: Path)` | `List[Dict[str, Any]]` (exact match, or torrents whose match path is a parent or child of `directory`) |
| `list_torrents` | `(filter_type: str = "all")` | `List[Dict[str, Any]]` (`"all"`, `"matched"`, or `"unmatched"`) |
| `get_statistics` | `()` | `Dict[str, Any]` (same keys as `stats --json`) |
| `export_matches` | `()` | `List[Dict[str, Any]]` (all matched torrents with `matches` paths and `first_seen_ts`) |

#### Return Shapes

`find_matches()` / `export_matches()` item:

```python
{
    'info_hash': str,
    'torrent_path': str,
    'name': str,
    'name_hash': str,
    'structure_hash': Optional[str],
    'is_multi': bool,
    'total_length': int,
    'created_unix': Optional[int],
    'created_by': Optional[str],
    'comment': Optional[str],
    'matches': List[str],
    'first_seen_ts': Optional[int],
}
```

`get_torrent_info()` item:

```python
{
    'info_hash': str,
    'name': str,
    'total_length': int,
    'is_multi': bool,
    'torrent_path': str,
    'matches': List[str],
    'created_unix': Optional[int],
    'created_by': Optional[str],
    'comment': Optional[str],
}
```

`list_torrents()` items:
- `"all"`: `info_hash`, `torrent_path`, `name`, `is_multi`, `total_length`, `created_unix`, `created_by`, `comment`, `added_ts`, `match_count`
- `"matched"`: `info_hash`, `torrent_path`, `name`, `is_multi`, `total_length`, `match_count`
- `"unmatched"`: `info_hash`, `torrent_path`, `name`, `is_multi`, `total_length`, `created_unix`, `added_ts`

### Convenience Functions

```python
from pathlib import Path
from torrent_scanner import quick_check, quick_locate, quick_identify

quick_check(info_hash: str, db_path: Optional[Path] = None) -> bool
quick_locate(info_hash: str, db_path: Optional[Path] = None) -> List[Path]
quick_identify(data_path: Path, db_path: Optional[Path] = None) -> Optional[Dict[str, Any]]
```

`quick_identify()` returns `None` or:

```python
{
    'info_hash': str,
    'torrent_path': str,
    'name': str,
    'is_multi': bool,
    'total_length': int,
}
```

### Low-Level Exports

`torrent_scanner` also exports lower-level building blocks for custom workflows:

- **Models & DB queries** (`torrent_scanner.models`): `Torrent`, `TorrentFile`, `Match`, `clean_database`, `fetch_all_torrents`, `fetch_matched_torrents`, `fetch_unmatched_torrents`, `get_data_paths_for_torrent`, `get_torrent_for_data_path`, `get_all_matches_dict`
- **Parsing** (`torrent_scanner.bencode`, `torrent_scanner.torrent`): `BencodeError`, `bdecode_with_info_span`, `TorrentMeta`, `parse_torrent`
- **Filesystem** (`torrent_scanner.filesystem`): `iter_torrent_files`, `compute_structure_hash_for_dir`, `compute_name_hash_for_file`
- **Scanner** (`torrent_scanner.scanner`): `ScanConfig`, `scan`, `scan_torrents`, `scan_files`, `get_info`

## Examples

### Index, Match, and Query

```python
from pathlib import Path
from torrent_scanner import TorrentScanner

scanner = TorrentScanner()

result = scanner.update([Path("/path/to/downloads")], quiet=False)
print(f"New torrents: {result['indexed']['new']}, matches: {result['match_count']}")

for torrent in scanner.list_torrents("unmatched"):
    size_gb = torrent["total_length"] / (1024 ** 3)
    print(f"Missing: {torrent['name']} ({size_gb:.2f} GB)")
```

### Find Duplicate Data Locations

```python
from torrent_scanner import TorrentScanner

scanner = TorrentScanner()
for torrent in scanner.list_torrents("matched"):
    if torrent["match_count"] > 1:
        locations = scanner.get_data_locations(torrent["info_hash"])
        print(f"{torrent['name']}:")
        for loc in locations:
            print(f"  - {loc}")
```

### Check Which Torrents Live Under a Directory

```python
from pathlib import Path
from torrent_scanner import TorrentScanner

scanner = TorrentScanner()
hits = scanner.check_directory(Path("/path/to/downloads"))
for hit in hits:
    print(hit["name"], "->", hit.get("match_path", "/path/to/downloads"))
```

### End-to-End Demo Script

The repository includes an executable walkthrough that creates temporary sample torrents and data:

```bash
python example.py
```

## Database & Redis Schema

### SQLite Tables

- `Torrent`: `info_hash` (unique, 40-char SHA-1), `torrent_path` (unique), `name`, `name_hash` (SHA-256), `structure_hash` (SHA-256 for multi-file torrents, nullable), `is_multi`, `total_length`, `created_unix`, `created_by`, `comment`, `added_ts`.
- `TorrentFile`: `torrent` (FK), `file_index`, `path`, `length`, `file_hash` (SHA-256 of `"relative_path\tsize"`). Unique on `(torrent, file_index)`.
- `Match`: `torrent` (FK), `data_path` (resolved absolute path), `first_seen_ts`. Unique on `(torrent, data_path)`.

SQLite is initialized with `journal_mode=WAL` and `synchronous=NORMAL`.

### Redis Keys

- `name:<name_hash>` — Set of `info_hash` values sharing that torrent name.
- `file:<file_hash>` — Set of `info_hash` values containing a file with that `"relative_path\tsize"` hash.
- `filecount:<info_hash>` — Expected number of files in the torrent.
- `info:<info_hash>` — JSON object with `name` and `is_multi`.
- `matched:<info_hash>` — Set of resolved matched data paths.

## Troubleshooting

### `redislite is required`

Install `redislite`:

```bash
pip install redislite
```

### `AttributeError: 'str' object has no attribute 'parent'` or `'rglob'`

Pass `pathlib.Path` objects to `TorrentScanner(db_path=..., redis_path=...)` and to `index_torrents`, `find_matches`, `update`, and `check_directory`.

### Data exists on disk but is not matched

- Multi-file matching requires the directory name to match the torrent's `name` field, and every file in the torrent to exist at the expected relative path with the exact byte size.
- Single-file matching checks files directly inside the given scan directories (not nested subdirectories) by exact filename and byte size.
- Symbolic links are skipped during scanning.

### Database is locked

SQLite uses WAL mode; concurrent writers to the same database file can contend. Use separate `--db` / `--redis` paths if running independent instances concurrently.

### Resetting corrupted or stale state

```bash
torrent-scanner reset --confirm
```
