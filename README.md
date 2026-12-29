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

The form is complete and validated, but it does not send yet. Everything is controlled by one constant at the top of the script in `index.html`:

```js
var RSVP_EMAIL = "";   // the hosts' inbox
```

Set it to the address Gem and Jo want replies at and the form starts sending. It posts to FormSubmit's free endpoint for that address (no account, no plan, no sign-up), with the guest's answers laid out as a small table in the email. If the request fails, it falls back to opening the guest's own mail app with the reply filled in, so nobody is stranded.

While `RSVP_EMAIL` is empty the Send button is disabled and the page says RSVPs open shortly, so nobody can reply into nothing.

One thing to do once the address is set: the very first submission triggers a one-off activation email from FormSubmit to that address. Click the link in it, and every reply after that arrives normally.

A private list of who is coming, rather than an inbox, needs a service that stores submissions (Formspree, Netlify Forms, a Google Form). This page deliberately does not pretend to have one.

## Notes

- Unlisted: `robots.txt` and a `noindex` tag keep it out of search engines. Anyone with the link can open it.
- Countdown target is `START` in the script: 6 February 2027, 19:30 GMT.
- Dress code colours, the calendar entry and the taxi number are all in `index.html`.
