This page gives you instructions to quickly learn how to use the basic functionalities of `md2book`.

Create an empty directory and create a file name `my_super_book.md`, and put [this content](https://raw.githubusercontent.com/webalorn/md2book/master/examples/quick_start/my_super_book.md) in the file. Then use:
```bash
md2book my_super_book.md -t html --open
```

(You might have to replace `md2book` by `python3 path/to/md2book/sources/md2book.py`)

A configuration file has been created, named `my_super_book.book.yml`, and the preview of you book is opened in your browser. Your first book has been compiled, congratulations ! The html file is located in a subfolder named `generated`.

You can simply rename `my_super_book.book.yml` into `book.yml`. Now, create another file named 'chapter2.md', and put [this content](https://raw.githubusercontent.com/webalorn/md2book/master/examples/quick_start/chapter2.md) in it. Replace the content of `book.yml` by :

```yaml
targets:
  main:
    chapters:
      - my_super_book.md
      - chapter2.md
    name : my_super_book
    title : "My super book"
    theme : github
    font:
        default : opensans
        size : 14px
```

Then, use ```md2book -t html --open```. You will have a book containing both `my_super_book.md` and `chapter2.md`. You can add as many files as you want. You can also compile into another format, by changing the target (`-t`).

```
md2book -t pdf # To generate in pdf. Add --open to open it automatically
md2book -t docx # Microsoft office word document
md2book -t ebook # epub document
```

[This documents contains](https://github.com/webalorn/md2book/blob/master/examples/reference/generated/reference.pdf) a reference of most of the styles and templates you can use in a document, and is the rendered version is available here. Download the pdf to be able to click links. It has been generated using `md2book`, and the source is [available here](https://raw.githubusercontent.com/webalorn/md2book/master/examples/reference/book.md). For more informations, read the next pages.

## Next steps

If you want to know more about md2book, the full documentation is accessible with the sidebar.