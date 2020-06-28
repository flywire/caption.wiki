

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