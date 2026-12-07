# film-code-check

Validate a Sportscode-style film-tag XML export before you load it into an analysis pipeline.

[![Checks](https://github.com/bde-labs/film-code-check/actions/workflows/checks.yml/badge.svg)](https://github.com/bde-labs/film-code-check/actions/workflows/checks.yml) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue) ![Zero Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen) ![MIT License](https://img.shields.io/badge/license-MIT-green)

## Quickstart

Run directly with `uvx` or install with `pipx` (Python 3.9+, zero dependencies):

```sh
# Run without installing
uvx --from git+https://github.com/bde-labs/film-code-check film-code-check TAGS.xml

# Or install as a CLI command
pipx install git+https://github.com/bde-labs/film-code-check
film-code-check TAGS.xml

# Or clone the repository and run the module on the bundled synthetic samples
git clone https://github.com/bde-labs/film-code-check.git && cd film-code-check
python3 -B -m film_code_check.cli samples/valid.xml
bash check
```

Output of `python3 -B -m film_code_check.cli samples/valid.xml` (exit code 0):

```text
PASS: 3 instance(s)
```

Output of `python3 -B -m film_code_check.cli samples/broken-values.xml` (exit code 1):

```text
instance 1: start is not less than end
FAIL: 1 problem(s) in 1 instance(s)
```

## Usage and limits

Check one Sportscode-style film-tag XML file offline from this directory:

```sh
python3 -B -m film_code_check.cli samples/valid.xml
python3 -B -m film_code_check.cli - < samples/valid.xml
bash check
```

The structure comes from [kloppy's open-source documentation](https://kloppy.pysport.org/user-guide/loading-data/sportscode/) (BSD 3-Clause), not an official Hudl schema. This tool checks format only. It treats start equal to end as an error. It does not check periods. It refuses DOCTYPE and entity declarations even inside comments, and accepts only UTF-8 input. It has no video, Hudl, or kloppy integration.

## Contributing

Bug reports and rule ideas are welcome in [issues](https://github.com/bde-labs/film-code-check/issues). Questions and usage notes go in [discussions](https://github.com/bde-labs/film-code-check/discussions). Run `bash check` before you open a pull request; it runs the unit tests and the bundled samples.
