A short introduction to the Pandoc document processing tool for n00bs.

# What is Pandoc?

To paraphrase the Pandoc [manual page](https://pandoc.org/MANUAL.html):

    "Pandoc is command-line tool for converting from one markup format to another"

There are some slides [here](https://docs.google.com/presentation/d/e/2PACX-1vTgqXyZtGq5Fnl3i7cW9ayAa48GZZyr8n5EyMzpzdv8y5eaHt5EwpT7PoI1D-KHNK339E3xficX9g22/pub?start=false&loop=false) 

# Examples

In order to follow these exercises you need to [install Pandoc](https://pandoc.org/installing.html)
on your workstation. You will also find it useful to use `wget`.
MacOS, Linux and Windows PowerShell users should already have it installed,
if you are using `cmd` on Windows you can find `wget` for Windows [here](http://gnuwin32.sourceforge.net/packages/wget.htm))


## Convert Markdown to HTML

This wiki page is written in markdown, so let's convert it to HTML

1. Get a copy of this page. The easiest option is to run the command

```
wget -O Home.md https://raw.githubusercontent.com/wiki/alecthegeek/pandoc-intro/Home.md
```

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
The easy download command is

```
wget -O ConvertingWordDocumentsIntoMarkdown.docx https://raw.githubusercontent.com/alecthegeek/doc-api-old-skool/master/ConvertingWordDocumentsIntoMarkdown.docx
```

Create a text file in Pandoc flavoured Markdown format. This exports the textual information
from the `.docx` file

```
pandoc -f docx ConvertingWordDocumentsIntoMarkdown.docx  -t markdown -o file.pmd
```

The images must be exported separately.

In MS Word the easiest way to export the images is via “Save As” and using a file format of “Web Page (filtered)”. Note that these options may be different depending on the version of MS Word you are using.

**TIP**: Use a save filename of “`images.html`” an all the images in the document will then be exported to a subdirectory called “`images.fld`”.

Now edit the markdown file to add links to the exported images. For instance

`![Pandoc Workflow](images.fld/image001.png "MS Word files being filtered by Pandoc into Markdown")`

Depending on the complexity of you Word document you may need to make other manual edits as well

To check the content the easiest option is to convert the markdown to a PDF file for review. See below

## Convert Pandoc flavoured Markdown content to a PDF file

**NOTE**: You will need LaTeX installed on your system for this to work. The [TeX Live](https://www.tug.org/texlive/) distribution is available if you don't have LaTeX already installed.
MacOS users should install [MacTeX](https://www.tug.org/mactex/index.html) instead

This example uses the content generated in the previous example

```
pandoc -f markdown file.pmd --pdf-engine=pdflatex -o file.pdf  
```

and examine the output file file.pdf
