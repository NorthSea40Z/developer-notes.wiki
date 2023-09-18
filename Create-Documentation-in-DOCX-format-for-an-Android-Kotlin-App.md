1. Use Dokka to generate HTML documents. [https://kotlinlang.org/docs/dokka-get-started.html](https://kotlinlang.org/docs/dokka-get-started.html)
2. Convert and merge HTML documents to a single DOCX:  `pandoc -f html -t docx -o test.docx -- -*.html`
    * [https://stackoverflow.com/questions/32755607/convert-html-to-docx-using-pandoc](https://stackoverflow.com/questions/32755607/convert-html-to-docx-using-pandoc)
    * [https://easoncao.com/remove-filename-start-with-dash-in-linux/](https://easoncao.com/remove-filename-start-with-dash-in-linux/)
3. Manually edit docx in LibreOffice.
    - Add Frontpage, Copyright announcement
    - Add table of content
    - Add page numbers