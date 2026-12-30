# bin
this is just some handy scripts I'd like to keep common across my linux machines

### pdf2txt
A Python script to convert a single PDF or all PDFs in a directory to text using `pdftotext -layout -nopgbrk`.

```bash
# Convert a single file
pdf2txt document.pdf

# Convert all PDFs in a directory
pdf2txt ./documents/
```

### new-c-project
A Python script to start a new C project from my `cs-template` repo: clones it, keeps one profile (`embedded`, `app` or `app-mt`), fills in the project name and makes the first commit.

```bash
# Create ./my-tool from the app profile
new-c-project app my-tool

# Create it somewhere else, and run its checks right away
new-c-project app-mt my-server --dir ~/projects --check
```

The template's URL comes from the `CS_TEMPLATE` environment variable, or from `--template`:

```bash
export CS_TEMPLATE="user@host:/path/to/cs-template.git"
```
