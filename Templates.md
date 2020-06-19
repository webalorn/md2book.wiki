Md2book comes with its own simple template system (built with the python template system). You can use templates into your documents. The templates elements are surrounded by `{{` and `}}`, and replaced during the compilation. It includes a system to create and assign variables, create counters, conditions, etc...

# Simple usage

## Predefined variables

Simply write the code (ex : `{{skip}}`) into your markdown file, and it will be replaced by the specified value during compilation.

- `{{skip}}` : inserting this code will force a page break in pdf and ebooks
- `{{sep}}` : create a simple separation in the text
  - The default separator is `✶   ✶   ✶`, but here are other cool symbols you can use, by setting `sep` in the configuration file : `✧ ✦ ♢ ♦︎ ☓ ・ ● ■ ✶ ✷ ✸ ✽*`
- Date and time
  - `{{date}}` : insert current date in the format "DAY/MONTH/YEAR"
  - `{{datetime}}` : format "DAY/MONTH/YEAR HOUR:MINUTES:SECONDS"
  - `{{time}}` : format "HOUR:MINUTES:SECONDS"
  - `{{hour}}` : format "HOUR:MINUTES"

## Using your configuration file

You can insert any variable defined into your configuration file. For example, `{{title}}` will insert the title of the book, and `{{metadata.abstract}}` will insert the abstract.

You can also add a field `variables` in your `default_settings.yml` or your `book.yml` files :

```yaml
default_target:
  title : "..."
  ...
  variables:
    var1 : 42
    another_variable : "The value of the variable"
```

Here are some usage examples :

  - `{{title}}` (insert title), `{{by}}` (name of the author), `{{subtitle}}`
  - `{{metadata.abstract}}`, `{{metadata.keywords}}` (if it is a list, it will be separated by commas)
  - `{{variables.var1}}` (with the previous configuration, it should print 42)

## Other simple use cases


- Auto numbering chapter : put `{{chapter:counter}}` and it will create a counter, print it, and increase it each time it is used. For example, writing `c{{chapter:counter}} c{{chapter:counter}} c{{chapter:counter}}` will print `c1 c2 c3`.
- Include a file with `{{<file_path>:include}}`. Can be used if you want to repeat a block of text over chapters.

Style :

- Set the font for the next paragraphs with `{{myfontname : font}}`, remove it with `{{:font}}`
- Set the font color for the next paragraphs with `{{red : font : color}}`, or `{{##1F85DE : color}}`, remove it with `{{:color}}`
- Set the font size for the next paragraphs with `{{14px : font : size}}`, or `{{1.1em : size}}`, remove it with `{{:size}}`

---

# Complete reference

Template engine : replace templates formated as `{{ parameter1 : parameters 2 : .... }}` (spaces are optional)
- "?" indicates an optional parameter
- <...> indicates an arbitrary value, with  <=int>, <=str> or <=function> if there is a type

Syntax :

- `{{<var_name>}} -> Print the variable
- `{{<var_name>:get}}` -> Print the variable, with quotation marks if it represents a string. Useful for eval.
- `{{<var_name>:set:<value>}}` -> set the variable "var_name" with "value"
- `{{<var_name>:counter:?start-value}}` -> Print the counter value and add 1. If is doesn't exists, create a variable containing 1, or "start-value"
- `{{<fct=function>:call:?param1:?...}}` -> call the function 'fct' with the parameters param1, etc...
- `{{<file_path>:include}}` -> Include the given file

Style :

- `{{<font-name>?:font}}` -> From this point, the text will use the font familly <font-name>, or the default font if <font-name> is not set.
- `{{<font-size>?:size}}` -> From this point, the text will use the font size <font-size>, or the default size if <font-size> is not set.
- `{{<color>?:color}}` -> From this point, the text will use the color <color>, or the default color if <color> is not set.

Advanced :

- `{{?<var_name>:eval:<expr>}}` -> eval the expression, store it if <var_name> is non-empty. Otherwise, prints the value.
- `{{?<var_name>:if:<cond>:<expr>}}` -> If the condition <cond> evaluate to True, or a non-empty value, print the <expr>. It <var_name> is set, it will store the value instead of printing it.
- `{{<var_name>:if:<cond>:<expr>:else:<expr>}}` -> Store or print <expr> if <cond> evaluate to True, print or store <expr> otherwise.
- `{{<rel_path>:relpath}}` -> Path relative to the directory where the book.yml is found

# Examples

[The template for the title page](https://github.com/webalorn/md2book/blob/master/templates/titlepage.html) uses templates.