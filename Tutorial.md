[Tutorial 2 Altering Markdown Rendering](https://github.com/Python-Markdown/markdown/wiki/Tutorial-2---Altering-Markdown-Rendering)

[Test 1](https://github.com/Python-Markdown/markdown/wiki/Tutorial-2---Altering-Markdown-Rendering#test-1)

Lets use files:

**input.md**
```
![a local image](/path/to/image.jpg "A title.")

![a remote image](http://example.com/image.jpg  "A title.")
```

**test.py**
```
import markdown
import sys
with open("input.md", "r", encoding="utf-8") as input_file:
    input = input_file.read()

from ImageExtension import ImageExtension
html = markdown.markdown(input, extensions=[ImageExtension()])
print(html)
```

Run with `python test.py > test.html` and open html file in browser or text editor