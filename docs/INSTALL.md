# Installing and running LogLens

This guide explains how to get LogLens, run it on the included sample file, and then run it on your own CSV log file. For an overview of what LogLens does, see the [project README](../README.md).

## Contents

1. [Before you begin](#before-you-begin)
2. [Step 1: Get the project files](#step-1-get-the-project-files)
3. [Step 2: Open a terminal in the repository root](#step-2-open-a-terminal-in-the-repository-root)
4. [Step 3: Run LogLens on the sample file](#step-3-run-loglens-on-the-sample-file)
5. [Step 4: Run LogLens on your own file](#step-4-run-loglens-on-your-own-file)
6. [Troubleshooting](#troubleshooting)
7. [Reporting a problem](#reporting-a-problem)

## Before you begin

You need:

- **Python 3.10 or newer.** LogLens uses only the Python standard library, so you do not need to install any packages with `pip`.
- **A terminal**, such as Terminal on macOS or Linux, or Command Prompt or PowerShell on Windows.

To check your Python version, run:

```bash
python --version
```

The output should show version 3.10 or newer, for example `Python 3.12.1`.

> [!NOTE]
> On some computers the Python command is `python3` or `py` instead of `python`. If `python` is not found or shows a version older than 3.10, try `python3 --version` or `py --version`. Use the command that works in every step of this guide.

## Step 1: Get the project files

Download a copy of this repository using **one** of these methods:

- **Download a ZIP file:** On the repository's GitHub page, select **Code** → **Download ZIP**, then extract (unzip) the downloaded file.
- **Clone with Git:** If you use Git, select **Code** on the repository page, copy the repository URL, and run `git clone` followed by that URL.

## Step 2: Open a terminal in the repository root

The *repository root* is the top-level folder of the project. It contains `loglens.py`, `README.md`, and the `data` and `docs` folders. You must run every LogLens command from this folder.

1. Open a terminal.
2. Change to the repository root with `cd`, replacing the example path with the location of your extracted or cloned folder:

   ```bash
   cd path/to/your-project-folder
   ```

3. Confirm that you are in the right place by listing the folder's contents (`ls` on macOS or Linux, `dir` on Windows). You should see `loglens.py` in the list.

## Step 3: Run LogLens on the sample file

Run LogLens on the included sample file to confirm that everything works:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

To count all records instead, leave out `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

If your output matches, LogLens is ready to use.

## Step 4: Run LogLens on your own file

1. Make sure your CSV file has a header row with these column names exactly: `timestamp`, `level`, and `message`.
2. Make sure each value in the `level` column is `INFO`, `WARN`, or `ERROR`, in uppercase.
3. Run LogLens with the path to your file. Replace `path/to/your-log.csv` with the real path:

   ```bash
   python loglens.py --file path/to/your-log.csv --level WARN
   ```

   - `--file` is **required**.
   - `--level` is **optional**. Use `INFO`, `WARN`, or `ERROR` in uppercase, or leave it out to count all records.

LogLens prints a single line, such as `Records matching WARN: 2`. It does not change your file.

To see all available options at any time, run:

```bash
python loglens.py --help
```

## Troubleshooting

| Message or symptom | Likely cause | What to do |
| --- | --- | --- |
| `command not found: python`, or Python is not recognized | Your system uses a different Python command, or Python is not installed. | Try `python3` or `py`. If none works, install Python 3.10 or newer. |
| `error: File not found: …` | The path after `--file` is wrong, or you are not in the repository root. | Check the spelling of the path. For the sample file, confirm that you completed [Step 2](#step-2-open-a-terminal-in-the-repository-root). |
| `error: the following arguments are required: --file` | The command is missing `--file`. | Add `--file` followed by the path to your CSV file. |
| `error: argument --level: invalid choice` | The level is misspelled or not in uppercase. | Use `INFO`, `WARN`, or `ERROR` exactly. |
| `error: CSV must contain timestamp, level, and message columns` | Your file's header row uses different column names. | Rename the header columns to `timestamp`, `level`, and `message`. |
| `can't open file '…loglens.py'` | You are not in the repository root. | Return to [Step 2](#step-2-open-a-terminal-in-the-repository-root). |

## Reporting a problem

If the troubleshooting steps do not help, open an issue in this repository and include:

- the exact command you ran
- the output you expected
- the full output or error message you received
- your operating system and Python version

> [!WARNING]
> Do not attach real log files to a public issue. Logs can contain private or sensitive information. Instead, create a small CSV file with made-up values that reproduces the problem.
