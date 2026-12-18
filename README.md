# FileFlip starter site

Static browser-side document converter MVP. Open `index.html` in a modern browser with an internet connection. Conversion libraries load from CDNs. The selected files are processed in the browser; this project does not implement a file-upload backend.

## Included

- Excel (`.xlsx`, `.xls`, `.csv`) to PDF
- Selectable-text PDF to Excel (`.xlsx`)
- Word (`.docx`) to PDF
- Selectable-text PDF to Word (`.docx`)
- Responsive landing page, ad placeholder, draft privacy notice, and draft terms

## Known limits

- PDF-to-Excel and PDF-to-Word extract selectable text, not the original layout. Scanned PDFs need OCR, which is not included.
- Excel-to-PDF and Word-to-PDF may not preserve complex formatting, charts, fonts, or page breaks exactly. Review every output.
- The PDF-to-Excel conversion puts each detected text line into a single spreadsheet cell; it does not reconstruct table columns.
- Tamil glyph rendering in generated PDFs depends on the PDF library's font support. Test with real Tamil documents and add an embedded Unicode font before promising faithful Tamil output.
- Third-party browser libraries require connectivity and their CDN terms/availability can change. Pin and review production dependencies.
- Ad space is only a placeholder. No ads, analytics, cookie banner, custom domain, hosting, or payment service is configured.
- The privacy notice describes the current no-ads version. Update it and add legally required consent controls before enabling ads or analytics.
- The terms and privacy pages are starter text, not legal advice; adapt them to the actual operator, service, and applicable rules.

## Possible launch path

1. Publish this folder in a public GitHub repository; the included workflow deploys it to GitHub Pages when Actions-based Pages deployment is enabled.
2. Add your own domain later if you want one and configure its DNS.
3. Review the privacy and terms pages for your situation, and test with representative files, especially Tamil documents, large workbooks, password-protected PDFs, and scanned PDFs.
4. Add original help pages and FAQs for each conversion tool.
5. Apply to an advertising network after launch. Approval and revenue are not guaranteed.

## Monetization reality

Potential income sources include display advertising after approval, a paid tier for larger batches or OCR, or referral links to related tools. Revenue depends on qualified traffic, country mix, user experience, conversion costs, and operating expenses; a new site may earn nothing for a while. Avoid uploading user documents to a backend unless you design and disclose secure retention/deletion practices.
