The markdown syntax supported is :

- The basic markdown syntax (See [this guide](https://www.markdownguide.org/getting-started/))
- The additional simple syntax used by [typora](https://typora.io/) :
  - `==highlighted text==`
  - `~~stroke text~~`
  - ``` `inline code` ```
  - `sub~script~` and `super^script^`
  - (Underlined with HTML : `<u>underlined</u>`)
- Tables
- HTML elements
- Simple line break are kept (transformed into the `<br />` HTML element)
- `[TOC]` will generate a table of contents where found in the document
- LaTeX math equations
  - Inline equations : surrounded by $ (`$<equation>$`), rendered inside the text.
  - Block equations : surrounded by $$$ (`$$$<equation on multiple lines>$$$`), rendered as a block.