# ipa3

**ipa3** is a Python library for working with International Phonetic Alphabet (IPA) strings.
It can:

- check whether a Unicode string is valid IPA, and find or remove the characters that are not;
- split a string into IPA characters, with each one described by its phonetic features
  (for example *voiceless palato-alveolar sibilant-affricate consonant*);
- compare characters and strings by what they mean rather than how they are encoded,
  so `ʧ`, `tʃ` and `t͡ʃ` all count as the same sound;
- convert IPA to the Kirshenbaum and ARPABET ASCII notations;
- do all of this from the command line with the `ipa3` command.

It has no dependencies and runs on Python 3.10 and later.

```python
from ipa3.ipastring import IPAString

word = IPAString(unicode_string="əˈkiːn æˌkænˈθɑ.lə.d͡ʒi")
print(word.consonants)   # knknθld͡ʒ
print(word.vowels)       # əiææɑəi
```

## About this fork

ipa3 is a maintained fork of [ipapy](https://github.com/pettarin/ipapy) by Alberto Pettarin,
whose last release was 0.0.9 in 2019. The fork fixes ipapy on Python 3.10 and later,
adds equality operators to IPA characters, and publishes to PyPI as `ipa3`.
The import name is `ipa3` too. If you are coming from ipapy, see
[Migrating from ipapy](migrating.md).

## Where to go next

- [Installation](installation.md)
- [IPA characters](guide/ipachar.md) and [IPA strings](guide/ipastring.md)
- [ASCII mappers](guide/mappers.md) for Kirshenbaum and ARPABET
- [The command line tool](guide/cli.md)
- [API reference](api.md)
