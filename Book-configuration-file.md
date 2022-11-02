A book is defined by only one configuration file that contains all the informations to compile it to any target (ie pdf, docx, html...). A basic configuration file is given in the quick-start page, and in the 'Minial configuration' section on this page. The next sections give a more in-depth view of how they work. All paths in the configuration files must be relative to the book.yml file itself.

To create a new book, simply create a document `book.yml`. You can also use any name that ends in `book.yml` (like `my_super_book.yml`). The content of the file must be written in yaml. If you are not familiar with this language, don't worry ! It is made to be easily readable by any human. In md2book, you only need the most basic yaml syntax. If you want a more complete reference, [there are plenty of tutorials online](https://learnxinyminutes.com/docs/yaml/).

# Minial configuration

As md2book is meant to be easy to use, the default configuration file is very short : Simply add the files you want to include in your book in the "chapters" section.

```yaml
targets:
  main:
    chapters:
      - chapters/chapter1.md
      - chapters/chapter2.md
```

To have a good-looking book, you might want to add some informations:

```yaml
all:
  - pdf
  - html

targets:
  main:
    chapters:
      - chapter1.md
      - chapter2.md
      - And so on...
    format : pdf # Can be docx, ebook, etc... Will be used if the target (-t) is not set when using `md2book`

    name : "name_of_the_file"
    by : "Your name"
    title : "The title of your book"
    subtitle: "You can even add a subtitle"

    images:
        cover : "relative/path/to/image"
    font:
        default : sansmono
        size : 12px
```

# Reference

All fields can be removed and ignored. You can split your documents into as many files as you want, the chapters displayed do not necessarily match the "chapter" files. You can create as many target as you want.

```yaml
compile_in : generated # Subdirectory where the generated files will be placed

all: # All targets compiled when using the -a or --all option
  - pdf
  - html
  - target2

targets:
  main: # This target MUST be present
    chapters :
      - main_chapter.md
      - chapter*.md # Will include every chapter (chapter1.md, chapter2.md...)
      - "other chapters..."
    name : 'name_of_the_book' # Name of the file created
    title : "The super title of my book !" # The title displayed
    subtitle : "a subtitle" # Subtitle (can be ignored)
    by : 'Your name'

    format : 'pdf' # Can be any format listed in "Supported formats"

    theme : 'github' # The theme set the majority of the styles. Set 'no' for no theme. See the "themes" page.
    css : # Add css files to change the style in html, pdf and ebooks
      - "path to css stylesheet 1.css"
      - "path to css stylesheet 2.css"
    css :
      - "path to javascript file 1.css"
      - "path to javascript file 2.css"
    between-chapters : "\n\n"# Text inserted between each chapter
    chapter-level : 1 # 1, 2, or 3 : level of title where to split the book into chapters

    sep : "*   *   *" # Text used as a separator between parts (see 'templates')

    titlepage : # See below
      enable : True
      image : "path/to/image"

    images :
      cover : "relative/path/to/the/image/cover"
      remove : no # yes will remove all images found in the markdown code

    font :
      default : opensans # Used in the document
      size : 12px # You can use em, px, pt... as unit
      include : # Add md2book fonts, or custom fonts
        - opensans
        - allura
        - pixel
        - "path/to/your/font"

    toc :
      enable : yes # See below
      level : 2 # Depth of titles included in the table of contents (1-6)

    style :
      align : justify # left, right, center or justify
      center-blocks : yes # Center the images and tables (yes / no)
      indent : 2em # Indentation of paragraphs, remove to disable
      paragraph-spacing : 1em # Space between paragraphs. Set no to remove all space

    latex : # This module allows to convert LaTeX equations to images, and to define custom aliases. See below for details.
      enable : yes
      default_aliases : yes
      aliases_file : path/to/custom_alias_file

    metadata : # Used in ebooks and to create cover pages
      author : # if not set, it takes the value of the "by" parameter
        - "name of author 1"
        - "name of author 2"
      keywords :
        - "keyword1"
        - "keyword2"
      abstract : "Content of the abstract"
      date : current # current will be replaced by the current date. Otherwise you can use null (no date), or a date in the format DD-MM-YYYY, MM-YYYY, or YYYY.
      lang : "en" # If null, it will use the system default lang
      subject : "...."
      description : "...."
      rights : "This may be a copyright or something more fun"
      thanks : "Thnks to this person, etc..."

  # Examples of other targets :
  pdf: # Because it has the name of a format, the format will be automatically pdf
    format : pdf # You can remove this, it is added automatica;ly. If you set another format, it won't be used.
    css:
      - style_for_pdf.css
  another_target:
    format : ebook # Here, it is useful
    toc: # Will inherit all other toc properties
      level : 3
  target2:
    inherit: # It will include all settings of the targets. 'main' is always inherited.
      - main # You can remove this, it is added automatically
      - pdf
      - another_target
```

- `toc : enable` : A table of content will be inserted at the beginning of the document (enabled by default). If the `[TOC]` tag is found in the markdown code, it add ANOTHER table where the tag is found. If you want a table of contents at the beginning, use `toc : enable` (it gives better results for ebooks). If you want a table of content at the end, use a `[TOC]` tag (and maybe set `toc : enable : false`)
- `toc: level` can be 0 (disable TOC), 1, 2, 3, 4, 5 or 6. If it is lower, more titles are included int the table of cotent.
- `chapter-level` is used in ebooks to split the book into chapters. The chapters are NOT split
- `titlepage : enable` will create a title page using the title, the subtitle, the image given, and the following metadata : abstract, authors, and thanks
- `fonts` : for more informations, visit the font page of the wiki

## About units

The units used wiht md2book (in the configuration and with templates) are the same as the css units. You should mainly use :

- `pt`, `cm`, `px` : absolute units. Example : `3px`, `20.5pt`, `1.2cm`
- `em` : relative size of the text. `1em` won't change the size, `3.723em` will multiply it by 3.723

## Using wildcards

```yaml
targets:
  main:
    chapters:
      - chapter*/part*.md
```

This code example will include every part of every chapter. Files like `chapter2/part1.md` or `chapter5/part5.md` will be included in the book.

## $LaTeX$

The default aliases are located in the [default_aliases.yml file](https://github.com/webalorn/md2book/blob/master/md2book/data/default_aliases.yml). To write custom aliases, write a similar file and put the path to this file inside the `aliases_file` property.

# Settings

## Default settings

The default settings are located in the [generated_default_settings file](https://github.com/webalorn/md2book/blob/master/md2book/data/generated_default_settings.yml).

## Global settings

You can override the default settings by using the configuration file located in your home directory, at `~/.md2book/settings.yml`. Here is an example of useful setting file:

```yaml
default_target:
  format: ebook # Or html, pdf, docx, ...
  by: "Your name"
```