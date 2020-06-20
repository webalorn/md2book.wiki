Fonts can be used in the document by setting the default font for the book (see "Book configuration file"), or by using templates (see "templates"). They work with html, pdf and ebook documents.

-> [Go to font list](#md2book-fonts)

# How to use a font

### Font installed in your computer

The font can be directly used by typing its name : if you want to use arial, juste type `{Arial:font}` in your markdown code, or set the default font to `Arial`.

To NOT use a default font, type `no` in the `font : default` field in the `book.yml` file. Otherwise, the default font is `opensans`.

### Md2book font

Md2book has a basic set of font families. They all belongs to their creators, but mostly have an open licence. They are [listed below](#md2book-fonts). You can use them as any other font, and they are automatically loaded if used as default font or with templates.

If you only want to use them with custom css, you can force them to be loaded with the configuration file, as shown below. But you will probably not need it.

```yaml
        font:
            include: 
                - metropolis
                - gothic
                - And other fonts...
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

And in the configuration file :

```yaml
        font:
            include: 
                - path/to/directory/myfont
```


# Md2book fonts

The name you should use to include / use this font is given between brackets. 

## Open Sans (`opensans`)

This is the default font. Sans serif.

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/opensans/preview.png)

## EB Garamond (`garamond`)

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/garamond/preview.png)

## Libre Caslon (`caslon`)

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/caslon/preview.png)

## Playfair (`playfair`)

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/playfair/preview.png)

## Allura (`allura`)

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/allura/preview.png)

## Metropolis (`metropolis`)

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/metropolis/preview.png)

## 1942 report (`1942`)

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/1942/preview.png)

## Aquiline 2 (`aquiline`)

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/aquiline/preview.png)

## Calligraffiti (`calligraffiti`)

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/calligraffiti/preview.png)

## Conspiracy (`conspiracy`)

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/conspiracy/preview.png)

## Drakon (`drakon`)

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/drakon/preview.jpg)

## Dwarves (`dwarves`)

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/dwarves/preview.jpg)

## Deutsch Gothic (`gothic`)

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/gothic/preview.png)

## Silkscreen (`pixel`)

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/pixel/preview.png)

## Rothenburg Decorative (`rothenburg`)

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/rothenburg/preview.png)

## Sci-Fi (`scifi`)

![](https://raw.githubusercontent.com/webalorn/md2book/master/md2book/data/fonts/scifi/preview.jpg)
