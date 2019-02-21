A short introduction to the Pandoc document processing tool for newbies.

# What is Pandoc?

To paraphrase the Pandoc [manual page](https://pandoc.org/MANUAL.html):

    "Pandoc is command-line tool for converting from one markup format to another"


There will be a link to some slides here #TODO

# Examples

In order to follow these exercises you need to [install Pandoc](https://pandoc.org/installing.html)
on your workstation. You will also find it useful to have wget installed (or you can use cURL)


## Convert Markdown to HTML

This wiki page is written in markdown, so let's convert it to HTML

1. Get a copy of this page. The easiest option is to run the command

```
wget -p https://raw.githubusercontent.com/wiki/alecthegeek/pandoc-intro/Home.md
```

(use the `-p` option to overwrire the file if it already exists)

2. Now run command

```
pandoc -f gfm Home.md  -t html -o index.html 
```
(`gfm` is GitHub flavoured markdown)

If you open the `index.html` file your browser you should see a simple web page with the correct headings and links.

## Convert Markdown to Docbook 5

```
pandoc -f gfm Home.md -t docbook5 -o Home.db5
```

Open the file `Home.db5 to verify you have created an XML based Dockbook file.

**Tip**: To see a list of the formats Pandoc supports run the commands `pandoc --list-input-formats` and `pandoc --list-output-formats`

## Convert Microsoft Word docx file to Markdown

You can find a Word document [here](https://github.com/alecthegeek/doc-api-old-skool/blob/master/ConvertingWordDocumentsIntoMarkdown.docx) that documents the process.
The quick download command

```
wget -p https://raw.githubusercontent.com/alecthegeek/doc-api-old-skool/master/ConvertingWordDocumentsIntoMarkdown.docx
```

## Markdown content to a PDF file

```
pandoc -f markdown file.pmd -o file.pdf  
```

**NOTE**: You will need LaTeX installed on your system for this to work. The [TeX Live](https://www.tug.org/texlive/) distribution is available if you don't have LaTeX already installed
(Note: MacOS users should install [MacTeX](https://www.tug.org/mactex/index.html) instead)



