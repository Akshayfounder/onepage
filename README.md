# One Page

Turns a list of questions and answers into a printed A4 revision sheet. No account, no app, no data, no phone at study time.

## Why

Most study tools assume a smartphone, a data plan and an account. In a lot of classrooms and homes that is exactly what is missing: one phone is shared, data is bought by the megabyte, and the evening is short. Paper is the cheapest, most reliable study surface there is, and nothing on the web is built for it.

One Page takes the format a student already has, a list of questions and answers, and lays it out as a printable sheet with a tick box for "got it" and "again" on every card. Print it, fold the answer strip under, work through the questions, tick what stuck.

## What it does

- Paste questions and answers, one per line, as `question | answer`
- Set the title, subject and cards per row (1 to 3)
- Print, or save as PDF, on one A4 page
- Copy the same set as plain text, for SMS or WhatsApp

The sheet prints as one page with no interface chrome, because the print stylesheet hides everything that is not the sheet.

## How it works

Everything runs in the browser in one HTML file. The parser splits each line at the first `|`, the layout uses a CSS grid that follows the cards-per-row setting, and the print stylesheet sets an A4 page size and removes the tool. There is no build step, no dependency, no network call, and nothing is stored.

## Run it

Open `index.html`. That is the whole install.

## Screenshot and sample output

- `shot.png` is the tool with the example deck
- `onepage.pdf` is exactly what comes out of the printer, one page

## Licence

MIT.
