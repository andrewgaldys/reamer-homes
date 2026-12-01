# Reamer Homes website

Website for Reamer Homes Wind Mitigation & Four Point Inspections, live at [reamerhomes.com](https://reamerhomes.com). Plain HTML, CSS, and JavaScript with no build step, hosted on GitHub Pages from the `main` branch.

| Path | What it is |
| --- | --- |
| `index.html` | Homepage |
| `quote/` | Quote questionnaire that ads link to |
| `quote/config.js` | The questions, prices, and where finished quotes are sent |

## How quotes reach Brian

Each finished quote is emailed to brianr@reamerhomes.com through [FormSubmit](https://formsubmit.co), which is free and needs no account. The email lists the quote shown, the customer's contact details, and every answer, and replying to it goes straight to the customer.

The first quote ever submitted sends Brian an "Activate Form" email from FormSubmit. Quotes are held until he clicks it, then delivered.

## Instant prices

Customers see a price only after the sample numbers in `pricing` in `quote/config.js` are replaced with Brian's real prices and `confirmed` is set to `true`. Until then they get the "Brian will follow up with your quote" screen.

## Trying the form without emailing Brian

Add `?preview` to the quote page address: [reamerhomes.com/quote/?preview](https://reamerhomes.com/quote/?preview). Nothing is sent, and the last screen lets you switch between the two endings.

Ad links can add `utm_*`, `gclid`, or `fbclid` parameters to `quote/`. They are included in each quote email.
