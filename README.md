# PDF Tools

Everyday PDF jobs in one page, done entirely in the browser. Files are never uploaded.

**Open it:** https://janmeet-pixel.github.io/pdf-tools/

| Tool | What it does |
|---|---|
| Shrink | Gets a PDF under a size limit (1 MB by default): repack, then recompress pictures, then pages-to-pictures as a last resort |
| Combine | Joins several PDFs into one, in list order; numbered names sort by number |
| Organize pages | Reorder, rotate, delete or extract pages from thumbnails |
| Split | One file per page, every few pages, or at typed ranges; pieces come back in a zip |
| Images to PDF | JPG, PNG, WebP or GIF, one per page |
| PDF to images | PNG or JPG per page at 100 to 300 dpi |
| Page numbers | Stamps numbers in a chosen corner and style |
| Watermark | Faint text such as DRAFT across every page |

Everything is in `index.html`. It loads pdf-lib, pdf.js and JSZip from cdnjs.
It cannot open password-protected PDFs.
