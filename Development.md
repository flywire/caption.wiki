## Resources

Markdown:
- https://www.markdownguide.org/cheat-sheet
- https://commonmark.org/help/
- Main reference: https://daringfireball.net/projects/markdown/

Extensions:
- https://python-markdown.github.io/extensions/api/
- https://python-markdown.github.io/cli/

## Get ready to install:
```
cd repo
pip3 uninstall yafg
pip3 uninstall caption
```

## Install from GitHub:
```
pip3 install git+https://github.com/flywire/caption
```

## **or** install from local source:
```
pip3 install -e E:\source\repos\caption
```

## Check:
```
pip3 list -v | grep -E "caption|yafg"
```

## Test it:
Run `mkdocs serve`
open `http://127.0.0.1:8000/`

**or test from code folder:**

```
>python -m markdown -x caption ..\MkDocsTest\docs\index.md >index.html
```

# PyPI
Setup described at https://packaging.python.org/tutorials/packaging-projects/

- Generate distribution packages for the package from the same directory where setup.py is located with:

```
python setup.py sdist bdist_wheel
```

- Login to `https://pypi.org`
- Use `twine upload dist/*` to upload your package and enter your credentials for the account you registered on the real PyPI