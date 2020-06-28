
```
cd repo
pip3 uninstall yafg
pip3 uninstall caption
tar -czvf caption.tar.gz caption
pip3 install caption.tar.gz
pip3 list -v | grep caption
pip3 list -v | grep yafg
```

Run `mkdocs serve`
open `http://127.0.0.1:8000/`