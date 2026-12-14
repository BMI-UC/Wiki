# Pandoc

[pandoc](https://pandoc.org/) is a document converter for (mostly) hypertext
markup formats. This includes markdown, html, typst, epub, etc. It can be used
to generate pdf, presentations, etc from text files.

## Using pandoc

```markdown
# Hello markdown

This is a markdown file (markdown_test.md)
```

```shell
pandoc -f markdown -t html markdown_test.md -o html_test.html
```

results in this html file:

```html
<h1 id="hello-markdown">Hello markdown</h1>
<p>This is a markdown file (markdown_test.md)</p>
```

## Using pandoc on the cluster

There is an environment module:

```shell
module load pandoc
pandoc --help
```
