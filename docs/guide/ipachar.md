# IPA characters

An `IPAChar` is one IPA symbol: a letter (consonant or vowel), a diacritic, a
suprasegmental (stress, length, breaks) or a tone mark. Each character is defined by
its **descriptors**, the phonetic features that identify it, plus a Unicode
representation used for printing.

| Class | Used for | Descriptors |
| --- | --- | --- |
| `IPAConsonant` | consonants | voicing, place, manner |
| `IPAVowel` | vowels | height, backness, roundness |
| `IPADiacritic` | diacritics | free-form |
| `IPASuprasegmental` | stress, length, breaks | stress, length, break |
| `IPATone` | tone marks and contours | level, contour, global |

All of them live in `ipa3.ipachar`.

## Looking characters up

`ipa3.UNICODE_TO_IPA` maps Unicode strings to the built-in `IPAChar` objects.
Different spellings of the same sound map to the **same** object:

```python
from ipa3 import UNICODE_TO_IPA

a = UNICODE_TO_IPA["a"]
print(a.name)            # open front unrounded vowel
print(a.is_vowel)        # True

# ʧ, tʃ, t͡ʃ (tie bar above) and t͜ʃ (tie bar below) are all one character
UNICODE_TO_IPA["ʧ"] is UNICODE_TO_IPA["t͡ʃ"]   # True
UNICODE_TO_IPA["tʃ"] is UNICODE_TO_IPA["t͜ʃ"]  # True
```

`ipa3.IPA_CHARS` lists every built-in character, and `ipa3.IPA_TO_UNICODE` maps each one
back to its canonical Unicode form.

## Making your own characters

Give the descriptors as a string, a list, or as keyword arguments. Known abbreviations
(`low`, `fnt`, `unr`, `vwl`, …) are accepted too:

```python
from ipa3.ipachar import IPAConsonant, IPAVowel

a1 = IPAVowel(name="my a", descriptors="open front unrounded", unicode_repr="a")
a2 = IPAVowel(name="my a", descriptors=["low", "fnt", "unr"], unicode_repr="a")
a3 = IPAVowel(name="my a", height="open", backness="front", roundness="unrounded", unicode_repr="a")

tS = IPAConsonant(
    name="tS",
    voicing="voiceless",
    place="palato-alveolar",
    manner="sibilant-affricate",
    unicode_repr="t͡ʃ",
)
```

The Unicode representation is only used for display, so it can be anything:

```python
special = IPAVowel(name="a special", descriptors="low fnt unr", unicode_repr="a{*}")
print(special)   # a{*}
```

## Comparing characters

Two characters are equal when they have the same descriptors. The name and the
Unicode representation don't matter.

```python
a1 == a2                    # True
a1 == UNICODE_TO_IPA["a"]   # True
special == a1               # True, even though it prints as "a{*}"
a1 == UNICODE_TO_IPA["e"]   # False
```

!!! note "Changed in 0.0.10"
    Before ipapy 0.0.10, `==` compared object identity, so `a1 == a2` was `False`.
    `==` now does the same thing as `is_equivalent()`.

`is_equivalent()` (and `==`) also accepts a Unicode string, a string of descriptors, or a
list of descriptors. When you pass descriptors, include the character type
(`vowel`, `consonant`, …). Their order doesn't matter.

```python
b = UNICODE_TO_IPA["β"]

b.is_equivalent("β")                                                # True
b.is_equivalent("b")                                                # False
b.is_equivalent("voiced bilabial non-sibilant-fricative")           # False: no "consonant"
b.is_equivalent("voiced bilabial non-sibilant-fricative consonant") # True
b.is_equivalent("consonant non-sibilant-fricative bilabial voiced") # True: any order
a1.is_equivalent(["vowel", "open", "front", "unrounded"])           # True

tS.is_equivalent("t͡ʃ")    # True
tS.is_equivalent("tʃ")    # False: no tie bar, so it doesn't match tS's own Unicode form
tS.is_equivalent("tS")    # False
```

When you compare with a Unicode string, it's checked against the character's own
Unicode representation. To accept every spelling, look the string up first:
`tS == UNICODE_TO_IPA["tʃ"]` is `True`.

Characters are hashable, so you can put them in sets and use them as dictionary keys.
Equal characters hash the same:

```python
len({a1, a2, a3})   # 1
```
