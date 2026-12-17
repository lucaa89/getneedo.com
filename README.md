# needo — website

Source of [getneedo.com](https://getneedo.com), the website of **needo**: a Rome-based service that connects families of older adults with university students for occasional visits (company, errands and shopping, help with phones and technology, small tasks around the house).

The site is plain static HTML, CSS and JavaScript. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to edit and deploy the site.

## Pages

| File | URL | What it is |
|---|---|---|
| `index.html` | `/` | Home page for families |
| `prenota.html` | `/prenota` | Booking request form |
| `studenti.html` | `/studenti` | Page for students |
| `unisciti.html` | `/unisciti` | Student application form |
| `aziende.html` | `/aziende` | Page for companies |
| `chi-siamo.html` | `/chi-siamo` | About us |
| `404.html` | — | Not-found page |

## Forms

The forms on the site (booking requests, student applications, company contacts, waiting list) send their data with `fetch` to a **Google Apps Script** web app linked to the team's Google Sheet. The script saves each submission as a row and emails an alert to the team.

## Contact

team@getneedo.com
