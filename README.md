# FROSTLINE Sewer Payslip

A single-page payslip for FROSTLINE sewers. You can:

- pick products from a dropdown and upload a photo of each product
- enter quantity and rate per piece
- tick the Rush fee, and add Others charges with a description and price
- add expenses or deductions
- choose Cash or GCash
- sign on screen
- save the payslip as a PNG or a PDF

## Deploy on GitHub Pages

1. Create a new repository on GitHub, for example `frostline-payslip`.
2. Upload `index.html` (and this README) to the root of the repository.
3. In the repository, go to **Settings > Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose the `main` branch and the `/ (root)` folder, then press **Save**.
5. After a minute or two, the page will be live at `https://YOUR-USERNAME.github.io/frostline-payslip/`.

## Notes

- Everything runs in the browser. There is no server and no build step.
- Fonts load from Google Fonts. The PNG and PDF export libraries (html2canvas and jsPDF) load from cdnjs, so the page needs an internet connection.
- The rate card and Rush fee are saved in each browser's local storage. Product photos and signatures clear when you start a new payslip or reload the page.
