# Supported formats

The following formats are supported, and are given with the format name(s) you can use in the configuration files or as targets.

- PDF (default format) : `pdf`
- HTML : `html`, `web`
- Markdown : `md`, `markdown`
- Microsoft Office Word documents : `docx`, `word`
- LibreOffice document : `odt`, `libreoffice`
- EBook with epub3 : `ebook`, `epub`
- Text file : `txt`, `text`

# How to use md2book

The command line interface is made to be very easy to use. All parameters are optionals. When you launch the script in a directory, it will compile any file ending in `book.yml` (files matching `*book.yml`) that are located in the directory or the subdirectories. Here are the options you can use :

Giving a path to the command (`md2book some/path/`) will compile all the files in the given directory (or the file if you use `md2book some/path/book.yml`), instead of the files in the current directory.

`-h`, `--help` : Show the help message and exit

`-t [TARGET]`, `--target [TARGET]` : select the target for the compilation. `main` is the default target. You can use any target defined in the `book.yml` document, and any format supported by md2book (See supported formats). If the target is a valid format name or alias but is not defined in the configuration file, it will defaults to the `main` target, where the format is replaced by the one you gave. For exemple, if you use `md2book -t ebook`, it will compile the `main` target, but into an ebook instead of pdf or any other format. You can use this argument multiple times to compile multiple targets.

`-o [OUTPUT]`, `--output [OUTPUT]` : Change the output directory of md2book, and create the files in this directory.
 
`--open` : Automatically open the document created by md2book with the default software of your system. Usefull to have a quick preview of the documents or of the changes.

`--remove-images` : Remove all images in the document.
`-a`, `--all` : Build all targets defined in the "all" field in the configuration file.

## Compiling directly a markdown file

If the path given to the command is a markdown file, a simple configuration file with the same name, ending in "book.yml" will be created and used the first time. You can simply change the settings in this file and add new settings.

## Examples

```bash
# Compile all *book.yml in the subdirectories and open the pdf files
md2book --open  # Or
md2book --open .

# Compile a book to html
md2book -t html path/to/my_book.yml

# Compile a book to epub and pdf
md2book path/to/my_book.yml -t epub -t html

# Compile all targets
md2book -a

# Creates a configuration file for a markdown file and compile it to docx, open the docx file
md2book path/to/chapter.md -t docx --open
```