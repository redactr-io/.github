![Redactr](banner.svg)

# Redactr

Full-depth PDF redaction for developers. Send a document, get it back clean. We process your files, then forget them.

Most redaction tools apply a visual layer over sensitive content. The original text stays in the file, selectable, searchable, and exposed. Redactr removes content from the document itself. The data is gone, not just out of sight.

## What we build

### [pdf-core](https://github.com/redactr-io/pdf-core)
The open-source PDF processing engine that powers Redactr. Built on PyMuPDF. Handles full-depth redaction, annotation processing, and document manipulation. Packaged as a Docker container for easy self-hosting.

## The hosted API

If you'd rather not run your own infrastructure, [redactr.io](https://redactr.io) offers a hosted API with LLM-powered sensitive data detection, bring-your-own-storage support, and straightforward per-page pricing.

- Documents are processed in memory and never stored
- AI-powered detection for names, addresses, ID numbers, financial data, and more
- Works with any language or framework

## Links

- [Website](https://redactr.io)
- [Documentation](https://redactr.io/docs)
- [Pricing](https://redactr.io/#pricing)
- [Verify a PDF](https://redactr.io/verify): check whether your existing redactions are real
- [Get early access](https://redactr.io/#signup)
- [Contact](mailto:inbox@redactr.io)
