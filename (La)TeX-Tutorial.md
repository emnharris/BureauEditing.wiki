## Navigation
[About (La)Tex](https://github.com/emnharris/BureauEditing/wiki/(La)TeX-Tutorial#about-latex)

[Installation](https://github.com/emnharris/BureauEditing/wiki/(La)TeX-Tutorial#installation)

[Getting Started](https://github.com/emnharris/BureauEditing/wiki/(La)TeX-Tutorial#gettingstarted)

[Resources](https://github.com/emnharris/BureauEditing/wiki/(La)TeX-Tutorial#resources)

## About (La)TeX
TeX (pronounced *tech*) is a typesetting system for preparing documents using plain text combined with macros written using markup tagging; these macros define an environment in which text is to be typeset. When a document is completed, it is compiled, or converted to another format, and the formatting defined by the macros is added to the plain text. This is in contrast to word processors like Microsoft Word, in which the output you see as you work is what the final product will look like. Creating documents with TeX allows authors to separate the visual presentation of their document from the content, which can be especially helpful when dealing with mathematical text or multilingual materials.

LaTeX is a TeX macro package; it provides a ready-made structure for processing documents that is already in place, so the user does not have to build from scratch. It is particularly good at handling long, structured documents and math equations.

TeX uses the file extension `.TEX` for its markup documents. You will need to install a `.TEX` macro processor to write the markup language and run the macros to get your formatted output.

## Installation
TeX has been around for over 30 years, and there are multiple instances of macro processors out there you can use for your files. For the sake of simplicity, here is a link to download one processor, [MikTex](https://miktex.org/download), for Windows.

For installation directions for Linux or Mac, see this [guide](https://www.latex-tutorial.com/installation/) for suggestions.

## Getting Started
Begin by opening your new processor; it should appear as "TeXworks." This will open a new, untitled `.TEX` document.

### Beginner Settings
If you are just beginning with LaTeX, you may want to turn on Line Numbers (from the *Format* menu) so you can better troubleshoot your markup. 

You will also want to make sure Wrap Lines is on, so you can more easily read long lines of text. 

From the *Format* menu, you can also turn on Syntax Coloring and set it to LaTeX, which will cause commands to appear as different colors in the macro processor for ease of use.

### Initializing a Document
Whenever you write a document with TeX, you must begin it with the command `\documentclass`, and an argument in curly brackets. This argument specifies the document class, which may be **article**, **report**, **proc** (conference proceedings), **book**, or **slides**. Curly brackets denote a mandatory argument—an argument necessary for the command to run. Square brackets can be used to denote optional arguments.

For example, `\documentclass[a4paper,12pt]{article}` is a command that passes the mandatory argument to initialize an article-type document class, and this document will also be formatted for A4-size paper in 12-pt font.

The next step is to use the `begin{document}` and `\end{document}` commands to tag the beginning and end points for your document. Anything not typed inside of these two tags will be ignored.

### Saving LaTeX files
You may want to save LaTeX projects in their own separate folders. This is because when you compile the `.TEX` files, this will cause several other files to be produced too (usually at least a `.GZ` and a `.PDF` if you chose to compile your typesetting to a PDF format).

When you are ready to return to editing a project, make sure you make changes in the `.TEX` file.

### Structure of a LaTeX File

### LaTeX File Syntax
Always use a `\` to begin a command. 

Commands are case sensitive and should be lowercase unless there is a reason to capitalize them. For example, capitalizing the command `\Delta` will result in **Δ** (capital delta), while `\delta` will result in **δ** (lowercase delta).

Some commands take *arguments*, which are enclosed in curly brackets: `{argument}`

Words are separated by one or more spaces, paragraphs are separated by one or more blank lines.

#### Characters with Special Meaning
`\` - begin a command

`{}` - mandatory argument

`[]` - optional argument

`\#` - parameter in a macro

`\$` - begin/end math mode

`\%` - comments

`\&` - tab, use for alignment

`\-` - use subscripts in math mode


## Resources

[LaTeX on GitHub](https://github.com/latex3)

[The LaTeX for Beginners Workbook](http://www.docs.is.ed.ac.uk/skills/documents/3722/3722-2014.pdf) — a good beginner guide that assumes no prior TeX or programming knowledge

[The Tex FAQ](https://texfaq.org/#background) — a comprehensive linked FAQ of questions about TeX

[Rensselaer LaTeX Information Page](http://www.rpi.edu/dept/arc/training/latex/) — a university crash course with lots of references