Currently, the only way to install md2book is manually, by downloading or cloning the repository.

# Dependencies

Md2book needs the following python packages : `pyyaml`, `markdown`, `pdfkit`, `python-docx`, and the command line utilities `wkhtmltopdf` and `pandoc`.

### Mac OS

```
pip install --upgrade pyyaml markdown pdfkit python-docx
brew install Caskroom/cask/wkhtmltopdf
brew install pandoc
```

### Linux Debian / Ubuntu

```
pip install --upgrade pyyaml markdown pdfkit python-docx
sudo apt-get install pandoc xvfb libfontconfig wkhtmltopdf
```

- `pyyaml` is used to read configuration files
- `markdown` (python-markdown) is used to convert markdown to html (and then to pdf)
- `pdfkit` is a python interface to `wkhtmltopdf`, to convert html page to pdf
    - `xvfb` and `libfontconfig` are `wkhtmltopdf` dependencies
- `pandoc` is used to convert markdown to docx, ebook, odt.... (But gives less control than python-markdown)


# Installation

[Download the source code](https://github.com/webalorn/md2book/archive/master.zip), or clone the repository using :

```bash
git clone https://github.com/webalorn/md2book
````

## Make an alias

Given that `md2book` is just a python file in a folder, you might want to use it as a command. Currently, the best way I see is to add an alias to your `.bashrc` or `.zshrc`. All the documentation is written with the `md2book` command used instead of `python some/path/to/md2book.py`

```bash
alias md2book = python path/to/your/installation/.../sources/md2book.py
# Or
alias md2book = python3 path/to/your/installation/.../sources/md2book.py
```

