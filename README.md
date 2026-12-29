# Gem & Jo's 40th Birthday

Live at https://gemandjo.websitesbynick.co.uk/ (GitHub Pages, custom domain set on nickcaplan's Cloudflare DNS as a DNS-only CNAME to nickcaplan.github.io).

The invite page for Gem and Jo's 40th: Saturday 6 February 2027, from 7.30pm at Hideaway, Thames Ditton Marina, Portsmouth Road, Surbiton KT6 5QD.

Static site, no build step. `index.html` holds the markup, styles and script.

## Files

- `index.html` — the page: hero, countdown, details, getting there, RSVP, footer.
- `map.jpg` — static map of the marina, dark themed, from OpenStreetMap data (© OpenStreetMap contributors). Regenerate if the venue changes.
- `invite.jpg` — the original invite, linked from the footer as "Save the invite".
- `social.jpg` — 1200x630 link preview used by WhatsApp and other apps.
- `social.html` — the source for `social.jpg`. Screenshot it at 1200x630 to regenerate.
- `favicon.svg` — gold sparkle.

## RSVP

Replies post to a Google Form, and that form's responses are linked to the spreadsheet **Gem & Jo's 40th - RSVPs** in Nick's Drive. No account, no paid plan, nothing to renew.

- Form (editor): https://docs.google.com/forms/d/18kYfdZ5BUQVJr02jcLUu3Hl9un0-ejCD7Fu1SWT-Yd8/edit
- Spreadsheet: https://docs.google.com/spreadsheets/d/12bRiPiSxqH70XwOh8fcQs9PAxM691Ob6RG0c5w2qR3o/edit

The page posts to the form's `formResponse` endpoint with `mode:"no-cors"`, so the browser cannot read the reply; a resolved request means Google accepted it, and the row lands in the sheet. Because of that, a network failure is the only case the page can report.

The entry ids in `index.html` (`RSVP_FIELDS`) belong to that form's questions, in this order: name, can you make it, how many of you, who's coming, anything we should know, a song for the playlist, a note for Gem and Jo. If the form is rebuilt or a question is added, those ids change: read them from the form's published page (they appear in the page's hidden inputs, in question order) and update the map.

To check the replies, open the spreadsheet, or the form's Responses tab.
