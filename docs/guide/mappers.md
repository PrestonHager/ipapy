# ASCII mappers

Mappers convert IPA into ASCII notations. Two are built in:

- `KirshenbaumMapper` in `ipa3.kirshenbaummapper`, for
  [Kirshenbaum](https://en.wikipedia.org/wiki/Kirshenbaum) ASCII-IPA;
- `ARPABETMapper` in `ipa3.arpabetmapper`, for [ARPABET](https://en.wikipedia.org/wiki/ARPABET).

Both have the same two methods:

- `map_unicode_string(unicode_string, ignore=False, single_char_parsing=False, return_as_list=False)`
- `map_ipa_string(ipa_string, ignore=False, return_as_list=False)`

They return a `str`, or a list of ASCII symbols if `return_as_list=True`. If the input
has a character the mapper can't convert, they raise `ValueError` unless `ignore=True`.

## Kirshenbaum

```python
from ipa3.ipastring import IPAString
from ipa3.kirshenbaummapper import KirshenbaumMapper

k = KirshenbaumMapper()
k.map_unicode_string("əˈkiːn æˌkænˈθɑ.lə.d͡ʒi")
# "@'ki:n#&,k&n'TA#l@#dZi"

word = IPAString(unicode_string="əˈkiːn æˌkænˈθɑ.lə.d͡ʒi")
k.map_ipa_string(word) == k.map_unicode_string("əˈkiːn æˌkænˈθɑ.lə.d͡ʒi")   # True

k.map_unicode_string("eʧiu", return_as_list=True)
# ['e', 'tS', 'i', 'u']
```

## ARPABET

ARPABET has no symbols for length or stress yet, so you usually want `ignore=True`:

```python
from ipa3.arpabetmapper import ARPABETMapper

a = ARPABETMapper()
a.map_unicode_string("pɹuːf")                                   # ValueError: ː is not mapped
a.map_unicode_string("pɹuːf", ignore=True)                      # "PRUWF"
a.map_unicode_string("pɹuːf", ignore=True, return_as_list=True) # ['P', 'R', 'UW', 'F']
```

## Writing your own

Subclass `ipa3.mapper.Mapper` and load a tab-separated `.dat` file with
`ipa3.data.load_data_file`. The built-in mappers in `ipa3/kirshenbaummapper.py` and
`ipa3/data/kirshenbaum.dat` are short examples to copy.
