# How to install LogLens and use it

LogLens ia Python script that counts records in a CSV log file. These instructions are for everyone. They explain how to get the files and run the included example.

## Things you need

* Python 3.10 or newer.
* A terminal and basic familiarity with CSV files.
* A network connection to download the repository.

LogLens uses the Python standard library, so you do not need to install any packages with `pip`. The program processes files locally and does not upload or modify them.

To check your Python version, run:

```bash
python --version
```

Depending on your computer, you may need to use `python3` or `py` instead of `python` in the commands below.

## Getting the program

1. Open the LogLens repository on GitHub.
2. Select **Code -> Download ZIP**.
3. Extract the downloaded ZIP file.
4. Open a terminal in the extracted repository folder. This is the folder containing `loglens.py`, `data`, and `docs`.

## Running the sample file

From the repository folder, run:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

The expected output is:

```text
Records matching ERROR: 2
```

The `--file` argument specifies the CSV file. The optional `--level` argument filters records by log level. Its accepted values are `INFO`, `WARN`, and `ERROR`; use uppercase letters.

To count all records, omit `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

The expected output is:

```text
Records matching ALL: 6
```

## Use your own CSV file

Your CSV file must have a header row containing these column names, spelled exactly as shown:

```text
timestamp,level,message
```

Run LogLens with the path to your file. Replace `path/to/your-log.csv` with the actual path:

```bash
python loglens.py --file "path/to/your-log.csv" --level ERROR
```

To see the available options, run:

```bash
python loglens.py --help
```

## Troubleshooting

- **File not found:** Check that the file path is correct and that you are running the command from the repository folder.
- **CSV column error:** Check that the file contains all three required headers: `timestamp`, `level`, and `message`.
- **Invalid log level:** Use `INFO`, `WARN`, or `ERROR` in uppercase.
- **Cannot read file:** Check that you have permission to read the file.

If you open a public GitHub issue, describe the problem and provide a sanitized, minimal example. Do not post private or sensitive log data.
