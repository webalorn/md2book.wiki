Md2book is available on pip, but you can also install is manually. It requires the following dependencies : `pandoc` and `wkhtmltopdf`. You need to have python and pip installed on your computer.

# Installing Dependencies

- [pandoc installation instructions](https://pandoc.org/installing.html)
- wkhtmltopdf : install the package, or [download it on the website](https://wkhtmltopdf.org/downloads.html)

### Mac OS

```
brew install Caskroom/cask/wkhtmltopdf
brew install pandoc
```

### Linux Debian / Ubuntu

```
sudo apt-get install pandoc xvfb libfontconfig wkhtmltopdf
```

# Install md2book

## Using pip (recommended)

```bash
pip install --upgrade md2book
# Or
python3 -m pip install --upgrade md2book
```

## From source code

[Download the source code](https://github.com/webalorn/md2book/archive/master.zip), or clone the repository using :

```bash
git clone https://github.com/webalorn/md2book
````

You will need to install some python packages : `pyyaml`, `markdown`, `pdfkit`, `python-docx`.

```bash
# Or
python3 -m pip install --upgrade pyyaml markdown pdfkit python-docx
```

Finally, you can make an alias if you want to use md2book more easily.

```bash
alias md2book = python3 path/to/your/installation/__main__.py
```

