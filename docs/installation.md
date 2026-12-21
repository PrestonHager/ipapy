# Installation

ipa3 needs Python 3.10 or later and has no other dependencies.

## From PyPI

```bash
pip install ipa3
```

or, with [uv](https://docs.astral.sh/uv/):

```bash
uv add ipa3
```

Installing the package also installs the `ipa3` command (see [Command line](guide/cli.md)).

## From GitHub

To use a commit or tag that is not on PyPI yet:

```bash
pip install "ipa3 @ git+https://github.com/PrestonHager/ipapy@main"
```

In a `pyproject.toml` managed by uv:

```toml
[project]
dependencies = ["ipa3"]

[tool.uv.sources]
ipa3 = { git = "https://github.com/PrestonHager/ipapy", tag = "v0.1.0" }
```

## For development

```bash
git clone https://github.com/PrestonHager/ipapy.git
cd ipapy
python -m pip install -e ".[test,docs]"
python -m pytest          # run the tests
mkdocs serve              # preview these docs at http://127.0.0.1:8000
```
