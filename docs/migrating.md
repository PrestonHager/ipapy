# Migrating from ipapy

ipa3 is the same library as ipapy, renamed. The classes, functions and data are the
same. Only the names change.

## 1. Change the dependency

| | Before | After |
| --- | --- | --- |
| pip | `pip install ipapy` | `pip install ipa3` |
| `pyproject.toml` | `"ipapy"` | `"ipa3"` |
| uv git source | `ipapy = { git = "https://github.com/PrestonHager/ipapy", ... }` | `ipa3 = { git = "https://github.com/PrestonHager/ipapy", ... }` |

Uninstall `ipapy` from the environment as well. The two packages don't share any files,
but keeping both around is confusing.

## 2. Change the imports

Replace `ipapy` with `ipa3` in imports:

```python
# before
from ipapy import UNICODE_TO_IPA
from ipapy.ipastring import IPAString

# after
from ipa3 import UNICODE_TO_IPA
from ipa3.ipastring import IPAString
```

A search-and-replace does it:

```bash
grep -rlE '\b(from|import) ipapy\b' --include='*.py' . \
  | xargs sed -i -E 's/\b(from|import) ipapy\b/\1 ipa3/g'
```

## 3. Change the command

The command line tool is now `ipa3` (or `python -m ipa3`) instead of `ipapy`.

## Behaviour changes since ipapy 0.0.9

- **`IPAChar ==` compares by meaning** (since 0.0.10). Two characters with the same
  descriptors are equal even if they are different objects. Before, `==` compared
  identity. Use `is` if you need identity.
- **`IPAChar` objects are hashable again** (fixed in ipa3 0.1.0). They became
  unhashable in 0.0.10. Equal characters now have equal hashes.
- **Python 3.10 or later is required.** ipapy 0.0.9 fails on 3.10 and later because it
  imported `MutableSequence` and `MutableMapping` from `collections`. Python 2 is not
  supported.
