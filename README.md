# LogLens

LogLens is a command-line Python script that counts the records in a CSV log file, either in total or for one log level (`INFO`, `WARN`, or `ERROR`).

## Contents

- [What LogLens does](#what-loglens-does)
- [Who this guide is for](#who-this-guide-is-for)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Command-line options](#command-line-options)
- [Input file format](#input-file-format)
- [Getting help](#getting-help)

## What LogLens does

LogLens reads a CSV log file and prints how many records it contains. You can count every record or only the records at one level.

LogLens:

- **runs locally.** It does not upload, transmit, or store your data anywhere else.
- **only reads the input file.** It does not repair, rewrite, or otherwise change it.
- **counts records; it does not diagnose problems.** It reports how many records match a level, not why something failed.

## Who this guide is for

This documentation is written for computing students and new technical interns who understand basic CSV files and have used a terminal, but have not used LogLens before. No knowledge of this repository is assumed.

## Requirements

- **Python 3.10 or newer**
- No other software. LogLens uses only the Python standard library, so there is nothing to install with `pip`.

For step-by-step setup instructions, including how to check your Python version and how to find the repository root, see the [installation and usage guide](docs/INSTALL.md).

## Quick start

From the repository root (the folder that contains `loglens.py`), run LogLens on the included sample file:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

> [!NOTE]
> On some computers the Python command is `python3` or `py` instead of `python`. Use whichever one runs Python 3.10 or newer on your system.

To count all records, omit `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

```text
Records matching ALL: 6
```

## Command-line options

| Option | Required? | Description |
| --- | --- | --- |
| `--file FILE` | Yes | Path to the CSV log file to read. |
| `--level LEVEL` | No | Count only records with this level: `INFO`, `WARN`, or `ERROR` (uppercase). If omitted, LogLens counts all records. |
| `--help` | No | Show the available options and exit. |

## Input file format

The input must be a CSV file whose header row contains these column names exactly:

| Column | Contents |
| --- | --- |
| `timestamp` | When the event happened |
| `level` | `INFO`, `WARN`, or `ERROR` (uppercase) |
| `message` | A description of the event |

For a working example, see the [sample log file](data/sample_logs.csv):

```csv
timestamp,level,message
2026-01-03T09:00:00Z,INFO,Startup complete
2026-01-03T09:05:00Z,WARN,Memory usage high
2026-01-03T09:10:00Z,ERROR,Connection lost
```

## Getting help

1. Check the [troubleshooting section of the installation guide](docs/INSTALL.md#troubleshooting).
2. If the problem remains, open an issue in this repository. Describe the command you ran, the output you expected, and the output you received.

> [!WARNING]
> Log files can contain private or sensitive information. Do not attach real log data to a public issue. Instead, share a small, sanitized example that reproduces the problem.
