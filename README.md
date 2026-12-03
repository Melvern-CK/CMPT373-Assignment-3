# LogLens - find all your log problems fast

LogLens is a command-line tool that counts records in a CSV log file. It is used for developers, IT staff, customers, and anybody who has a computer. You can count all records or filter them by log level. It reads the input files without modifying it. It processes the data locally and does not upload it.

## Requirements and things

You need Python 3.10 or newer. It works on Windows, Mac, and Linux. No third-party packages are required. LogLens only uses the Python standard library

## Get started

First, get the project files from GitHub by selecting **Code -> Download ZIP**. Then extract the ZIP file. Open a terminal in the extracted repository folder, the folder that has `loglens.py`. Run LogLens with the included sample file:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   Depending on your computer, you may need to use `python3` or `py` instead of `python`.

The expected output is:

```text
Records matching ERROR: 2
```

## Using LogLens

The `--file` argument is required and specifies the path to a CSV file.

The `--level` argument is optional. To filter records, use one of these uppercase values: `INFO`, `WARN`, or `ERROR`.

If you want to count all records in the sample file, omit the `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

To see valid command-line options:

```bash
python loglens.py --help
```

## Input format

The input must be a CSV file that has these column headers:

```text
timestamp, level, message
```

The header names must be either of the above exactly. An example file is available at `data/sample_logs.csv`.

## Troubleshooting and support

If LogLens cannot find a file, check that you are running the command from the repository folder and that the file path is correct. If it reports a CSV error, check that the required column headers are present.

If you open a public GitHub issue, describe the problem and provide a sanitized, minimal example. Do not post private or sensitive log data.
