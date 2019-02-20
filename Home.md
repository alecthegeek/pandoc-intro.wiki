A short introduction to the Pandoc document processing tool for newbies.

## What is Pandoc?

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
wget https://raw.githubusercontent.com/wiki/alecthegeek/pandoc-intro/Home.md
```

2. Now run command

```
pandoc -f markdown -t html -o index.html Home.md 
```

If you open the index.html file your browser yuo should see a simple web page with the correct headings and links.


#TODO: Add more examples




