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
