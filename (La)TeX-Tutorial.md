## About (La)TeX
TeX (pronounced *tech*) is a typesetting system for preparing documents using plain text combined with macros written using markup tagging; these macros define an environment in which text is to be typeset. When a document is completed, it is compiled, or converted to another format, and the formatting defined by the macros is added to the plain text. This is in contrast to word processors like Microsoft Word, in which the output you see as you work is what the final product will look like. Creating documents with TeX allows authors to separate the visual presentation of their document from the content, which can be especially helpful when dealing with mathematical text or multilingual materials.

LaTeX is a TeX macro package; it provides a ready-made structure for processing documents that is already in place, so the user does not have to build from scratch. It is particularly good at handling long, structured documents and math equations.

TeX uses the file extension `.TEX` for its markup documents. You will need to install a `.TEX` macro processor to write the markup language and run the macros to get your formatted output.

## Installation
TeX has been around for over 30 years, and there are multiple instances of macro processors out there you can use for your files. For the sake of simplicity, here is a link to download one processor, [MikTex](https://miktex.org/download), for Windows.

For installation directions for Linux or Mac, see this [guide](https://www.latex-tutorial.com/installation/) for suggestions.

## Getting Started
Begin by opening your new processor; it should appear as "TeXworks." This will open a new, untitled `.TEX` document.

If you are just beginning with LaTeX, you may want to turn on line numbers (from the *Format* menu) so you can better troubleshoot your markup. You will also want to make sure line warp is set, so you can more easily read long lines of text.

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