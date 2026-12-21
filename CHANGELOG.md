# Changelog

## v0.1.0 (unreleased)

The package is now **ipa3**, a maintained fork of
[ipapy](https://github.com/pettarin/ipapy). See
[Migrating from ipapy](https://prestonhager.github.io/ipapy/migrating/).

- Renamed the PyPI package and the import from `ipapy` to `ipa3`, and the command line tool to `ipa3`
- Fixed `IPAChar` objects being unhashable since v0.0.10, so they work in sets and as dict keys again
- Python 3.10 or later is required
- Packaging moved from `setup.py` to `pyproject.toml`
- New documentation site, built with MkDocs and published to GitHub Pages
- CI runs the tests on Python 3.10 to 3.14, and releases publish to PyPI with trusted publishing

## v0.0.11 (2026-12-21)

- Import MutableSequence and MutableMapping from collections.abc, so IPAString and Mapper work on Python 3.10 and later
- ipapy.__version__ now matches the package version
- Updated the IPAChar equality test for the operators added in v0.0.10

## v0.0.10 (2019-05-05)

- Added equality and inequality operators to IPAChar

## v0.0.9 (2019-05-05)

- Fix for Windows users when installing via PyPI

## v0.0.8 (2016-06-07)

- Added more IPA char aliases to filter_chars in IPAString
- Uppercase ARPABET symbols

## v0.0.7 (2016-06-04)

- Added filter_chars function to IPAString

## v0.0.6 (2016-05-28)

- Refactored Mapper
- Added ARPABETMapper
- Better data files

## v0.0.5 (2016-05-26)

- Added can_map_ipa_string to Mapper
- Fixed a bug in ASCIIMapper

## v0.0.4 (2016-05-24)

- Added cns_vwl_pstr and cns_vwl_pstr_long to IPAString

## v0.0.3 (2016-05-23)

- Added Mapper concept
- Refactored ASCIIIPA into ASCIIMapper

## v0.0.2 (2016-05-21)

- Generic data loading from files

## v0.0.1 (2016-05-19)

- Initial release
