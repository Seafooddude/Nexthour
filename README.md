# Next Dollar

A New Zealand calculator that shows what an extra shift or a pay rise puts in your bank account after tax.

It's one plain HTML page with no build step. Everything is worked out in the visitor's browser and nothing they type is sent anywhere.

## Files

- `public/index.html`: the whole site (styles, page and calculator)
- `public/about/`: the About page and headshot
- `public/sitemap.xml`, `public/robots.txt`: for Google. Update the dates in the sitemap when a page changes
- `public/fonts/`: the Hanken Grotesk font and its licence
- `public/_headers`: security settings for Cloudflare
- `public/404.html`, `public/favicon.svg`: not-found page and tab icon

Only the `public` folder goes on the website.

## Hosting

The site runs on Cloudflare Workers at https://nextdollar.co.nz/. Its settings, including the web addresses, are in `wrangler.jsonc`.

Every push to `main` updates the live site.

## Updating the rates

The rates are in one block near the top of the first script in `public/index.html`, starting `const R={`.

- **Every 1 April:** tax, ACC, student loan, Working for Families, KiwiSaver and minimum wage. The tax year and dates also appear in the page header and footer.
- **Each quarter:** the 3.7% price rise (Stats NZ). It appears in the `cpi` field and in the footer.
- **If the temporary $50 a week for families ends:** change `inWork:7670` to match Inland Revenue, and remove the footer sentence about it.
- **August 2028:** casual holiday pay changes from 8% to 12.5%.

Estimates are general information, not financial or tax advice.
