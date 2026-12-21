# IPA strings

An `IPAString` is a list of [`IPAChar`](ipachar.md) objects. It behaves like a mutable
sequence: you can index, slice, append, extend, concatenate and iterate over it.

## Checking and cleaning Unicode text

The helpers in the top-level `ipa3` module work on plain Unicode strings:

```python
from ipa3 import is_valid_ipa, invalid_ipa_characters, remove_invalid_ipa_characters

is_valid_ipa("əˈkiːn")      # True
is_valid_ipa("LoL")         # False: capital L is not IPA

invalid_ipa_characters("LoL")       # {'L'}
remove_invalid_ipa_characters("/eʧiu/")
# ['e', 'ʧ', 'i', 'u']   (a list of IPA substrings, not a str)

remove_invalid_ipa_characters("LoL", return_invalid=True)
# (['o'], ['L', 'L'])
```

## Building an IPAString

From a Unicode string:

```python
from ipa3.ipastring import IPAString

word = IPAString(unicode_string="əˈkiːn æˌkænˈθɑ.lə.d͡ʒi")
print(word)        # əˈkiːn æˌkænˈθɑ.lə.d͡ʒi
len(word)          # 21: d͡ʒ counts as one character
```

The string must be valid IPA, or `IPAString` raises `ValueError`. Pass `ignore=True` to
skip characters that are not IPA:

```python
IPAString(unicode_string="LoL")               # ValueError
IPAString(unicode_string="LoL", ignore=True)  # o
```

By default the parser is greedy: it reads `t͡ʃ` as one affricate. With
`single_char_parsing=True` it reads one Unicode code point at a time instead.

From a list of characters:

```python
from ipa3 import UNICODE_TO_IPA as U

s = IPAString(ipa_chars=[U["β"], U["e"], U["t͡ʃ"], U["a"]])
s.append(U["a"])
s.extend(word)
both = word + s
```

## Filtering

Properties return a new `IPAString` with only some kinds of character:

| Property | Keeps |
| --- | --- |
| `consonants` | consonants |
| `vowels` | vowels |
| `letters` / `cns_vwl` | consonants and vowels |
| `cns_vwl_pstr` | … and primary stress |
| `cns_vwl_pstr_long` | … and primary stress and long marks |
| `cns_vwl_str` | … and all stress marks |
| `cns_vwl_str_len` | … and stress and length marks |
| `cns_vwl_str_len_wb` | … and word breaks |
| `cns_vwl_str_len_wb_sb` | … and syllable breaks |

```python
print(word.consonants)           # knknθld͡ʒ
print(word.vowels)               # əiææɑəi
print(word.cns_vwl_str_len_wb)   # əˈkiːn æˌkænˈθɑləd͡ʒi
```

To see what each character is:

```python
for c in IPAString(unicode_string="aʧe"):
    print(c, c.name)
# a  open front unrounded vowel
# t͡ʃ voiceless palato-alveolar sibilant-affricate consonant
# e  close-mid front unrounded vowel
```

## Comparing strings

`==` on two `IPAString` objects compares identity. To compare by meaning, use
`is_equivalent()`. It accepts another `IPAString`, a list of `IPAChar`, or a Unicode
string:

```python
s1 = IPAString(unicode_string="at͡ʃe")
s2 = IPAString(unicode_string="aʧe")

s1 == s2                                    # False: two different objects
s1.is_equivalent(s2)                        # True
s1.is_equivalent("at͜ʃe")                    # True
s1.is_equivalent("atSe")                    # False
s1.is_equivalent("at͡ʃeLOL", ignore=True)    # True: non-IPA characters are skipped
```
