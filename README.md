# conference-contact-capture

A single Markdown file you give to your own AI. It builds you a phone-friendly app that turns photos of conference badges and business cards into one clean contact list, with your notes and meeting transcripts attached to each person, ready to export.

**The file:** [`conference-contact-app-prompt.md`](conference-contact-app-prompt.md)

There is no app to install from this repository. The file is the product: it is a detailed build brief, and your AI writes the app for you.

## How to use it

1. Open the file on GitHub, then press **Raw** (or **Download raw file**) and copy or save the whole thing.
2. Open Claude (the Claude app or claude.ai works best) and upload or paste the file. Say: *"Build this for me. Ask me at most two questions first."*
3. Open the result on your phone and scan two or three real badges **before** the event.

You can edit the settings table at the top of the file before sending it: theme, default export format, extra fields per contact, language, and (for the standalone version) model provider and hosting.

## What you get

- Take a photo of a badge, business card, slide or lanyard. A vision model reads it and fills in name, title, company, email, phone and more. QR codes (vCard/MECARD) are decoded first.
- Anything uncertain is flagged for a quick check. Possible duplicates are flagged and can be merged.
- Two-sided cards: the back of a card often shows only a company. The app prompts you to add it to the right contact.
- Notes for each person, plus a box to paste notes or a transcript from whatever notetaker app you use, with a one-tap summary and follow-ups.
- Export to Markdown (default), CSV or JSON, per conference. Photos are not exported.
- When you are sure you have exported everything, delete one conference's data in one step, with warnings if anything wasn't exported.

## What it looks like

[`docs/conference-app-screenshots.pdf`](docs/conference-app-screenshots.pdf) has three iPhone screenshots of the version built inside the Claude app: the contact list, a contact with both sides of a business card attached, and the notes and transcript box. Phone numbers and some other details are covered. The notes box is labelled with the notetaker the author happens to use. Yours will say whatever you choose.

## Two ways it can be built

- **Target A: a page inside Claude.** Uses the platform's own model calls, private storage, file storage and downloads. Nothing to host, no API key.
- **Target B: a standalone static web app.** Plain HTML, CSS and JavaScript with no server. Stores data in the browser (IndexedDB), and you paste your own API key (Anthropic, or an OpenAI-compatible service). Needs HTTPS hosting such as GitHub Pages or Netlify.

The brief tells your AI which to choose and how to handle each.

## Privacy: please read

You will be storing **other people's personal details**. Check the conference's rules about scanning badges and any privacy law that applies to you (for example GDPR or CCPA). The brief asks your AI to include a privacy note in the app, to keep API keys only in your own browser, and to make deleting a conference's data easy. Use fake contacts in any screenshots you share.

## Status and limits

- Written for Claude. It may work with other capable AIs, but results vary, and the brief has not been tested on other models.
- The page-inside-Claude version was built and used on an iPhone in the Claude app. The standalone version was built from this file by a separate, fresh Claude in an automated headless-browser test with a simulated model; it has not been tested on real phones or with every provider.
- Real camera behavior, real badge reading and real iOS Safari behavior vary. The brief asks your AI to say what it could not test. Scan a few real badges before you rely on it.

## License

MIT. See [LICENSE](LICENSE). Provided as is, without warranty.
