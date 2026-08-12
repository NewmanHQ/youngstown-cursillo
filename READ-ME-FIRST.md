# Youngstown Cursillo — new website

Ten pages, ready to put on a host. Open `index.html` in any browser to look
around; every link works straight off the disk, no server required.

```
index.html               Home
what-is-cursillo.html    What is a Cursillo?   ← brand new, see below
calendar.html            Calendar of events
ultreya.html             Ultreya & group reunion
school-of-leaders.html   School of Leaders
about.html               About us
secretariat.html         Secretariat
apply.html               Candidate & team applications
support.html             Appeal / support the center
contact.html             Contact
_source/                 Build files, if you'd rather edit in one place
```

---

## Six things that need a human before this goes live

**1. Confirm the Ultreya and School of Leaders dates.**
The old site still listed 2025. Rather than leave the calendar stale, I worked
the dates forward from the standing schedule the site already publishes —
second Thursday downtown, fourth Tuesday in Columbiana, third Wednesday every
other month for School of Leaders. **Somebody on the Secretariat has to check
these against the real list**, especially around holy days and holidays that
push a meeting. There's a note saying as much on the page; delete it once
they're confirmed.

**2. Re-host the three PDFs.**
`apply.html` still points at the old WordPress URLs. Download the candidate
application, sponsor guidelines, and team application, drop them in a `/forms`
folder next to the HTML, and change the three links. If the domain moves off
WordPress before that happens, those links go dead.

**3. Fill in the weekend fee.**
On `what-is-cursillo.html` the answer to "What does it cost?" says there's a
fee without naming a figure, because I don't know it. Put the number in — it's
one of the two or three things people most want to know before they'll ask.

**4. Decide about the published email addresses.**
`secretariat.html` carries the same personal addresses as the old site, so
nothing new is exposed. Still, eight personal inboxes on a public page is an
invitation to spam. Worth considering role aliases
(`treasurer@youngstowncursillo.com`, and so on) that forward wherever you like
and survive a change of officer.

**5. Drop in photographs.**
Two dashed placeholder boxes are waiting — one on `calendar.html` for the
picnic pavilion, one on `about.html` for the Bonnín-and-Benedict picture from
the old site. Replace the whole `<div class="photo">…</div>` with:

```html
<div class="photo"><img src="pictures/picnic.jpg" alt="Cursillo families at the picnic pavilion"></div>
```

The old weekend photos are worth rescuing off the WordPress site before it
goes away. The home page has room for a band of them if you want one.

**6. The newsletter.**
I left it off. The most recent issue on the old site was June 2017, and a
"Current Newsletter" link nine years out of date does more harm than no link.
If it's coming back, say the word and I'll add the page.

---

## What changed, and why

**A "What is a Cursillo?" page now exists.** This was the real hole. The old
site opened on the New Evangelization and Region III org structure — which
matters to people already in the movement, and means nothing to the person a
friend just invited. The new page explains the three days, the Fourth Day, and
the vocabulary (*ultreya*, *palanca*, *rollo*, *group reunion*), and answers the
six questions people actually ask before saying yes.

**One correction.** The old About page put the National Cursillo Center in
"Jerrell, Texas." It's **Jarrell**. Fixed — but check me on it.

**The calendar is one page instead of four.** Weekends, picnic, Ultreya, and
School of Leaders now all appear on `calendar.html`, with the detail pages
still there for people who want it.

**The design.** The palette comes from Mallorcan tile — the movement started
there in 1949 — glazed cobalt, ochre, and iron-oxide red against limewash.
The mark running under the headline is the site's one flourish: three bounded
days, then a fourth line that runs off the edge with an arrow instead of a
stop. It's the whole idea of the Fourth Day in one graphic, and it repeats
small in the logo.

Type is set large on purpose. A good share of this community is reading on a
phone held at arm's length.

**Accessibility.** Skip link, visible keyboard focus, real headings, labelled
tables, honest colour contrast, and the one animation stops for anyone who's
asked their machine to reduce motion.

---

## Editing it

**The quick way.** Every page is a single self-contained file. Open one in a
text editor, find the words, change them. Look for `<!-- EDIT ME -->` comments
at the spots that go stale — the "next up" cards, the weekend dates, the PDF
links.

The catch: the styling is copied into all ten files. Change a colour in one
and the other nine won't follow.

**The tidy way.** `_source/` holds the build files. With Python installed:

```bash
cd _source
python3 build.py
```

- `theme.py` — every colour, font, and spacing rule, all in one block at the top
- `layout.py` — header, footer, nav, contact details, the Fourth Day mark
- `pages_a.py` / `pages_b.py` — the words on each page

Change the phone number in `layout.py` and it updates on all ten pages at once.
`TODAY` at the top of `pages_b.py` is what greys out past dates and flags the
next one; rebuilding refreshes that automatically.

---

## Putting it online

It's plain HTML, so almost anything will host it, most of them free:
**Netlify** or **Cloudflare Pages** (drag the folder onto the page and you're
done), or **GitHub Pages**. Point `youngstowncursillo.com` at whichever you
pick and the address stays the same.

Two things the old setup did that you'll want to keep an eye on: the
WordPress.com footer advert disappears with this, and so do the cookie banner
and the comment boxes that were sitting at the bottom of every page collecting
nothing.

Fonts (Vollkorn and Alegreya Sans) load from Google. If you'd rather not call
out to Google at all — some parishes prefer that — self-hosting them is a
twenty-minute job and I can set it up.
