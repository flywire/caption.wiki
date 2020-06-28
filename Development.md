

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
tar -czvf caption.tar.gz caption
pip3 install caption.tar.gz
```

## Check:
```
pip3 list -v | grep -E "caption|yala"
```

## Test it:
Run `mkdocs serve`
open `http://127.0.0.1:8000/`

# PyPI
Setup described at https://packaging.python.org/tutorials/packaging-projects/

- Generate distribution packages for the package from the same directory where setup.py is located with:

```
python setup.py sdist bdist_wheel
```

- Login to `https://pypi.org`
- Use `twine upload dist/*` to upload your package and enter your credentials for the account you registered on the real PyPI