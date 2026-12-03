# LogLens - count records in CSV logs

LogLens is a command-line tool that counts records in a CSV log file. It is intended for undergraduate computing students and new technical interns who understand basic CSV files and have used a terminal, but have not used LogLens. You can count all records or filter them by log level. It reads the input file without modifying it. It processes the data locally and does not upload it.

## Requirements

You need Python 3.10 or newer. No third-party packages are required. LogLens only uses the Python standard library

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
timestamp,level,message
```

The file must contain all three column headers, spelled correctly as shown above. An example file is available at `data/sample_logs.csv`.

## Troubleshooting and support

If LogLens cannot find a file, check that you are running the command from the repository folder and that the file path is correct. If it reports a CSV error, check that the required column headers are present.

If you open a public GitHub issue, describe the problem and provide a sanitized, minimal example. Do not post private or sensitive log data.
