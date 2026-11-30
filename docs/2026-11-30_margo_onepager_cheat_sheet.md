# 2026-11-30: Margo Weaker asks for a one-page "cheat sheet"; one-pager built

Source: email thread "Dept", 2026-11-24 to 2026-11-29, pasted by the author on 2026-11-30 (David Shulman, then Margo
Weaker, Director, External Relations and Student Services). Phone numbers from the thread are not recorded in this
memo; the one-pager's contact block takes its details from the two Baruch email signatures in the thread.

## What the thread says
- David Shulman, 2026-11-29, on the partner edition sent 2026-11-28: "Much better. I would now recommend a design
  professional polish it up. When done, you should send this to President Wu and Dean Weber."
- Margo Weaker, 2026-11-29 (three emails): the partner edition is "great as backup", but industry readers need "a
  shorter cheat sheet to go with it. Like a cover letter - one page, bullet points, highlighting expertise, and the
  marketing pitch"; "in layman's terms what we offer, and then have them be able to connect how this relates to their
  'problems'"; "It is our calling card and has to speak for us. It should be a one-pager." Tariq, Benjamin, Daniel and
  her cousin (marketing) agreed. She has ideas for it if the author wants to go that way.
- Author to Margo, 2026-11-29: blast the David-approved version to everyone through the Institute; a shorter industry
  piece to share selectively. Author to the assistant, 2026-11-30: "I think we also need a one page teaser."

## What was built
`Research_Partnerships_OnePager_Nov2026.pdf` (1 page, sans design of the brief): header "Your Questions. Our
Research."; Who we are (3 bullets); What we can do for your organization (5 bullets = the industry edition's
PROPOSED engagement modes, condensed); Where our research meets your questions (7 rows: a question in the reader's
words, a one-sentence finding, the faculty member; all numbers copied from the partner edition's page 4 and faculty
pages); Why Baruch (convening, Institute reports); How an engagement works (scope, confidentiality, independence,
deliverables = the industry edition's PROPOSED working terms); Start a conversation (author and Margo Weaker, details
from their email signatures); footer pointing to the eleven-page Faculty Research Highlights.
Content `booklet/content/onepager.py`; builder `booklet/build_onepager.py` (fails if the page overflows).
Copy in `Dropbox/Yildiray_Eun/Faculty Publications/`.

## Before it goes out (author)
1. Confirm the five engagement modes and the four working terms (unconfirmed since the industry edition, 2026-11-23).
2. Confirm the two contacts and whether Margo's office line belongs on it; add the Institute's general email if wanted.
3. Margo offered her own ideas for the one-pager: send her this draft and fold in what she adds.
4. David's advice to have a design professional polish the partner edition, and to send it to President Wu and
   Dean Weber, is the author's call; the one-pager uses the same design and would go to the same polish.

## Margo's reply (2026-11-30) and the revision
Margo (email, 2026-11-30, pasted by the author): "this is great"; fine with her name on it; the "what we can do"
bullets "all seem reasonable" and she sees no reason they could not be delivered (she asks the author whether he sees
a problem); questions on Why Baruch: "the room, not just the journal" is unclear (who is in the room?); the Speaker
Series line read as more than one executive from BXP and "in December" is stale from tomorrow (she suggests
past/future speakers); the forum line should add private-sector professionals with an adjective that shows they are
experienced and well known; and a short plug for the breadth of topics the faculty cover.

Changes (`booklet/content/onepager.py` WHY; rebuilt, one page, Dropbox copy synced):
- "The room, not just the journal" replaced by "Industry leaders on campus"; the Speaker Series now names each
  speaker with the date of the talk: Owen Thomas, Chairman and CEO of BXP (May 2026), and Eli Simon, CEO of Simon
  Property Group (December 9, 2026). Dates instead of tenses, so the line stays true after December 9.
- Forum: "with the city's housing agencies and senior executives from the private sector" (the poster lists a
  CEO/founder, a chief investment officer, a company president, managing directors at Goldman Sachs and Nuveen,
  an executive director at JPMorgan Chase, a principal and senior vice presidents).
- New bullet "Breadth of expertise": the six topic areas of the industry edition's expertise map.
- "Applied work on the city" shortened (Roundtable "with industry and public-policy leaders") to keep one page;
  type leading and table padding tightened slightly in the builder.
- Sonnet audit (2026-11-30, round 1): every claim supported by partners.py, industry.py and the poster; rest of the
  page unchanged; layout clean; nothing goes stale after December 9. One cosmetic note (NYC EDC is an economic
  development agency, not a housing agency) left as is. No fixes, so no second round.

Draft reply: `docs/email/2026-11-30_to_margo_reply.md`.
