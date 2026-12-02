# Lead Revival — handoff

Luka Vidaković is the user. He writes in Croatian. Reply in Croatian. He prefers working directly in the code. Do not commit or push unless he asks. Do not deploy unless he asks.

The product is one static file, `index.html`, plus `fonts/Satoshi-Variable.woff2`. No framework, no backend, no extra pages. It is a sales demo of Lead Revival: the product emails a company's old cold leads and the page is that company's inbox, with results on top. The company in the story is Pavletić gradnja d.o.o., Zagreb, `upiti@pavletic-gradnja.hr`. The audience is construction and real-estate owners. In a few seconds they should see that old leads are replying and that those replies are worth money.

## How to open it

From this folder:

```
python -m http.server 8765
```

Then open `http://127.0.0.1:8765/index.html`. `file://` does not work in the Cursor browser.

Hashes:

- No hash or `#hr`: live Croatian. Splash first. Timeline starts only after Pokreni.
- `#en`: live English. Button label is Start.
- `#en-still` and `#hr-still`: final frozen state for screenshots. No splash, no language switch, no count-up, no arriving mail.
- `#en-gif` and `#hr-gif`: 600×760 capture layout. Sidebar hidden, firm message and composer hidden, no splash. Arrivals at 1700 ms and 4600 ms.

A tiny script in the head adds `html.no-splash` before paint when the hash contains `still` or `gif`.

## Numbers

These are derived from the `MAIL` array. Do not hardcode a second set of totals.

- Mid-range demo economics (realistic small-business month): emails sent stay at 64.
- Five revived threads with euro amounts. Amounts sum to 5000.
- Two of those arrive later: Stjepan 1100, Elena 900.
- Before those two: 3 revived, revenue 3000 (Katarina 950, Dario 1150, Ivana 900).
- After Stjepan: 4 and 4100.
- Final valued: 5 and 5000.
- The remaining threads are follow-ups with no euro amount (including Filip, Marina, Petar, Ana). A waiting mail must not contain `€`.
- Goran’s live reply still appears without a listed amount; revenue stays 5000.
- On arrival, counters snap to `targets()`. They must not tween through a wrong total.
- `window.__audit` must stay `[]`. `audit()` checks the revived count (5), the sum (5000), and that each revived body plus quote contains the formatted amount.
- Money format: English `€1,150`, Croatian `1.150 €`.

## Behaviour that is already decided

- `arrive()` adds the row and updates the counters. It does not call `select()` and it does not scroll the list. If Luka has a mail open, a new mail must leave that mail open.
- An opened thread is chronological, oldest first. The firm message (Pavletić gradnja, chip Company / Firma) is above the client reply (chip Client / Klijent). A follow-up with no reply shows only the firm message and the waiting note.
- The composer sits under the thread. Suggestion chips fill the box. They can be edited. Send appends that text as a new firm message in the thread. Sending does not change the counters. Drafts are kept per mail and language. Croatian greetings use `HR_VOCATIVE` (Stjepane, Gorane, Petre, Ivane, Filipe, Borise).
- Live mode shows the splash until Start / Pokreni. Refresh brings the splash back. Language switch after start calls `boot()` and restarts the count-up.
- Initial selection is Katarina in live and gif, Elena in still. The select on boot does not open the phone reader.
- At 860 px and below, except gif mode, the inbox is a list. Choosing a mail sets `body.reading` and the reader covers the screen. The back button clears `reading`. Folder changes also clear it. Desktop layout is unchanged: sidebar 220 px, list 432 px, reader beside them.
- Palette is the Noddra set already in `:root` (ink `#0d1f28`, teal `#003547`, cyan `#6fe7df`, deep `#01293a`). The font is Satoshi, the variable woff2 in `fonts/`. Do not swap the font or the palette unless Luka asks.
- Croatian copy must read as if a Croatian owner wrote it, not as a translation.
- React Bits was postponed. This page cannot take React components as-is.

## Git and Cloudflare

Repository: https://github.com/vidakovicluka21/lead-revival-kingic

Branch: `main`. Remote is `origin`.

Live site: https://lead-revival-kingic.pages.dev

That Pages project was created by direct upload (`npx wrangler pages deploy . --project-name lead-revival-kingic`). It does not watch GitHub. A push to `main` does not update the site. Cloudflare's own docs say a direct-upload project cannot be switched to Git in Settings.

To make pushes deploy themselves, delete that project (Settings, General, Delete), then create a new Pages project with Import an existing Git repository:

- repository `vidakovicluka21/lead-revival-kingic`
- project name `lead-revival-kingic` if that hostname should stay
- production branch `main`
- framework preset None
- build command empty
- build output directory `/`

Until that exists, update production only with Wrangler from this folder. The machine that last deployed is already logged in. Another machine needs `npx wrangler login` first. Do not commit `.wrangler/`. It holds the local Cloudflare account cache.

## Assets

`lead-revival-en.png`, `lead-revival-hr.png`, `lead-revival-en.gif`, and `lead-revival-hr.gif` are stale. They show the old warm palette, from before Satoshi, the splash, the thread layout, the composer, and the mobile layout. Do not regenerate them unless Luka asks.

If he does: PNG under 300 KB, cards plus the top of the inbox, one per language, from the still hash. GIF 600 px wide, 6–8 seconds, under 1 MB, one per language. The first GIF frame must already show the real pre-arrival numbers (64 / 3 / 3000), not zero. Still and gif hashes must not show the splash or the language switch. Capture that worked before: Playwright with installed Edge (`channel="msedge"`), Pillow, and the imageio-ffmpeg binary. PowerShell rejects `&&` and `\"` inside `python -c`. Write a `.py` file, run it, delete it.

## Leave alone unless asked

No login, settings, charts, or extra pages. No new frameworks. Do not change the story totals. Do not make a new mail steal the open thread.
