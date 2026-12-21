# ipa3

[![CI](https://github.com/PrestonHager/ipapy/actions/workflows/ci.yml/badge.svg)](https://github.com/PrestonHager/ipapy/actions/workflows/ci.yml)
[![PyPI](https://img.shields.io/pypi/v/ipa3)](https://pypi.org/project/ipa3/)
[![Python](https://img.shields.io/pypi/pyversions/ipa3)](https://pypi.org/project/ipa3/)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

**ipa3** is a Python library for working with International Phonetic Alphabet (IPA)
strings. It checks and cleans IPA text, describes each character by its phonetic
features, compares characters and strings by meaning, and converts IPA to the
Kirshenbaum and ARPABET ASCII notations.

ipa3 is a maintained fork of [ipapy](https://github.com/pettarin/ipapy) by Alberto
Pettarin. It runs on Python 3.10 and later and has no dependencies.

**Documentation:** <https://prestonhager.github.io/ipapy/>

## Install

```bash
pip install ipa3
```

## Quick start

```python
from ipa3 import UNICODE_TO_IPA, is_valid_ipa
from ipa3.ipastring import IPAString
from ipa3.kirshenbaummapper import KirshenbaumMapper

is_valid_ipa("əˈkiːn")                 # True
is_valid_ipa("LoL")                    # False

c = UNICODE_TO_IPA["ʧ"]
c.name                                  # 'voiceless palato-alveolar sibilant-affricate consonant'
c == UNICODE_TO_IPA["t͡ʃ"]              # True

word = IPAString(unicode_string="əˈkiːn æˌkænˈθɑ.lə.d͡ʒi")
len(word)                              # 21
str(word.consonants)                   # 'knknθld͡ʒ'
str(word.vowels)                       # 'əiææɑəi'

KirshenbaumMapper().map_ipa_string(word)
# "@'ki:n#&,k&n'TA#l@#dZi"
```

From the command line:

```console
$ ipa3 chars "eʧiu"
'e'	close-mid front unrounded vowel (U+0065)
't͡ʃ'	voiceless palato-alveolar sibilant-affricate consonant (U+0074 U+0361 U+0283)
'i'	close front unrounded vowel (U+0069)
'u'	close back rounded vowel (U+0075)

$ ipa3 u2a "eʧiu" --separator " "
EH CH IH UW
```

See the [guide](https://prestonhager.github.io/ipapy/guide/ipachar/) for the full tour.

## Coming from ipapy?

Install `ipa3` instead of `ipapy` and change `ipapy` to `ipa3` in your imports. Nothing
else is renamed. The [migration guide](https://prestonhager.github.io/ipapy/migrating/)
lists the behaviour changes since ipapy 0.0.9.

## Development

```bash
git clone https://github.com/PrestonHager/ipapy.git
cd ipapy
python -m pip install -e ".[test,docs]"
python -m pytest
mkdocs serve
```

To release, bump `__version__` in `ipa3/__init__.py`, add the version to `CHANGELOG.md`,
then publish a GitHub release tagged `v<version>` (for example `v0.1.0`). The publish
workflow builds the package and uploads it to PyPI.

## License

MIT. See [LICENSE](LICENSE). The original ipapy is copyright Alberto Pettarin.

## Acknowledgments

- Alberto Pettarin wrote ipapy.
- Bram Vanroy fixed `setup.py` for Windows users in ipapy.
