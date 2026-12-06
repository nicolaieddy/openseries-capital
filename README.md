# OpenSeries Capital

Landing page for OpenSeries Capital (openseries.capital): the index fund for the private market, a US interval fund in development, designed to track the Morningstar PitchBook Unicorn 20 Index (Morningstar ID F00001SCV3).

One static page, no build step and no dependencies: `index.html`, `favicon.svg`, `apple-touch-icon.png`, `vercel.json`, plus `downloads/` for the draft fund factsheet (PDF).

Index constituents and index performance on the page are as at 31 October 2026 (source: Morningstar). Refresh them after each quarterly reconstitution.

## Deploy

Vercel: import this repository (framework preset "Other", no build command, output directory `.`). Every push to `main` deploys.

## Contact form

Submissions post to FormSubmit (`ENDPOINT` in the script at the bottom of `index.html`) and arrive by email. The first submission triggers a one-time activation email to the receiving inbox; nothing is delivered until it is confirmed. After activation, FormSubmit offers a random alias to use in place of the address.

## Before the fund is offered

Fund counsel to review all copy, the comparison table and the footer notices.
