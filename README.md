# Ledger — waitlist page

Landing page and waitlist for Ledger, a personal finance app that syncs your banks, sorts every transaction, and only asks when it's unsure.

Live at https://vaidikv.github.io/ledger/ · Screens show sample data.

## How it works

- One static page, `index.html`, served by GitHub Pages from `main`: a push to `main` is live in about a minute. There is no build.
- The waitlist form posts to `https://www.vaidikv.me/api/waitlist`, which is `app/api/waitlist/route.ts` in the portfolio repo. Signups are kept there, not here. Use the `www` address: the bare domain redirects, and browsers refuse that for this request.
- That route accepts only its own site and `https://vaidikv.github.io`. If this page moves to another domain, change `LEDGER` in the route first, or the form stops working.
- To test without signing up, submit `a@b`: the API refuses it, and the page should say "That address doesn't look right."
