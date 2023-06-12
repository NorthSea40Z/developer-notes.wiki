1. Use Dokka to generate HTML documents.
2. Convert and merge HTML documents to a single DOCX:  `pandoc -f html -t docx -o test.docx ./*.html`
3. Manually edit docx in LibreOffice.
    - Add Frontpage, Copyright announcement
    - Add table of content
    - Add page numbers