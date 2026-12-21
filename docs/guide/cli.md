# Command line

Installing ipa3 adds an `ipa3` command. `python -m ipa3` does the same thing.
It takes a command and one string:

```text
ipa3 COMMAND STRING [options]
```

Use a terminal that supports UTF-8.

## Commands

| Command | What it does |
| --- | --- |
| `canonize` | Rewrite the string using the canonical Unicode form of each IPA character |
| `chars` | List each IPA character with its description and code points |
| `check` | Print `True` if the string is valid IPA, otherwise `False` |
| `clean` | Remove characters that are not IPA |
| `u2a` | Convert to ARPABET |
| `u2k` | Convert to Kirshenbaum |

## Options

| Option | Meaning |
| --- | --- |
| `-i`, `--ignore` | Skip characters that are not IPA instead of failing |
| `-p`, `--print-invalid` | With `check`, also print the characters that are not IPA |
| `-u`, `--unicode` | With `check -p`, print each invalid character's code point and Unicode name |
| `-s`, `--single-char-parsing` | Read one code point at a time instead of greedy parsing |
| `--separator SEP` | Put `SEP` between output characters |

## Examples

```console
$ ipa3 canonize "eʧiu"
et͡ʃiu

$ ipa3 canonize "eʧiu" --separator " "
e t͡ʃ i u

$ ipa3 chars "eʧiu"
'e'	close-mid front unrounded vowel (U+0065)
't͡ʃ'	voiceless palato-alveolar sibilant-affricate consonant (U+0074 U+0361 U+0283)
'i'	close front unrounded vowel (U+0069)
'u'	close back rounded vowel (U+0075)

$ ipa3 check "LoL" -p
False
LL

$ ipa3 clean "/eʧiu/"
eʧiu

$ ipa3 u2k "eʧiu"
etSiu

$ ipa3 u2k "eTa"
The given string contains characters not IPA valid. Use the 'ignore' option to ignore them.

$ ipa3 u2k "eTa" -i
ea

$ ipa3 u2a "eʧiu" --separator " "
EH CH IH UW
```

The command exits with status 1 when it fails, for example on non-IPA input without `-i`.
