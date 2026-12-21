# pdf.js 4.10.38 for Phoenix Photo

Phoenix Photo (1.14.0 and later) turns PDFs into photos in the Library. Its server fetches these two files from this website and checks each against a SHA-256 fingerprint built into that version, so a changed file is refused.

- `pdf.js`: pdf.js legacy build (`pdfjs-dist` 4.10.38, `legacy/build/pdf.min.mjs`) turned into a classic script with esbuild (`--format=iife --global-name=pdfjsLib`).
- `pdf.worker.mjs`: the matching worker (`legacy/build/pdf.worker.min.mjs`, run through esbuild for ASCII output).
- `LICENSE`: pdf.js is Copyright Mozilla and contributors, Apache License 2.0.

These files are made by Phoenix Photo's packager (build2.py). Don't edit them by hand.
