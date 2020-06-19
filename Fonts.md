Fonts can be used in the document by setting the default font for the book (see "Book configuration file"), or by using templates (see "templates").

# How to use a font

### Font installed in your computer

The font can be directly used by typing its name : if you want to use arial, juste type `{Arial:font}` in your markdown code, or set the default font to `Arial`.

To NOT use a default font, type `no` in the `font : default` field in the `book.yml` file. Otherwise, the default font is `opensans`.

### Md2book font

Md2book has a basic set of font families. They all belongs to their creators, but mostly have an open licence. They are detailed below. You can use them as any other font, but first need to include them with the configuration file (book.yml) :

```yaml
        font:
            include
                - metropolis
                - gothic
                - Other font names
```

### Custom font

A font downloaded or created by you can be used with md2book without much work. Let say I have a font name `A Fantasy Font`

1. Pick a short name without spaces for your font (I recommend it to be lowercase). I will use here `myfont`.
2. Create a folder named after this short name. Here it will be `myfont`
3. Move all the font files into the directory, and rename them : their name must be without spaces and follow this format : `font_short_name-style-weight.extension`. 
    - Here the `font_short_name` is `myfont`
    - The style must be `normal` or `italic`
    - The weight must be `normal`, `bold`, or a numeric value : 200 or 300 for light, 600 to 900 for bolder to dark
    - Kept the extension (like .ttf)
4. Add the path to the directory (relative to the book.yml, or absolue) into the include section.

**Example of directory structure** :

```
some/path                           [DIRECTORY]
    myfont                          [DIRECTORY]
        myfont-normal-normal.ttf
        myfont-normal-bold.ttf
        myfont-italic-normal.ttf
        myfont-italic-bold.ttf

        myfont-normal-300.ttf
        myfont-italic-300.ttf
```
