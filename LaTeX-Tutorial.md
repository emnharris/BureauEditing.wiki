## About LaTeX
LaTeX is a system for preparing documents using markup rather than rich-text editing like Microsoft Word, where the output you see in the program is also the end result. Markup languages, on the other hand, only apply formatting to text when they are run in the appropriate environment. Editing with markup allows authors to separate the visual presentation of their document from the content, which can be especially helpful when dealing with mathematical text or multilingual materials.

LaTeX uses the file extension `.TEX` for its markup documents. You will need to install a `.TEX` editor to write the markup language and run the code to get your formatted output.

## Installation
LaTeX has been around for over 30 years, and there are now multiple instances of LaTeX editors out there you can use for your files. For the sake of simplicity, here is a link to download one editor, [MikTex](https://miktex.org/download), for Windows.

For installation directions for Linux or Mac, see this [guide](https://www.latex-tutorial.com/installation/) for suggestions.

## Getting Started
Begin by opening your `.TEX` editor. If you've installed MikTex, you can find the editor on your computer as TeXworks. This will open a new, untitled `.TEX` document.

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