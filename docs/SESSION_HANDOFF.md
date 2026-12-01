# SESSION HANDOFF: Department_mission

## START HERE

**Current state (2026-12-01).** The November 2026 edition is OUT: the partner edition's web page went to the Institute's
iContact list on 2026-11-30 at 17:16 (see the 2026-11-30 evening blocks); the partner page, PDF and photos are hosted in
`Dropbox/Yildiray_Eun/Newsletters/Research Updates/` with share links, and the only post-send correction (NYC Housing Market
Trends "2022 to 2026") is in every rebuilt output but not in the sent message. Current deliverables, all synced to
`Yildiray_Eun/Faculty Publications/` (md5 checked 2026-12-01): `_Partners.pdf` (11 pp, the edition that was sent, for funders and
the blast), `_Brief_v4.pdf` (9 pp), `_Brief_v3.pdf`, `_Brief_v2.pdf`, `_Brief.pdf`, `_Industry.pdf` (10 pp), the long edition
(72 pp) and `Research_Partnerships_OnePager_Nov2026.pdf` (1 p, Margo Weaker's cheat sheet, revised after her comments; reply
drafted in `docs/email/2026-11-30_to_margo_reply.md`, author sends). Nothing changed between the 2026-11-30 night block and this
entry; the 2026-12-01 session only refreshed this block. Earlier milestones: 2026-11-28 David Shulman's funding comments and
the partner edition; 2026-11-26 the brief shrank to 9 pp and the teaser email; 2026-11-25 the "sans" design; 2026-11-24
Heejin Yoon's profile revision. This folder is the working home for the Newman Department of Real Estate
research-identity project: a git clone of GitHub `yyildirim68a-png/Department_mission` (created 2026-11-23;
**still PUBLIC as of this entry**, see Open decisions). Two deliverables live here:
1. The six markdown drafts at the root (README, MISSION, RESEARCH_PILLARS, FACULTY_RESEARCH, STRATEGIC_DIRECTION,
   SOURCES): a discussion draft, not an adopted mission.
2. `Faculty_Research_Highlights_Nov2026.pdf` (72 pp: 19 published + 7 R&R summaries), `Faculty_Research_Highlights_Nov2026_Brief.pdf` (9 pp since 2026-11-26) and `Faculty_Research_Highlights_Nov2026_Industry.pdf` (10 pp, consulting/outreach; contact block still [verify]) (brief:
   for industry partners and promotional use; built by `booklet/build_brief.py`). The long one is
   November edition of the industry booklet. It adds Part I (research identity, three questions, faculty
   contributions, strategic direction) and per-faculty pipeline/recognition, and reproduces the October booklet's
   21 summaries verbatim (verified). A copy sits in `Dropbox/Yildiray_Eun/Faculty Publications/`. The October
   booklet (`Faculty_Research_Highlights_Industry_Summaries.pdf`, 51 pp) is untouched.
Dropbox-only (git-ignored): all PDFs (21 journal articles, 5 CVs, both booklets) and the confidential memo.

**Waiting on (2026-12-01).** The author to (a) send the one-pager and the drafted reply to Margo Weaker; (b) decide on David
Shulman's two suggestions (a design professional; sending the edition to President Wu and Dean Weber); (c) confirm the
PROPOSED engagement modes and working terms printed in the industry edition and the one-pager; (d) decide whether to commit or
revert the uncommitted edits to `.gitignore`, `FACULTY_RESEARCH.md`, `MISSION.md`, `RESEARCH_PILLARS.md`; (e) the standing
items below. Next edition: send the teaser with a button to the hosted page, or keep the pasted HTML under ~80 KB (Gmail clips
at 102 KB). The Eli Simon talk (Dec 9, 2026) is dated in every output, so nothing needs a rebuild after it.

**Waiting on (standing, from 2026-11-23).** The author to (1) switch the repo to private, (2) go through the [verify] list in
`docs/2026-11-23_booklet_nov2026_build.md` before the booklet goes out, (3) decide whether the three Maggie Hu
papers missing from the summaries should get summaries (they are now listed on her page as "not summarized"),
(4) supply a Yildirim CV, (5) confirm Heejin Yoon's title (TITLES in additions.py; ask him when replying to his 2026-11-24 email), review the self-contained Institute email (`docs/email/`, Option C, recommended) or choose A/B and resolve the [verify] items in the draft
`docs/2026-11-23_institute_research_update_email.md` (RETs link, Hu JBF co-author names and link, Gilbukh public
link, Yoon start date) and decide whether the update is annual.

**Reading order.** This file; `docs/2026-11-23_booklet_nov2026_build.md`; `docs/2026-11-23_institute_research_update_email.md` (email to the Institute list, draft); README.md and the five md drafts;
`booklet/README.md` for the build. `Faculty_Research_Summary_Prompt_Kyu.md` is Eunkyu's Oct 30, 2026 brief.
`docs/2026-11-23_research_identity_memo_CONFIDENTIAL.md` is the memo the author pasted (hiring material inside;
never into outward documents).

**Where files live.**
- Root: md drafts (tracked), both booklet PDFs and the brief (PDFs ignored by git).
- One folder per faculty member (plus `Eunkyu Lee/` for the Institute's Research Associate, CV only): `Heejin Yoon/`, `Joshua Coven/`, `Maggie Rong Hu/`, `Sophia Gilbukh/`, `Wei Li/`,
  `Yildiray Yildirim/`: journal PDFs (2022–2026) and, prefixed `CV_`, the CV supplied on 2026-11-23. No CV yet
  for Yildirim; https://yildiray-yildirim.com/publication.html and /working-papers.html were read instead.
- `booklet/`: extractor, content (original.json = verbatim summaries; additions.py = all new text), builder,
  verifier. Rebuild commands in `booklet/README.md`.
- Original CV locations: `BARUCH/NEWMAN REAL ESTATE DEPT/P&B Meetings and Annual Reports Faculty/Faculty
  AnnualReport/` (Coven, Gilbukh, Hu, Li) and `.../Recruitment/AY2025-2026/New Hire Heejin Yoon/` (Yoon).

**Key counts (source: file listings and verify_booklet.py, 2026-11-23 evening).** 21 journal PDFs: Yildirim 7,
Hu 7, Coven 2, Gilbukh 2, Li 2, Yoon 1; 7 R&R working papers (WP_*.pdf). Long edition 72 pages; 752 strings
checked (19 originals verbatim + 7 R&R summaries; two Hu non-real-estate articles excluded), 0 failures; every summary at most 2 pages. Brief 9 pages (v1 and v2) since 2026-11-26.

**Open decisions.**
1. Repo visibility: must be private (standing rule); `gh repo edit --visibility private` was blocked for the
   assistant. Author runs it or uses GitHub Settings.
2. Three Hu papers in her F26 CV absent from the summaries: JBF 180 (2025) 107543 onsite viewing; IJCHM 35(8)
   (2023) Covid P2P accommodation; JREFE 65 (2022) street-name fluency. Listed on her page; summaries need the PDFs.
3. Status conflicts between CVs and websites (Li fragmentation paper R&R at RoF vs submitted to JFQA; Gilbukh FHA
   paper title): website versions used, flagged in the build memo.
4. Yoon's 2024 Oxford Research Encyclopedia chapter is listed in his pipeline as a book chapter, not a journal article.

**Standing rules.** The department is not to be presented as urban economics; Joshua Coven is positioned in
institutional ownership and housing finance, with his R&R papers featured and labeled as under revision.
PDFs never go to GitHub (copyright + personal data); git tracks only text and code. All repos
private. Every number in the drafts and the booklet traces to a CV line, a public page or the October booklet.
Hiring tests, rubric weights and candidate names never enter outward-facing documents. Gilbukh price-to-rent
paper is 2023 (REE 51(2)), not 2022 as her CV says.

## 2026-12-01: handoff refreshed; no document changes
- Author typed "handoff". State checked: no file in the project is newer than the 2026-11-30 18:10 handoff; the nine root PDFs
  are md5-identical to their `Yildiray_Eun/Faculty Publications/` copies; the hosted partner page and PDF in
  `Yildiray_Eun/Newsletters/Research Updates/` carry the 18:09 rebuild (the "2022 to 2026" fix). Repo still PUBLIC
  (`gh repo view`: visibility PUBLIC, last push 2026-11-30 23:10 UTC). Tracked in git: the md drafts, `booklet/README.md`,
  the memos, the three 2026-11-30 email drafts and this handoff; `booklet/` code and content, `docs/web/`, `docs/email/`
  builders and outputs remain untracked (pre-existing). No Dropbox share links or phone numbers are in tracked files
  (checked with git grep); the links live only in the untracked builders.
- START HERE rewritten: current state as of today (edition sent, hosted copies, deliverable list) and a dated Waiting-on
  list ahead of the standing 2026-11-23 list. Memory entry updated. Committed and pushed (this file only).
- Next: author's items in Waiting on (2026-12-01). Nothing is scheduled; the Dec 9 Eli Simon talk needs no rebuild.

## 2026-11-30 (night): "2022 to 2025" was a typo; the NYC Housing Market Trends series runs to 2026
- Author, after the send: the quarterly NYC Housing Market Trends range "(2022 to 2025)" should be "2022 to 2026". The
  range had been read from the Institute's research page on 2026-11-23; the author's statement is now the source
  (comment above NEWMAN in `booklet/content/industry.py`). Fixed in the three places that carry it:
  `industry.py` NEWMAN text (brief/v2/v3/v4/partner page 2 and both web pages), `docs/email/build_institute_email.py`
  (long emails), `booklet/content/onepager.py` (Why Baruch bullet). Rebuilt: Brief, v2, v3, v4, Partners, Industry
  (does not print the range), one-pager (still one page), both web pages, both long emails. Verified by text
  extraction: no PDF or HTML output carries "2022 to 2025"; the long edition never did. Copies synced to
  `Yildiray_Eun/Faculty Publications/` (seven PDFs) and the partner page + PDF replaced in place in
  `Yildiray_Eun/Newsletters/Research Updates/` (Dropbox share links unchanged). The sent email of 17:16 carries the
  old "2025"; nothing to do about it. `docs/2026-11-23_institute_research_update_email.md` (a superseded draft)
  still says 2025 and is left as a record.

## 2026-11-30 (evening, 2): the blast went out; what was sent and how it reads
- SENT 2026-11-30 17:16 from the Institute's iContact account (from name "The Steven L. Newman Real Estate
  Institute", reply-to newman.institute@baruch.cuny.edu). Subject: "Baruch College Real Estate Faculty Research
  Highlights: November 2026". The author did not send the teaser: he pasted the whole partner web page
  (`Faculty_Research_Highlights_Nov2026_Partners.html`) as the email body, with a preheader he wrote ("Six faculty, 26
  featured studies: institutional landlords, agent commissions, headquarters relocations, the TBA market and CMBS
  risk retention."), an "In this issue" line of in-page anchor links, a gold "Contact the Newman Institute" mailto
  button, the Institute's postal address and the unsubscribe footer. iContact kept the page's style block and
  rehosted the photo. Copy of the sent message: `~/Desktop/Baruch College Real Estate Faculty Research Highlights-
  November 2026.eml` (Dropbox-only; not in git).
- Assistant read the sent message: text identical to the audited page (no typos found); rendered in Chrome, clean.
  Caveats reported to the author: (1) the in-page anchors ("In this issue", "(above)") do not work in most mail
  clients; (2) the HTML part is 100.5 KB quoted-printable against Gmail's 102 KB clipping limit, so some Gmail readers
  may see "[Message clipped]" with the contact block and unsubscribe hidden behind "View entire message";
  (3) Outlook desktop ignores grid/flex/sticky CSS, so the stat band and identity row stack vertically there.
  Next edition: send the teaser with the button to the hosted page, or keep the long form under ~80 KB.

## 2026-11-30 (evening): hosted in Dropbox; the iContact email now carries live links
- Author copied the partner web page, a PDF, the split teaser and the cover photo to
  `Dropbox/Yildiray_Eun/Newsletters/Research Updates/` and asked for "the link from the same dropbox folder" in the email.
  Found: the PDF he copied was the 18-page Chrome print of the web page (docs/web preview), not the 11-page partner
  edition; replaced with the edition (md5 33aaa500c0caf50332d4f1585626e1fd). Added `newman_hall_290x300.jpg`.
- Dropbox share links created through the author's Chrome session (dropbox.com), all set to "anyone with link can
  view" (the account default was "only people invited", which would have blocked recipients): the web page (HTML),
  the PDF, the 290x300 email photo, the cover photo. Dropbox renders the HTML in its file viewer (menu, fonts, anchors
  work; checked in the browser), but a relative image path does not resolve there, so the partner web page now loads
  the cover photo from the photo's share link with `raw=1` (`PARTNERS_PHOTO_URL` in `docs/web/build_research_page.py`;
  the default page keeps the relative file). The "Download the full edition (PDF)" button on the page's Institute
  block now points to the PDF link.
- `docs/email/build_teaser_email.py`: `PARTNERS_PAGE_URL`, `PARTNERS_PDF_URL`, `PARTNERS_PHOTO_URL` set to the
  Dropbox links; the split partner teaser has no [verify] lines left (button -> web page; "Prefer a PDF?" -> PDF;
  header photo -> raw link). Rebuilt; the rebuilt page and email copied over the Dropbox copies (same file names).
  The links are in the builders (tracked only via this handoff: `docs/web/` and `docs/email/` remain untracked).
- Caveats for the author: a Dropbox share link to an HTML file opens inside Dropbox's viewer with its own toolbar
  ("Open in", download, share); fine for a newsletter, but a Zicklin-hosted page would look cleaner. iContact may
  copy the header image into its own library when the HTML is pasted; if the photo does not show in the test send,
  upload `newman_hall_290x300.jpg` to iContact's image library and point the img tag at it.

## 2026-11-30 (afternoon, 6): split-header teaser, after the author's screenshot of a dean's annual-report email
- Author: "something like this that can go with the icontact email blast" (screenshot: navy title block left, campus
  photo right, centered bold tagline, one paragraph, big navy button). `docs/email/build_teaser_email.py` gained
  `TEASER_LAYOUT=split`: header row = navy block (350 px: white two-line department line, gold NOVEMBER 2026,
  FACULTY / RESEARCH / HIGHLIGHTS in 38 px white, gold bar) + 290x300 photo crop (`docs/email/newman_hall_290x300.jpg`,
  host it); then tagline (21 px bold, centered), the page-2 sentence and the "full edition has" sentence (17 px),
  the button (18x38 px padding, 17 px type); no stat band (the web page carries it); contact footer as before.
  Build: `TEASER_EDITION=partners TEASER_LAYOUT=split python3 docs/email/build_teaser_email.py` ->
  `Institute_Research_Teaser_Nov2026_Partners_Split.html/.md/.pdf/.png`. Stacked outputs unchanged (cmp); the split
  .md text is identical to the audited stacked .md; tags balanced; two [verify] lines (PARTNERS_PAGE_URL, PHOTO_URL)
  until hosted. First build wrapped the department line mid-name in a 320 px block; fixed by 350/290 and 0.6 px
  letter-spacing, rendered and checked.
- Author (evening): header to read date / title / subtitle. Subtitle "Research Focus and Recent Publications, 2022–2026"
  added under the gold bar (Montserrat light 13.5 px, #dfe7f0); title 36 px to make room. Rebuilt and rendered.
- Recommended send: this split variant with the covering text of (afternoon, 5) if iContact's editor is used for the
  body, or the HTML pasted into iContact's source view as is.

## 2026-11-30 (afternoon, 5): covering text for the iContact send
- Author: the partner edition goes out through iContact with a link to the HTML page. Draft covering email:
  `docs/email/2026-11-30_icontact_blast_text.md` (subject as the teaser; greeting to friends of the Institute; the
  department's one-sentence identity and statement; four-bullet contents list following the edition's cover; [LINK]
  placeholder for the hosted partner web page; the Institute's sponsored-research invitation from NEWMAN text;
  signature = the CONTACT block). Counts 6/26/19/7 from the stat band. Author replaces [LINK] once the page is
  hosted; the teaser HTML remains the designed alternative.

## 2026-11-30 (afternoon, 4): department line pure white, two lines, in the web hero and the teaser header
- Author sent a screenshot of the web hero and asked for "this type of heading, in particular white for the
  department". Web `.kicker`: #fff, weight 700, line-height 1.6, text broken after "Real Estate" (department on the
  first line, "Zicklin School of Business · Baruch College" on the second); teaser header the same (#ffffff, 700).
  Rebuilt both web pages and both teasers; headers rendered side by side and checked. PDF covers and the one-pager
  header still use the print design's small light-grey spaced caps; change them only if the author asks.

## 2026-11-30 (afternoon, 3): department line in the headers made more visible
- Author asked whether "The William Newman Department of Real Estate · Zicklin School of Business · Baruch College"
  could be "better seen". Teaser email header: 9.5px grey -> 12px near-white, on two deliberate lines (department /
  school · college) so nothing wraps on its own (`docs/email/build_teaser_email.py`). Web hero kicker: 11px -> 13px,
  near-white (`docs/web/build_research_page.py`, `.kicker`). Rebuilt both teasers and both web pages; headers
  rendered and compared before/after. PDF covers and the one-pager header unchanged.

## 2026-11-30 (afternoon, 2): journals line under the contact block reworded
- Author: the "Featuring research published in the American Economic Review, ..." line sat directly under his name in
  the contact block of the web pages and the teaser emails and read as his own publication list ("I dont want this
  sound my paper"). New `A.COVER['featuring_dept']` in `booklet/content/additions.py`: "Research by the department's
  faculty has appeared in ..." (same journals, same order), printed ABOVE the Contact label in
  `docs/web/build_research_page.py` and `docs/email/build_teaser_email.py` (HTML and .md). The PDF covers keep the
  original "Featuring ..." line, where it stands alone on the cover. Rebuilt both web pages and both teasers;
  footers rendered and checked. Small change, no separate audit round.

## 2026-11-30 (afternoon): web version of the partner edition (for the iContact teaser)
- Author: "update icontact email version in web folder using attached pdf" (the partner edition). The web folder holds
  the single-page web version of the brief that the teaser email's button targets, so the partner edition got its own
  web page: `WEB_EDITION=partners python3 docs/web/build_research_page.py` ->
  `docs/web/Faculty_Research_Highlights_Nov2026_Partners.html` (+ .png/.pdf previews). It mirrors the 11-page PDF
  page by page: overview = PDF page 2 (one-sentence intro, statement box, journals/data paragraph, proposition, "A few
  recent findings" Coven/Hu/Yoon, the Institute block with the "Download the full edition (PDF)" button once
  `PARTNERS_PDF_URL` is set); Three Linked Research Questions with the topic-phrase crosswalk and no "Faculty
  examples" lines (page 3); Research with Direct Market Relevance, five studies (page 4); Convening the Field (page 5;
  the PDF's "(page 2)" cross-reference becomes a link "above" to the Institute block); the six faculty pages; contact
  footer. The research-areas table (web-only, not in the PDF) is left out of this variant; the end-of-page Institute
  section is not repeated. Menu: Overview, Newman Institute, Three Questions, Market Relevance, Convening, faculty,
  Contact. The default web page is byte-identical to before (checked with cmp).
- Teaser (`docs/email/build_teaser_email.py`, `TEASER_EDITION=partners`): the button now targets `PARTNERS_PAGE_URL`
  (this web page), with `PARTNERS_PDF_URL` for the optional "Download the full edition (PDF)" line; both None until
  hosted ([verify] lines show). Default teaser output unchanged (cmp).
- Sonnet audit (consistency, not provenance): every sentence of PDF pages 2 to 5 on the page in order; faculty
  sections, counts, titles, status lines and takeaways match pages 6 to 11; all 12 anchors resolve; no placeholder
  strings; rendering clean, footer present. Cosmetic: screenshot height was too tall; set back to 14500 px (content
  ends at ~13,900 px). No fixes needed, so no second round.
- Git: `docs/web/`, `docs/email/` and `booklet/` remain untracked (pre-existing); this entry and the README row are
  the committed record. Files to host before the teaser is sent: the partner web page (+ `newman_hall_cover.jpg`
  next to it), the partner PDF, the 640x220 header photo; then set `PARTNERS_PAGE_URL`, `PARTNERS_PDF_URL`,
  `PHOTO_URL` and rebuild.

## 2026-11-30 (later): Margo's comments on the one-pager; partner-edition teaser email
- Margo Weaker's reply (pasted by the author): "this is great"; her name may be listed; the "what we can do" bullets
  all seem reasonable (she asks the author whether he sees a problem); on Why Baruch: "the room" unclear, Speaker
  Series wording (one BXP executive; "in December" stale from tomorrow; past/future speakers?), add private-sector
  professionals to the forum line with an adjective showing experience, and a short plug for the faculty's breadth.
  Memo updated: `docs/2026-11-30_margo_onepager_cheat_sheet.md` (section "Margo's reply").
- `booklet/content/onepager.py` WHY rewritten: "Industry leaders on campus" (Owen Thomas, Chairman and CEO of BXP,
  May 2026; Eli Simon, CEO of Simon Property Group, December 9, 2026; symposium; forum "with the city's housing
  agencies and senior executives from the private sector"; workshop), new "Breadth of expertise" bullet (the six
  topic areas of industry.py's MAP), "Applied work on the city" shortened. Dates instead of tenses, so nothing goes
  stale after Dec 9 (the earlier "rebuild after Dec 9" item is closed). To keep one page, `build_onepager.py`:
  header 92 pt, bullet leading 9.9, map cell leading 9.7, map padding 1/1.2, faculty-line leading 9.5, frame
  bottom 37 with the footer rule at 31. Rebuilt (1 page), rendered and checked, Dropbox copy synced (md5
  d904ea98424e90ff89d21a6102de7f92). README row updated.
- Sonnet audit: all WHY claims supported (partners.py SPEAKERS/SECTIONS, industry.py, the forum poster), rest of
  the page unchanged word for word, layout clean, nothing date-sensitive. One cosmetic note (NYC EDC is an
  economic development agency) left. No fixes, so no second round.
- Draft reply to Margo: `docs/email/2026-11-30_to_margo_reply.md` (answers her "could there be a problem?" with the
  one-page-scope safeguard; says the sheet is ready to send if it reads right to her).
- The 2026-11-30 morning request "put [the partner edition] in iContact form like FSU": the model is the FIU-style
  teaser of 2026-11-26 (`docs/email/build_teaser_email.py`). Added `TEASER_EDITION=partners`: same teaser, the
  "what the full edition has" sentence lists the five market-relevance studies and this year's speakers and
  conferences, and the button targets `PARTNERS_PDF_URL` (None until the 11-page PDF is hosted; a red [verify] line
  shows meanwhile). Outputs `docs/email/Institute_Research_Teaser_Nov2026_Partners.html/.md/.pdf/.png`; the
  default teaser output is byte-identical to before. Note: `docs/email/` builders and outputs and `booklet/` are
  still untracked in git (pre-existing); only the memos and this handoff are committed.
- Not touched, flagged to the author: the working tree has uncommitted edits to `.gitignore`, `FACULTY_RESEARCH.md`,
  `MISSION.md` (adds a sentence reaching into urban economics, which the standing rule discourages) and
  `RESEARCH_PILLARS.md` from an earlier session. Author to decide whether to commit or revert them.
- Waiting on the author: send the reply and the rebuilt one-pager to Margo; host the partner edition PDF and set
  `PARTNERS_PDF_URL` and `PHOTO_URL` before the teaser goes into iContact; the earlier open items (engagement modes
  and working terms unconfirmed by the author; David's design-professional and President Wu/Dean Weber
  suggestions; repo to private).

## 2026-11-30: one-page industry cheat sheet (Margo Weaker's request)
- Author pasted the "Dept" thread: David Shulman (2026-11-29) calls the partner edition "much better", suggests a
  design professional and sending it to President Wu and Dean Weber; Margo Weaker (2026-11-29) wants a one-page,
  bullet-point "cheat sheet" in layman's terms that connects research to industry "problems", with the partner edition
  as the backup. Author: "I think we also need a one page teaser." Memo:
  `docs/2026-11-30_margo_onepager_cheat_sheet.md`.
- Built `Research_Partnerships_OnePager_Nov2026.pdf` (1 page; `booklet/content/onepager.py`,
  `booklet/build_onepager.py`, sans design, build fails on overflow). Sections: who we are; what we can do (the
  industry edition's PROPOSED engagement modes, condensed); 7-row question/evidence map (numbers copied from the
  partner edition's page 4 and faculty pages; an eighth row, Hu's stamp duty, dropped for space); why Baruch; how an
  engagement works (PROPOSED working terms); contacts = author + Margo Weaker from their email signatures. Rendered
  and checked after each layout pass. Copy in `Yildiray_Eun/Faculty Publications/` (md5 match). README row.
- Sonnet audit round 1 (2026-11-30): layout clean, md5 match, no new promises beyond industry.py; wording looser or
  stronger than the partner edition in several rows. Fixed at the source: Coven "in the model ... 25% fewer rentals"
  + "under revision" marker; Gilbukh "least experienced tenth ... than with the most experienced"; Hu "at least two
  years"; Li question made descriptive ("end up in") and "about twice"; Yildirim "relative to agency deals", "loans
  took 44 days longer", "better-capitalized underwriters"; Yoon "closures fall ... losses stay" + "under revision";
  who-we-are no longer places the faculty "at" the Institute or quotes its address (footer keeps it); data sentence
  back to the edition's wording; Speaker Series named, Simon talk "in December"; workshop "organized jointly with";
  "Applied work on the city", reports "(2022 to 2025)"; Scope "most engagements begin with". Builder hardened: builds
  to a temp file and writes the output only if it is one page (ONEPAGER_KEEP=1 keeps an overflowing build for
  inspection), usage message. Contact titles shortened to one line each to keep one page. Rebuilt, rendered,
  synced (md5 match). Round 2 audit launched.
- Round 2 audit: pass on all six checks; three cosmetic notes left as is ("retail shocks" vs "a retail demand
  shock"; "keep control of" vs "retain academic independence over"; "MLS listings" not in the page-2 data sentence).
- Author's plan (2026-11-30): the longer version (partner edition, David-approved) goes to the Institute email
  blast, everyone; the one-pager goes to industry people who ask what we do. Draft email to Margo:
  `docs/email/2026-11-30_to_margo_onepager.md` (author sends, attaching the one-pager).
- Waiting on the author: Margo's markup; confirm engagement modes and working terms; confirm contacts. Open: David's
  "design professional" and "send to President Wu and Dean Weber" suggestions; rebuild the one-pager after Dec 9
  ("in December" in Why Baruch).

## 2026-11-28 (evening): can the Partners edition go to every group?
- Author asked whether `_Partners.pdf` can be used for all groups and what each group should take from it. Assessment
  (chat): yes, it is usable for everyone; the only pitch-specific text is the page-4 intro ("decisions that investors,
  lenders, brokers and regulators are making now") and the sponsorship sentence on page 2, both acceptable to deans and
  academics. Two caveats: the Eli Simon "upcoming" entry dates the file (rebuild after Dec 9, 2026, or the page-5 line
  reads stale), and it is 11 pages against v4's 9. Earlier decision (v4 blast, Partners targeted) stands unless the
  author chooses one document; if one document is chosen, send Partners and rebuild on Dec 10. Per-group takeaways
  given in chat (industry/sponsors: pages 2 and 4; advisory board: page 5; deans: cover, page 2 journals, page 5;
  academics: pages 3 and 5 seminar/workshop; policy and public agencies: pages 2 and 4). No files changed.
- Author then: "delete the following... upcoming, Wednesday". `partners._simon_when` now returns "December 9, 2026" for
  any build date (no stale "upcoming" after the event); Partners PDF rebuilt (11 pp, page 5 line now "(December 9,
  2026)"), Dropbox copy in `Yildiray_Eun/Faculty Publications/` md5-identical, README row updated. Page 5 rendered and
  checked. Other editions untouched.
- Author then: delete "The conference is intended to recur." (page 5, Baruch-NUS conference entry). Removed in
  `partners.py`; Partners PDF rebuilt (11 pp), Dropbox copy md5-identical, page 5 rendered and checked.
- Author: the NYC Metro workshop was on May 8 (matches the Zicklin events page date in the Shulman memo). Page 5 entry
  now "(May 8)"; Partners PDF rebuilt (11 pp), Dropbox copy md5-identical, page 5 rendered and checked.
- Author supplied ~/Desktop/Poster.pdf ("we also had the attached industry conference"): Inaugural Baruch College
  Affordable Housing Forum, Sept 23, 2026. Added as the last conference entry on page 5 (keynote Adam Phillips, NYC HPD;
  four panels; participating institutions named, no moderator names). Poster copied to
  `docs/2026-09-23_Affordable_Housing_Forum_Poster.pdf` (PDF, git-ignored); source note in partners.py docstring and
  in the Shulman memo. Partners PDF rebuilt (11 pp; page 5 still fits with room), Dropbox copy md5-identical, page 5
  rendered and checked.
- Author: delete "Inaugural" from the forum entry ("I am not sure we have to mention this way"). Now "Baruch College
  Affordable Housing Forum (September 23)". The Baruch-NUS conference entry still begins "Inaugural" (its name in the
  annual report); author to say if that should go too. Rebuilt, synced (md5 match), page 5 checked.
- With dates now on every entry, the AI Symposium (May 1) was listed after the workshop (May 8); swapped so the 2026
  list runs in date order (Jan 15, Apr 23, May 1, May 8, Sept 23). Rebuilt, synced (md5 match). Author asked for a
  detailed per-group reading of the full edition; given in chat (2026-11-28 evening).
- Author: delete ", organized for Baruch by Sophia Gilbukh" from the workshop entry. Done; the entry now ends "hosted by
  the four institutions in rotation. The 2026 edition at Baruch covered ..." (no faculty name on page 5; this closes the
  open "whether to name Sophia on the workshop" item). Rebuilt, synced (md5 match), page 5 checked.
- Repetition review (author: "is there any repetitions?" then "what do you recommend?"): structural repeats (tagline,
  journal list, page 4 vs faculty pages, Institute cross-reference) kept. Fixed the one real repeat: page 2's findings
  box duplicated page 4 (Coven landlords, Gilbukh agents) and the faculty pages verbatim. Partner edition's page 2 now
  carries three studies NOT on page 4, so pages 2 and 4 introduce all six faculty once: Coven property taxes (R&R AER),
  Hu AER 2024 (2047 leases), Yoon retail (R&R REE); `partners.FINDINGS`, used by `build_brief.py` when PARTNERS_ON.
  Page 2 fits (Institute box still on page 2), 11 pp; the only cross-page sentence repeats left are page 2 vs the
  faculty pages 6 and 11 (by design, the one-liners are the reference list). v4 rebuilt to a scratch file and
  text-identical (9 pp) after the builder edit. Synced (md5 match). README row updated.
- Author (screenshot of page-4 item 04): "instead of this, should we have another faculty?" Recommended and applied:
  the chair's CMBS risk-retention study on page 4 replaced by Hu's Management Science 2025 corporate-relocation paper
  (question / finding / what it means, ~170 words, every number from original.json's summary; item placed
  alphabetically: Coven, Gilbukh, Hu, Li). Cover line now "... from single-family landlords to the agency MBS market".
  Yildirim now appears in the front half only as Institute lead on page 2; his seven studies stay on page 10. Hu is
  on page 2 (AER 2024) and page 4 (MS 2025), different papers. Rebuilt (11 pp), page 4 rendered and checked, no
  cross-page sentence repeats beyond page 2 vs faculty pages, synced (md5 match); README and Shulman memo updated.
- Author: "should I now include mine too?" Advice: not as a fifth page-4 item (no room; would make 12 pp; same
  self-promotion point), but as one line in the page-2 findings box. Applied: page-2 findings now Hu (AER 2024),
  Yildirim (JREFE 2024, risk retention one-liner), Yoon (R&R REE); Coven's property-tax line dropped since Coven has
  page-4 item 01. Pages 2 and 4 together show each faculty member once, Hu twice. Rebuilt (11 pp, Institute box still
  on page 2, page 2 rendered and checked), synced (md5 match), README updated.
- Author, mid-turn: "on page 4, right as the 5th one". Applied: the risk-retention study is page-4 item 05 (same text
  as before), intro and cover line say "Five studies ... to CMBS risk retention", page-2 findings back to Coven
  property taxes / Hu AER 2024 / Yoon retail (no study on both pages). Five items did not fit at the four-study
  sizes (item 05 spilled to a 12th page), so `build_brief.py` sets page 4 a step smaller when PARTNERS_ON and five
  studies (PT5: intro 9.4, head 10.2, where 8.4, text 8.5/10.3, row padding 3/4; the four-study sizes stay in the code).
  Result 11 pp, page 4 body ends at y=712 with the footer at 747; page 4 rendered and checked (dense but clean).
  v4 rebuilt to scratch: text-identical (9 pp). Synced (md5 match). README and Shulman memo updated.

## 2026-11-28: David Shulman's comments on the brief; partner edition built (v4 + 2 pages)
- The author emailed the brief to David Shulman (advisory board) on 2026-11-24 for feedback on attracting industry
  partnerships; David replied 2026-11-28 with three points: show the conferences (incl. the upcoming Eli Simon
  Distinguished Speaker Series event, Dec 9, 2026), display prominently "the joint seminar Sophia runs", and present
  three or four papers with private-sector significance in some detail (e.g. Coven's single-family-rental paper).
- Record checked (annual reports AY25-26, Zicklin events/seminar pages, Gilbukh's Baruch profile, the Eli Simon
  flyer on the Desktop): memo `docs/2026-11-28_shulman_feedback_funding_edition.md` lists every verified event and
  the one unverified claim (that the NYC Metro workshop is formally joint with NYU, Columbia and the NY Fed).
- Author (2026-11-28): "lets stay with 2 document. We can blast V4 as is and help me with the other document".
  Built `Faculty_Research_Highlights_Nov2026_Partners.pdf` (11 pp) = v4 + page 4 "Research with Direct Market
  Relevance" (four studies, author's choice on the assistant's recommendation: Coven SFR R&R, Gilbukh RFS 2024,
  Li REE 2025 + JF 2022, Yildirim JREFE 2024; ~130 words each, question / finding / what it means; every number
  from the booklet's own summaries, no coauthor names) + page 5 "Convening the Field in New York City"
  (Distinguished Speaker Series listed by speaker name and affiliation only, Owen Thomas May 12, 2026 and Eli Simon
  Dec 9, 2026; author 2026-11-28: "instead of mention Adam and Bruce ... focus on the speakers name affiliation"; the 2026 NYC Real Estate
  Symposium, Baruch-NUS conference, Annual NYC Metro Real Estate Workshop "hosted by the department, organized by
  Sophia Gilbukh", Real Estate and AI Symposium; Sandy Klein seminar with the Fall 2026 institutions; industry on
  campus). Content: `booklet/content/partners.py` (sources in its docstring); builder: `BRIEF_VARIANT=partners`
  in `build_brief.py` (PARTNERS_ON), built only through `build_brief_v2.py`; cover gets two extra "In this
  edition" lines. The Eli Simon entry carries "upcoming" only when built on or before Dec 9, 2026
  (`partners._simon_when`). v1-v4 rebuilt text-identical. Copy in
  `Dropbox/Yildiray_Eun/Faculty Publications/` (md5 match). README row added.
- Sonnet audit round 1 (2026-11-28): numbers all traced to the booklet's summaries; builds and layout clean; four
  wording points looser than the source fixed at the source ("as little as 30 hours", "least/most experienced tenth",
  "number of conduit deals fell 60%", "experience has shaped"; "refereed" -> "academic paper sessions"; page-5 intro
  "to Baruch every week" since the Simon event is at the Library). Piskorski's Columbia affiliation and "Wednesdays"
  sourced in the module docstring (conference site; seminar dates). Round 2 (after the fixes and the speaker-list
  change): clean; builds text-identical root/Dropbox, 11 pp, no host/moderator names left; two items the auditor
  could not read itself (Wednesdays: all twelve Fall 2026 dates on the Zicklin page are seven days apart from
  Wed 9/16/2026, read by the assistant; Piskorski's Columbia affiliation: AREUEA flyer and conference site, read
  via search results). Author asked (2026-11-28) whether to name NYU/Columbia/NY Fed/Baruch for the workshop:
  author confirmed the same day; printed (see below).
- Workshop co-organizers CONFIRMED by the author 2026-11-28 ("yes, it is true these are the participants and we do
  annually by rotating among the institutions"): page 5 now says the workshop is organized jointly by Baruch, NYU,
  Columbia and the Federal Reserve Bank of New York, hosted in rotation, organized for Baruch by Sophia Gilbukh; the
  2026 edition at Baruch. Source note in partners.py docstring. Rebuilt, synced (md5 match), 11 pp.
- Next: author reviews the two new pages (wording of the Institute/department split on page 5; whether to name
  Sophia on the workshop); a reply to David can point to the partner edition.

## 2026-11-26 (later): research-areas table removed from the brief; coauthors stay out of the short editions

- Author asked whether coauthors should be listed in the short editions (brief, industry, web, emails). Advice given
  and accepted by silence: no; the 72-page edition carries full author lines with the faculty member in bold, the
  short editions introduce the six faculty and never claim sole authorship. Offered a one-line pointer ("Full
  citations, including coauthors, appear in the complete edition"); not added, pending the author.
- Author, on the brief's page 4 "Research Areas and Representative Work" (industry.MAP): "do we need this?" Advice: it
  was the third pass over the same 26 studies (page 3 crosswalk, page 4 table, faculty pages) and the densest page;
  drop it from the brief, keep it in the industry edition (page 3, the "who to talk to" routing page) and on the web
  page. Author: "proceed". Done: block and the cover line "Research areas and representative work, by topic" removed
  in `booklet/build_brief.py` (comment left in place of the block); `Faculty_Research_Highlights_Nov2026_Brief.pdf`
  and `_Brief_v2.pdf` rebuilt (9 pp each; PyMuPDF diff against the previous builds: cover differs only by the removed
  line, all other pages identical except the page number); copies in `Dropbox/Yildiray_Eun/Faculty Publications/`
  md5-identical; the six one-pagers in `docs/email/faculty_pages/` re-cut from the new brief pages 4-9 (text and page
  size verified identical) with new PNGs; teaser sentence now "The full edition has the three questions that organize
  our work and a page for each faculty member, with a one-line takeaway for every study." and its PDF line "Download
  the brief (PDF)"; the long email's "10-page summary" now "nine-page summary" (classic and v2 rebuilt); README and
  build memo updated. Industry edition, long edition and the web page untouched. Both covers rendered and checked.
- Sonnet audit (round 1) confirmed the builds, page texts, one-pagers, emails and md5 copies; it listed stale
  "10-page" / "pages 5-10" lines. Fixed: `docs/email/faculty_pages/README.md` (pages 4-9), docstrings of
  `build_brief.py`, `build_brief_v2.py`, `content/brief.py`, `docs/web/build_research_page.py` (and its button label
  "Download the brief (PDF)"; HTML md5 unchanged because BRIEF_URL is None), `docs/web/build_webcopy_docx.py` ("9
  pages"; `Department_Webpage_Copy_2026-11-23.docx` rebuilt), the webpage copy proposal memo; dated notes added at
  the top of the two 2026-11-23 email drafts. Lines inside dated handoff blocks before 2026-11-26 are history and stay.
- Sonnet audit (round 2): fixes confirmed; two more caught and fixed: the `build_institute_email.py` comment (pages 4-9)
  and a dated note in `docs/2026-11-23_institute_email_optionB.html`. Nothing further found. Stray `__pycache__` removed.
- Author: "anyplace in first 3 page covers also affordable housing" (after the areas row "Affordable housing, housing
  policy and taxes" left the brief). Found: page 2 only, in passing (Institute sentence "housing affordability
  questions"; Eunkyu Lee's housing-bonds line); page 3 not at all. Author: "did you do suggested fix?" → applied:
  question 3's mechanism list in `additions.py` PILLARS (and `RESEARCH_PILLARS.md`) now reads "... default risk, rental
  markets, housing affordability and policy, returns, and decisions to own, rent, finance or invest." Basis: Coven
  (property taxes and allocation), Hu (anti-speculation taxes), Gilbukh (FHA buyers), Yildirim (housing bonds). Rebuilt:
  long edition 72 pp (verify 752/0; only page 7 changed), brief and brief v2 9 pp (pages 2 and 3 only), industry 10 pp
  (text unchanged: it does not print the mechanism list), web page, long email (classic + v2). Faculty one-pagers
  unchanged (pages 4-9 identical). Copies in Faculty Publications md5-identical.
- Sonnet audit of the phrase change: all editions, web page, emails, one-pagers and copies confirmed; it caught the
  web-team copy package, whose own `docs/web/webcopy_content.json` still had the old sentence. Fixed: JSON updated,
  `Department_Webpage_Copy_2026-11-23.docx` rebuilt and its PDF re-exported through Word (export script from the
  Bing CMBS project; 7 pp; docx and PDF token sets identical; new phrase present, old absent, "(9 pages)" present).
  Second audit round: clean (see below). Note for later: the JSON is a separate copy of the booklet text, so any change
  to additions.py wording must be mirrored there.
- Author asked how the first three pages read and what each reader group would think; advice: the one change worth
  making is to show a finding before page 4 (pages 2-3 are all framing), by replacing the page-2 three-question block
  (which repeats page 3's mechanism lists) with three published takeaways. Author: "proceed with a new file name".
  Built `Faculty_Research_Highlights_Nov2026_Brief_v3.pdf` (9 pp) = v2 design + `BRIEF_VARIANT=findings`
  (`build_brief.py`): page 2 "A few recent findings" with the note "One result per question, from the faculty pages
  that follow." and three lines "<Surname> (<journal>, <year>). <takeaway verbatim from TAKEAWAYS>" for Gilbukh
  (RFS 2024), Hu (Management Science 2026), Li (JF 2022); titles listed in `content/brief.py` FINDINGS; cover line 2
  now "Six faculty profiles: 19 journal articles since 2022 and 7 papers under revision, each with a one-line
  takeaway" (no wrap). Pages 3-9 text-identical to v2; standard builds unchanged (default build of the brief
  text-identical to the existing file). Copy in Faculty Publications md5-identical. v1/v2 untouched; the web page and
  emails still carry the page-2 question block (only the PDF variant exists until the author chooses).
- Sonnet audit of v3: provenance clean (each page-2 takeaway equals TAKEAWAYS[title] and the faculty-page text verbatim;
  surname, journal, year match original.json; all three published, three different faculty), default builds unchanged,
  md5 copy identical, docs in place. No fixes needed; it noted the year parse relies on the "YYYY · ..." format.
- Author asked for a detailed reader-by-reader read of v3 (industry partner, dean/provost, academic peer, prospective
  hire). Main findings reported: the brief had NO contact information anywhere; the last page (Yoon) is half empty so
  the document trailed off; Li's JF 2022 finding on page 2 is jargon for non-MBS readers; the evidence is global while
  the framing is New York; the TIPS paper is the only featured paper no reader can tie to real estate. Author:
  "proceed, also we can mention a revise and resubmit paper in recent finding too". Done in v3 only:
  (1) CONTACT block at the foot of page 9 (`build_brief.py` maybe_contact, drawn from on_page when the section is the
  last faculty member; v2's on_page calls it; lines in `content/brief.py` CONTACT_LINES from the Institute email's
  CONTACT + the department URL already in industry.py; plus the cover's journal credit line); (2) findings now Gilbukh
  (RFS 2024), Hu (Management Science 2026) and Coven's institutional-landlord paper labeled "revise and resubmit at
  The Review of Financial Studies" (status field, lower-cased first letter); a fourth finding (Li RE 2025) pushed the
  Institute box onto its own page, so Coven replaced Li rather than joining him; note line now "From the faculty
  pages that follow. Papers under revision are marked." TIPS paper left in place (removing a paper from the chair's
  page is the author's call; it would also change the long edition). Default builds of the brief and v2 re-verified
  text-identical to the existing files. v3 9 pp, copy in Faculty Publications md5-identical.
- Sonnet audit of v3 (contact + findings): provenance of the three takeaways and of every contact line confirmed
  (email/titles from the Institute email's CONTACT, URL from industry.py; nothing invented), pages 3-8 identical to v2,
  page 9 = v2 + block, no overlap, default builds unchanged, md5 copy identical. Its one fragility point (block drawn on
  any page whose section is the last faculty member, fixed y) hardened: `maybe_contact` now draws once per document
  and skips with a printed WARNING if the page's flowed content reaches within 8pt of the block (checked via
  doc.frame._y at onPageEnd); guard tested with a 60-line block (skipped, 9 pp, no CONTACT text). v3 rebuilt,
  text-identical, copy re-synced.
- Author: "i dont think we need to CONTACT". Contact block removed: `maybe_contact`, its on_page wrapper and the v2
  hook deleted, CONTACT_* constants removed from `content/brief.py` (a comment in build_brief.py records the
  addition and removal). v3 rebuilt: 9 pp, pages 3-9 now text-identical to v2, no contact text anywhere; default
  builds of the brief and v2 re-verified unchanged; copy in Faculty Publications md5-identical. v3 = v2 + page-2
  findings (Gilbukh, Hu, Coven R&R) + shorter cover line, nothing else. The brief therefore still carries no contact
  information (the teaser email and the industry edition do).
- Author: findings in surname order (Coven, Gilbukh, Hu). FINDINGS reordered in `content/brief.py`; v3 rebuilt (9 pp,
  page 2 still fits, pages 3-9 identical to v2), copy synced. Text of the three lines unchanged.
- Author: "can you help fixing the repeated sentences without losing the message". Diagnosis: on page 2 the second
  sentence of WHO[0] ("Our faculty study how capital, financial institutions, intermediaries, contracts and market
  frictions shape ...") restated the navy box (IDENTITY short_form, "We study how capital, financial institutions, and
  market frictions determine ...") almost word for word, and "from property transactions to capital markets" appeared
  three times in a dozen lines. Fix, v3 only (variant branch in `build_brief.py`): page 2 now reads one-sentence intro
  (`content/brief.py` WHO0_INTRO = first sentence of WHO[0], verbatim; the build asserts it is a prefix) → statement box
  (unchanged) → journals/data/NYC paragraph (WHO[1], unchanged) → research proposition → findings → Institute box.
  Nothing deleted except the duplicate sentence; no new wording. v3 rebuilt (9 pp, page 2 gains ~20pt of air,
  pages 3-9 identical to v2), default builds unchanged, copy synced. The same repeat remains in v1/v2, the industry
  edition page 2, the web page and the long emails (all use WHO[0] in full); apply there only if the author adopts it.
- Author showed the page-3 crosswalk ("how is this?"). Advice: 16 of 18 cells say Core, the two Related cells single out
  Gilbukh and Yoon and contradict the examples above (Gilbukh Related on financing but FHA/VA financing in her markets;
  Yoon Related on pricing but listed under question 3), and the table repeats the "Faculty examples" lines. Author:
  "proceed" ... "as V4". Built `Faculty_Research_Highlights_Nov2026_Brief_v4.pdf` = v3 + `BRIEF_VARIANT=crosswalk`
  (`build_brief.py`: FINDINGS_ON for findings/crosswalk, CROSSWALK_ON for crosswalk): page 3 keeps the three questions
  with their mechanism lines, drops the "Faculty examples" lines, and the crosswalk becomes Faculty member × the three
  question headings with the topic phrase for each person parsed from PILLARS 'who' (regex "Surname (phrase)",
  asserted six per question; first letter capitalised), no Core/Related, no note, no Principal markets column;
  cells in a new style `xw_cell` (9.8/12.2, padding 5/6) because the page had room. Pages 1-2 and 4-9 text-identical to
  v3; v1, v2 and v3 builds re-verified unchanged; copy in Faculty Publications md5-identical. The page-3 intro sentence
  "The questions are a common perspective, not a performance rating of individual faculty." stays (still true).
- Author, on the v4 crosswalk: "how about climate risk/affordability or anything missing?" then "proceed with your
  suggestion, and make sure we don't have repetitions". Diagnosis: the cells come from PILLARS 'who' (2026-11-23), written
  before affordable housing and climate were added to the themes; the old Principal-markets column had carried
  "climate and catastrophe risk". Fix applied AT THE SOURCE (`additions.py` PILLARS 'who', mirrored in
  `RESEARCH_PILLARS.md`): all 18 phrases rewritten so each row names its missing topics and no content word repeats
  across a person's three cells (checked by script; "transactions" x3 for Gilbukh, "MBS" x3 for Li, "CMBS" x3 for
  Yildirim, "institutional investor" x2 for Coven are gone). New phrases, all drawn from the person's themes line or a
  featured/pipeline paper: Coven: investor financing constraints, homeownership | institutional landlords and rental
  supply | property taxes and housing allocation. Gilbukh: FHA/VA financing and buyer access | listing agents,
  commissions and housing search | sale prices and price-to-rent signals. Hu: property rights, presale contracts, REIT
  organization | cross-border buyers, speculation and bidding | political risk in land leases, housing taxes and
  policy. Li: securitization and MBS pool design | dealer expertise and OTC trading | asset pricing and TBA liquidity.
  Yildirim: commercial mortgage debt, CMBS issuance, affordable housing finance | securitization information and
  liquidity, household credit regulation | lease valuation, REITs, climate and catastrophe risk, illiquid asset pricing.
  Yoon: household finance, origination and refinancing frictions | nonbank intermediation | mortgage costs and landlord
  distress. These are new wording (not verbatim approved text); the author approved the list in chat before it was
  applied. Rebuilt: long edition 72 pp (verify 752/0; page 7 only), brief/v2/v3 (page 3 "Faculty examples" lines),
  v4 (page 3 table), web page, long emails classic + v2; industry edition text unchanged (does not print 'who').
  All six PDF copies in Faculty Publications md5-identical. `docs/web/webcopy_content.json` does not carry 'who'.
- Sonnet audit of the phrases against each person's brief page found four NOT supported there (three inherited from
  the 2026-11-23 wording): Hu "REIT organization" (no REIT on her page), Yildirim "illiquid asset pricing" and
  "securitization information and liquidity", Yoon "mortgage costs"; Coven "investor financing constraints" loose.
  Fixed (source + RESEARCH_PILLARS.md), and the author asked for his rent-to-own paper ("how about mine RTO paper")
  to be fitted in. Final phrases: Coven: large investors, financial constraints and homeownership | institutional
  landlords and rental supply | property taxes and housing allocation. Hu: property rights, presale contracts,
  developer incentives | cross-border buyers, speculation and bidding | political risk in land leases, housing taxes
  and policy. Yildirim: commercial mortgage debt, land markets, affordable housing finance | ratings shopping in
  CMBS, household credit regulation | lease and purchase-option valuation, REITs, climate and catastrophe risk
  (purchase-option = the Jarrow rent-to-own paper, page 8 intro "valuation of commercial leases and purchase options"
  and pipeline). Yoon: ... | retail mortgage delinquency and landlord distress. Gilbukh and Li unchanged from the
  bullet above. Repeat check clean for all six. The longer lines had pushed the classic brief to 10 pp; the shortened
  Yildirim Q2 phrase brought it back to 9. Rebuilt all (long 72 pp verify 752/0; brief/v2/v3/v4 9 pp; web; emails),
  copies synced. Correction to the bullet above: not every phrase there was supported; the list in THIS bullet is.
- Round-2 audit: all 18 phrases supported on the person's brief page (three loose paraphrases noted: Coven "rental
  supply", Gilbukh "sale prices", Yildirim "commercial mortgage debt"); repeats none; builds and copies verified.
  Full final list for the record. Coven: large investors, financial constraints and homeownership | institutional
  landlords and rental supply | property taxes and housing allocation. Gilbukh: FHA/VA financing and buyer access |
  listing agents, commissions and housing search | sale prices and price-to-rent signals. Hu: property rights, presale
  contracts, developer incentives | cross-border buyers, speculation and bidding | political risk in land leases,
  housing taxes and policy. Li: securitization and MBS pool design | dealer expertise and OTC trading | asset pricing
  and TBA liquidity. Yildirim: commercial mortgage debt, land markets, affordable housing finance | ratings shopping
  in CMBS, household credit regulation | lease and purchase-option valuation, REITs, climate and catastrophe risk.
  Yoon: household finance, origination and refinancing frictions | nonbank intermediation | retail mortgage
  delinquency and landlord distress. Two notes: (1) "REIT organization" still appears in the long edition's
  CONTRIBUTIONS table (Hu row, "earlier work on ... REIT organization"): that is a CV claim (Deng, Hu & Srinivasan 2017,
  JREFE, "Information Asymmetry and Organizational Structure: Evidence from REITs", in her F26 CV), not a brief-page
  claim, so it stays. (2) v3 and v4 are built ONLY through `build_brief_v2.py` (sans design); `build_brief.py` with the
  same env var gives the classic-design equivalent, which is not a shipped file.
- Author (standing decision): Heejin Yoon's page is thin because he joined in September 2026 straight after his PhD;
  that is fine and nothing is to be added to fill it. Do not raise the half-empty last page again.
- Author's objective clarified: an email blast to a mixed list (industry, deans, academics). Advice given: send v4 (the
  audience-neutral edition) via the teaser email with the button on a hosted v4 PDF (the web page still mirrors the
  original brief: Core/Related table + areas section, so do not link it until updated); keep the industry edition for
  targeted follow-ups; do not add a "Research Partnerships" page to v4 (a reviewer's suggestion the author pasted): it
  would duplicate the industry edition's pages 2 and 10 and two of its bullets, REIT valuation and housing forecasting,
  are not backed by any paper. Author agreed. No PhD institutions anywhere in the documents (author's preference).
- Institute sentence (author pasted a longer draft; applied in a tightened form, then "bold"): industry.py NEWMAN text
  now ends "<b>The Institute welcomes sponsored and collaborative research with corporations, financial institutions,
  institutional investors, foundations and government agencies on industry, investment and public policy
  questions.</b>" (was "...welcomes research partnerships with foundations, government agencies and corporations.").
  Printed on page 2 of brief/v2/v3/v4 and on the web page; the long and industry editions do not print NEWMAN text
  (unchanged); the long emails use their own Institute wording ("We welcome conversations about research
  partnerships ..."), unchanged. The extra line pushed the CLASSIC brief to 10 pp: fixed by tightening p2_imp
  (9.1/10.9, all designs) and, classic design only (`if B.FONTS != 'sans'`), p2_body 9.4/11.3 and p2_bullet 9.2/11.0;
  v2/v3/v4 builds verified unchanged by the classic-only tweak. All four briefs 9 pp; six copies synced.

## 2026-11-26: teaser email (FIU-style announcement) with the v2 cover as its header

- Author: "why don't we have the exact same in document, and like the FIU email". The model email is a short
  announcement: the report's cover, a tagline, one paragraph, one button to the full report. Built
  `docs/email/build_teaser_email.py` → `Institute_Research_Teaser_Nov2026.html/.md/.pdf/.png`: the v2 cover
  elements as the header (kicker, NOVEMBER 2026, FACULTY RESEARCH HIGHLIGHTS, subtitle, field · focus, Newman Hall
  photo, gold band 6 · 26 · 19), tagline = IDENTITY positioning, paragraph = WHO[0] verbatim, one builder sentence
  about what the full edition contains, button "READ THE RESEARCH HIGHLIGHTS" → `PAGE_URL` (None until the web page
  is hosted; the review copy shows a red [verify] line), optional "Download the brief (PDF)" line via `PDF_URL`,
  navy contact footer with the cover's "Featuring ..." credit line. `PHOTO_URL` must be a hosted image for the real
  send (review copy uses the local file). Subject: "Faculty Research Highlights, November 2026 | The Financial
  Economics of Real Estate".
- Sonnet audit of the teaser: provenance clean, tags balanced, counts verified. Fixed from it: the photo is now
  pre-cropped to 640×220 (`docs/email/newman_hall_640x220.jpg`, host this file) because email clients ignore
  object-fit; a red [verify] line appears while `PHOTO_URL` is None; the review PDF is one page.
- The three email forms now in `docs/email/`: classic long (Option C), v2 long (same text, sans design), teaser
  (recommended with the web page, as in the model). Author to pick one; the teaser needs the web page hosted first.

## 2026-11-26: Institute email in the "sans" design (v2)

- Author: the email "is not like the new document, which I liked". `docs/email/build_institute_email.py` now takes
  `EMAIL_DESIGN=sans` and writes `Institute_Research_Update_Nov2026_v2.html/.md/.pdf` (6-page review PDF): navy hero
  with spaced caps ("NOVEMBER 2026 / FACULTY RESEARCH UPDATE"), gold stat band (6 research faculty · 26 featured
  studies · 19 journal articles, 2022–2026, computed from load_faculty()), Montserrat / Source Sans 3 via a Google
  Fonts link with Helvetica/Arial fallbacks (most email clients will show the fallbacks), uppercase small section
  headings, gold Montserrat numerals on the three questions, thin-rule crosswalk table. Content identical to the
  classic email (the .md files diff clean; the HTML text differs only by the hero and band words). The classic build
  (no env var) is byte-identical to before (HTML md5 unchanged). Build: `EMAIL_DESIGN=sans python3
  docs/email/build_institute_email.py`.
- Still open for the email: hosted URLs for the six faculty one-pagers (`FACULTY_LINKS`), and whether to link the
  web page (`docs/web/`) instead of "available on request".
- Sonnet audit of the v2 email: content identical, counts verified, HTML balanced, only inline styles. Fixed from
  its findings: the hero kicker overflowed 640 px in the Arial fallback (nowrap removed, wraps to two lines in
  Gmail/Outlook); the Google Fonts <link> sat inside the table (now before it); headings and table headers are
  uppercase in the source (Outlook ignores text-transform); stat cells 33/33/34; gold unified; review-PDF print
  CSS keeps headings with their paragraphs. Classic HTML md5 still unchanged after the fixes.

## 2026-11-26: cover credit line aligned with page 2

- Author asked whether the journal list on the cover ("Featuring research published in ...") repeating the page-2
  sentence is a problem. Answer: the repetition is normal (cover credit line, fuller sentence inside), but the two
  lists disagreed: the cover lacked the Review of Finance. `COVER['featuring']` in additions.py now includes it.
  Rebuilt: long (72 pp, verify 752/0), brief (10), industry (10), brief v2 (10), web page; Faculty Publications
  copies synced; the six one-pagers are unchanged (brief pages 5–10 identical to them).

## 2026-11-26: cover stat band reduced to three tiles (author)

- Author on the five-number band: "7 under revision" and "14 journals" should not go on the documents; name the
  journals rather than say "FT50" because industry partners may not know the label. Band is now: 6 research faculty ·
  19 journal articles, 2022–2026 · 7 in the American Economic Review, Journal of Finance, Review of Financial Studies,
  Management Science and Review of Finance. The third count is computed by matching `TOP_JOURNALS` in
  `booklet/content/brief.py` against the featured published studies' journal fields (Gilbukh RFS; Hu AER, Review of
  Finance, Management Science ×2; Li JF; Yildirim RFS). Applied to `build_brief_v2.py` (third tile double width,
  caption wrapped) and `docs/web/build_research_page.py` (grid 1fr 1fr 2fr). v1 brief untouched (it has no band).
- Later the same day the author found the journal-name tile too showy ("poking eyes"). Band is now three plain
  counts: 6 research faculty · 26 featured studies · 19 journal articles, 2022–2026; the journals stay in the
  "Featuring research published in ..." line at the foot of the cover. `TOP_JOURNALS` stays in brief.py for
  reference only (7 of the 19 articles are in those five journals).
- The "In this edition" line on the v2 cover still reads "26 featured studies, 19 published since 2022 and 7 under
  revision" (same wording as the v1 brief); not changed unless the author wants it.

## 2026-11-25: "sans" design option (v2 brief + web page), after an annual-report page the author liked

- The author sent a business school's dean's annual-report web page (emailed teaser + "read the report" button) and
  asked whether to adopt its design. Assessment given: borrow, don't clone (it is a web page of photos, pie charts
  and stat tiles for a dean's report; its fonts are Adobe-licensed Proxima Nova + New Frank; its navy/gold palette is
  already ours). Author: "proceed". Built as NEW files; the current brief, long and industry editions are untouched.
- Fonts (author approved the download): Montserrat (headings) and Source Sans 3 (body), OFL, in `booklet/fonts/`
  (git-ignored, re-download commands in `booklet/fonts/README.md`). `booklet/build_booklet.py` now has a font switch
  (`BOOKLET_FONTS=sans`); the default build is unchanged (72 pp, text identical, verify 752/0).
- `booklet/build_brief_v2.py` → `Faculty_Research_Highlights_Nov2026_Brief_v2.pdf` (10 pp): same content and page
  order as the brief (word-set comparison of the PDFs differs only in the cover's letter-spaced caps and the two
  stat-band labels). New: navy hero cover with spaced caps ("NOVEMBER 2026 / FACULTY RESEARCH HIGHLIGHTS"), gold
  stat band computed at build time (6 research faculty · 26 featured studies · 19 published 2022–2026 · 7 under
  revision · 14 journals), Montserrat ExtraBold gold numerals, thin-rule tables with navy title-case
  headers, Montserrat running head. Page-2 fonts kept at the original sizes so the Institute box still fits; the
  stat band is on the cover only (a page-2 copy pushed the box to a third page). Letter spacing is drawn through
  text objects and reset inside them (the PDF Tc state otherwise persists past ET and widened later strings).
- `docs/web/build_research_page.py` → `docs/web/Faculty_Research_Highlights_Nov2026.html` (+ `.png` 1280×14500
  screenshot and `.pdf` print preview, both git-ignored): one-page web version of the brief with sticky section
  menu, hero + stat band, overview, three questions + crosswalk, research-area table, six faculty sections (theme
  chips, numbered studies with takeaways, pipeline/recognition box), Institute block, contact footer (CONTACT read
  from the email builder's source). `BRIEF_URL` = None hides the "Download the brief" button until the PDF is hosted.
  Fonts load from Google Fonts; `newman_hall_cover.jpg` sits next to the HTML (photo rights still [verify]).
- Not changed: the long edition, the industry edition, the faculty one-pagers (still cut from the v1 brief) and the
  Institute email. If the author adopts v2, the one-pagers and the email's "10-page summary" should point to v2 and
  the long/industry editions could get the same font switch (one env var; their cover code would need the v2 cover).
- Sonnet audit round 1: pages 2–10 of v2 textually identical to the brief; stat-band counts match load_faculty();
  default long build identical (72 pp, verify 752/0); web text matches. Four findings, all fixed: (1) page-2 band
  heading rendered navy on navy because v2 had recoloured `tab_h` (now a separate `tab_hd` style for table
  headers, `tab_h` stays white); (2) cover kicker ran to x≈594 pt (letter spacing now shrinks to fit the text
  width, `max_w=TW`); (3) the web page printed Yildirim's `focus_extra`, which the brief omits for 7-study pages
  (now the same `n < 7` rule); (4) crosswalk first column wrapped names on the web (nowrap). Round 2 (Sonnet): all four fixed, no regressions;
  v1/v2 pages 2–10 identical; 186 web strings present; the full-bleed stat band on the cover is the only element
  wider than the text margin, by design. Visual pass of all 10 pages clean.
- Next for the author: choose v1 or v2 (or both: v2 for the web page, v1 for print), decide where to host the web
  page (Zicklin site / Dropbox link) and whether the Institute email should link to it instead of attaching a PDF.

## 2026-11-24: Heejin Yoon's profile revised at his request

- Heejin Yoon emailed the author (2026-11-24) about page 10 of the brief: the overview led with his earlier
  venture-capital work and used "her". He supplied a replacement overview and five themes and said they may be
  adjusted. Applied verbatim through the content layer:
  - `booklet/content/additions.py`: `FOCUS_OVERRIDE["Heejin Yoon"]` (his overview, "His current research ...") and
    `THEMES_OVERRIDE["Heejin Yoon"]` = Household finance · Real estate finance · Financial intermediation · Mortgage
    markets · Financial frictions (his five themes, his order, set in the sentence case used for the other five
    faculty; he wrote them in title case). `focus_extra` for Yoon set to None (it duplicated the second sentence).
    CONTRIBUTIONS row for Yoon: evidence reordered to R&R, working papers, then the published JBFA paper (same
    facts); contribution sentence now "Household finance, mortgage origination and refinancing, nonbank
    intermediation and landlord distress. Connects financial frictions and intermediary behavior to household and
    commercial property outcomes."
  - `booklet/content/industry.py` PROFILES["Heejin Yoon"]: expertise "Household finance, mortgage origination and
    refinancing, nonbank lenders and financial intermediation, and retail property and landlord distress."; themes and
    focus as above (the "Her published work examines how venture capital ..." sentence removed).
  - `docs/email/build_institute_email.py`: Yoon focus line now his overview (rendered "Heejin Yoon's research
    focuses ..."; the email drops the Oxford comma and "various" to match the other entries' tone).
  - `docs/2026-11-23_institute_research_update_email.md` (Options A/B draft): her/She → his/He in the Yoon bullet.
  - `FACULTY_RESEARCH.md`: one sentence under Yoon's central contribution quoting his stated agenda.
  - `docs/2026-11-23_booklet_nov2026_build.md`: pronouns in the two Yoon verify items corrected.
  - The JBFA venture-capital paper stays as his featured study 02 and in the evidence column (it is his only
    2022–2026 journal article); only the overview, themes and expertise changed. Study pages are untouched.
- Rebuilt: long edition 72 pp (verify 752 strings, 0 failures), brief 10 pp, industry 10 pp; copies in
  `Dropbox/Yildiray_Eun/Faculty Publications/` md5-identical; six faculty pages in `docs/email/faculty_pages/`
  regenerated (text and page size verified against the brief); email html/md/pdf rebuilt (review PDF now 6 pages: the
  last two paragraphs spill to a sixth page; the HTML email itself has no pages). Yoon pages rendered and looked at:
  brief p10, industry p9, long p68, no overflow.
- Sonnet audit of the change (fidelity to his email, pronoun sweep, VC emphasis, Part I tables, layout, verify):
  all clean except two leftover "her" references to Yoon in this handoff (fixed); round-two check of those two lines
  by grep: no "her"/"she" for Yoon remains outside the CONFIDENTIAL memo.
- Next: reply to Heejin Yoon that the change is in (the title line "Assistant Professor of Real Estate" is still
  unconfirmed; ask him when replying). Everything else in Waiting on is unchanged.

## 2026-11-23 (night): Institute email draft

- Author asked whether to send the brief to the Newman Institute list as an annual research update, then shared the
  two earlier faculty research newsletters (iContact archive: 2020 https://icont.ac/51pDt, 2024 https://icont.ac/51pDs).
  Both read (curl + text extraction). The 2024 issue: header "Baruch College Real Estate Research", "Recent
  Publications" list (title, citation, authors, 3-sentence summary, "Link to the paper"), Institute contact block.
  It featured Gilbukh RFS 2024, Hu AER 2024, Hu Corporate Relocation (then forthcoming), Yildirim risk retention,
  Jarrow-Yildirim ARFE, lease RQFA, RETurning to REITs (then forthcoming), Zevelev foreign-buyer taxes.
- Drafted `docs/2026-11-23_institute_research_update_email.md` in that format: intro (= industry.py WHO paragraph 1),
  four new 2025-2026 publications not in the 2024 issue (Hu Tobin tax MS 2026; Li TBA REE 2025; Yildirim Under the
  Radar JREFE 2026; Yildirim Iterated Poisson IME 2026) with summaries condensed from original.json bottom lines and
  DOI links; "Now in print" for Hu MS 2025 and RETs JRER 2026; Hu JBF 2025 by citation only; seven R&R papers one
  sentence each from TAKEAWAYS; recognition and new colleagues from additions.py and Coven's CV; Institute line;
  contact block as in 2024. [verify] items inside. Notes for the sender at the end (attach the neutral brief, not the
  industry edition; links checked 2026-11-23: DOIs resolve, publisher sites return 403 to automated clients only).
- Advice given (chat): send via the Institute list, neutral brief attached, frame as inaugural annual update, keep the
  research-ideas memo out of it, circulate to the five colleagues and confirm photo rights first.
- Sonnet audit (round 1) against original.json / rr_papers / coven_rr / additions / industry / Coven CV: no factual
  mismatch in any citation, DOI, author list, summary or recognition line. Six framing notes; applied: status line
  now "Status as of November 2026", Housing Market Trends dated (2022 to 2025), Coven 2025 start tagged [verify]
  (inferred from Fall 2025 courses in his CV), provenance note added for the 2024-issue and brief references.
  Round 2 audit of the edited lines and a whole-body scan for typos/markup: all PASS; no further changes.
- Author asked whether the 2024 format must be matched and which document to blast. Advice: no need to match (the
  brief now carries the summaries); send a one-screen email with the neutral brief attached, not the industry or
  long edition. Added Option B (short email, four findings taken from brief.py/coven_rr.py takeaways) to the draft;
  Option A is the full 2024-style newsletter.
- Joshua Coven's reply to the brief (email to the author, 2026-11-23): "intermediation is a 'core' of my research
  rather than 'related'". Applied: crosswalk row Coven now Core / Core / Core (`booklet/content/additions.py`
  and `RESEARCH_PILLARS.md`). All three editions rebuilt (long 72 pp, verify 752 strings / 0 failures; brief 10 pp;
  industry 10 pp), page-3 text and render checked, copies in `Dropbox/Yildiray_Eun/Faculty Publications/` md5-identical.
- Email draft rendered for review: `docs/2026-11-23_institute_research_update_email.pdf` (5 pp; pandoc -> HTML ->
  headless Chrome; citation lines carry markdown hard breaks). Rebuild with the same two commands after any edit.
- Author asked which option; advised B. Author: "can you help with option B". Built the Option B package in docs/:
  `2026-11-23_institute_email_optionB.md` (subject + body, ready to paste), `.html` (body only, inline styles for the
  iContact editor, links on "Link to the paper"), `.pdf` (1 page, review copy). Each finding adds the lead author
  and journal/year plus the DOI or paper link already used in Option A. No [verify] items remain in B; only the
  "each November" sentence is a decision.
- Author asked about inlining the 10-page PDF as HTML; advised against (email clients break the layout, Gmail clips
  >100 KB, bulk mailers host files rather than attach). Author then redefined the audience: the email goes to everyone
  including academics at other universities, must stand on its own ("people wont read attachement"), and the brief
  PDF goes separately and strategically to companies.
- Built Option C, a self-contained email, in `docs/email/`: `build_institute_email.py` (content as constants; writes
  `Institute_Research_Update_Nov2026.html` (email-safe tables + inline styles for the iContact source view), `.md`
  (plain text) and `.pdf` (4-page review copy via headless Chrome)). Structure: navy header; WHO paragraph + annual
  line; the three questions (PILLARS q + mech verbatim); six faculty blocks alphabetical with title (CVs; Yoon and
  Yildirim titles not from a CV), one focus sentence and two featured papers each (title, co-author surnames, venue or
  R&R status, one-line takeaway, link); recognition; Institute paragraph (brief "available on request", no
  attachment); contact block as in 2024.
- Sonnet audit round 1 of Option C: titles, co-authors, journals/years, DOIs, R&R statuses, recognition and focus
  sentences all clean. Fixed: Li TBA takeaway had the 4.4 bp attached to the specified-pool premium (source: the
  packaging is worth 4.4 bp); Yildirim risk-retention takeaway now keeps both costs (slower securitization and less
  credit growth at the most exposed lenders); co-author phrases capitalised ("With ..."); no period after a title
  ending in "?". Noted, not changed (author's wording): the annual-update sentence, "questions your organization
  would like to see studied", "available on request", the contact block (copied from the 2024 issue). Yoon's and
  Yildirim's titles are not from a CV in the folder. Round 2 check of the fixes (both files, tag balance, hrefs, typos): all PASS; no further changes.
- Author (screenshots of brief pages 2 and 3): "why not have these two?" Builder extended: it now imports
  `booklet/content/additions.py` (IDENTITY, PILLARS) and `industry.py` (WHO) and reproduces page 2 (title,
  FIELD/FOCUS/IN SHORT as a 3-cell table, both department paragraphs, the italic quote as a shaded box, the research
  proposition) and page 3 (three linked questions with mechanism sentences and faculty examples, crosswalk table with
  note; Coven Core/Core/Core) ahead of the faculty blocks. The annual-update sentence moved after the Institute
  paragraph. Review PDF now 5 pages. Sonnet check of the new sections against the brief's pdftotext: all six
  elements word-for-word identical (headings in sentence case in the email), HTML tags balanced; no changes.
- Author: link each faculty block to that person's page of the brief "exactly how it looks". Done: pages 5-10 of
  the brief cut into one-page PDFs + 150-dpi PNGs in `docs/email/faculty_pages/` (PyMuPDF: `nd.insert_pdf(doc,
  from_page=i, to_page=i)`; page found by the faculty name in the page header; text and page size verified identical
  to the brief). Builder: `FACULTY_LINKS` dict (all None until hosted); when a URL is set the faculty name and a
  "Full research page (PDF)" line link to it; until then the review PDF shows a red [verify] line per faculty. README
  in that folder; PNGs git-ignored like PDFs. Hosting is the author's choice (Dropbox shared links, iContact file
  library, Zicklin site). Regenerate the six pages after any brief rebuild.
- Author asked for a tangential mention of urban economics on the first content page without being seen as an
  urban economics department; rejected a version that ended "while the department's lens remains financial"
  ("raising eyebrows" next to the Field label). Chosen wording, appended to the research proposition in
  `booklet/content/additions.py` (IDENTITY["proposition"]) and `MISSION.md`: "Real estate is also fixed in place, so
  the work reaches into urban economics where location, density and local policy shape financing, trading and asset
  values." Rebuilt: long edition 72 pp (verify 752/0), brief 10 pp (page 2 still fits), industry 10 pp (unchanged
  text; proposition not used there); copies in Faculty Publications md5-identical; six faculty pages regenerated;
  email rebuilt (sentence present once). Web-copy package does not carry the proposition, so unchanged.
- Author: add affordable housing as an expertise ("since we are in NYC"); "check Yildiray's working papers".
  Checked https://yildiray-yildirim.com/working-papers.html (curl, 2026-11-23): eight working papers, one on affordable
  housing ("Do Tax-Exempt Housing Bonds Reach Household? Evidence from Mortgage Revenue Bonds", with Eunkyu Lee);
  the homepage lists "affordable housing" among his research areas. NOTE for the author: the website still titles the
  rent-to-own paper "Payoff Risk and Option Valuation for Nontraded Assets: Evidence from Rent-to-Own Housing",
  while the booklet uses the V91 title; update the website or accept the mismatch.
  Edits (industry.py / additions.py): page-2 NYC sentence now ends "...close to practice and to the city's housing
  affordability questions"; research-area row renamed "Affordable housing, housing policy and taxes" with Yildirim
  added (tax-exempt housing bonds and mortgage revenue bonds, working paper); to keep every faculty member at exactly
  three table mentions, Yildirim and his credit-card item (RFS 2023) were removed from the "Housing credit, consumer
  lending and macroprudential rules" row (the paper stays on his faculty page); Yildirim themes (brief + industry
  profile) now "Affordable housing, household credit and land markets"; industry expertise adds "affordable housing
  finance"; focus_extra says "tax-exempt bonds for affordable housing"; CONTRIBUTIONS policymakers line leads with
  "affordable housing finance and housing assistance programs". Rebuilt all three editions (72 / 10 / 10 pp, verify
  752/0), copies synced (md5), six faculty pages and the email regenerated (email carries the NYC sentence).
  Sonnet check of all six edits: PASS (every item traces to a pipeline entry or published paper; table mentions 3
  each; brief 10 pp, pages 5-10 one faculty each). No further changes.
- Author asked whether faculty titles belong in the brief; advised yes; "proceed". Added `TITLES` to
  `booklet/content/additions.py` (Assistant Professor of Real Estate for Coven, Gilbukh, Hu, Li, Yoon; Professor and
  Chair, William Newman Department of Real Estate for Yildirim; sources in the comment) and a small grey title line
  under each name in all three builders (styles b_ftitle / i_ftitle / ftitle). Industry edition spilled to 11 pages
  (Yildirim's recognition box); dense pages now use tighter spacers, back to 10. Brief 10 pp (pages 5-10 one faculty
  each), long edition 72 pp, verify 752/0; copies synced; six faculty pages regenerated. VERIFY: Heejin Yoon's exact
  title (scanned CV, no text layer); change `TITLES` and rebuild if it differs.
- Author: include Eunkyu Lee, Ph.D., Research Associate at the Institute (not faculty), CV supplied from
  `Dropbox/BARUCH/NEWMAN REAL ESTATE DEPT/.../Faculty AnnualReport/Eunkyu Lee/2025/Eun Kyu Lee Vita January 2026.pdf`;
  copied to `Eunkyu Lee/CV_Eun Kyu Lee Vita January 2026.pdf` (git-ignored). CV facts used: Research Associate,
  Steven L. Newman Real Estate Institute, 2016-ongoing; Ph.D. 2016 (Cleveland State, Urban Studies and Public Affairs,
  real estate specialization); coauthor of RETurning to REITs; author with Yildirim of the Housing Market Trends and
  NYC Multifamily Market Trends reports, Onondaga/Micron reports, NYC Construction Trends, condo/co-op conversion
  and opportunity-zone studies; in progress: Municipal Bond Financing for Affordable Housing; carbon emissions and
  mortgage default in CMBS (both with Yildirim). Placement: one sentence in the Institute block on brief page 2
  (`industry.py` NEWMAN text: "The Institute's Research Associate, Eunkyu Lee, Ph.D., prepares these reports with
  Yildiray Yildirim and coauthors department research on REITs, tax-exempt housing bonds for affordable housing and
  carbon emissions in CMBS.") and a clause in the email's Institute paragraph. Not a faculty page. The industry and
  long editions have no Institute block, so they are unchanged in text. Brief page 2 still fits (10 pp); copies synced.
  Sonnet check against the CV: title, Ph.D., every named report, the REIT paper and the two in-progress papers all
  trace to the CV ("tax-exempt" wording and the decarbonization title come from Yildirim's website working-papers
  page, read 2026-11-23). Grammar fix applied: "and is a coauthor of department research on ...". Brief rebuilt
  (10 pp), copy synced, email rebuilt. Name spelling: CV writes "Eun Kyu Lee", website and booklet "Eunkyu Lee";
  author to confirm his preferred form.
- Author (2026-11-23): "Maggie and Sonia are both Associate now". TITLES and the email FACULTY list updated to
  Associate Professor for Hu and Gilbukh (their F26 CVs still say Assistant; source is the author). All three editions
  rebuilt (72 / 10 / 10 pp, verify 752/0), copies synced, six faculty pages and the email regenerated.
- Author, minutes later: the promotions are set but not yet official; "to be safe lets list them as Assistant".
  Reverted Hu and Gilbukh to Assistant Professor in TITLES and the email; all editions rebuilt (72 / 10 / 10 pp,
  verify 752/0), copies synced, faculty pages and email regenerated. When the promotions become official: change the
  two TITLES lines and the two email entries to Associate and rerun the three builders and the email builder.
- Author asked which other 2022-2026 journals belong in the "published in" sentence; inventory given; author chose
  the Review of Finance only (FT50; Hu, Review of Finance 2023, featured). Added after the Review of Financial Studies
  in `industry.py` WHO[1]; brief (10 pp), industry (10 pp), long edition (72 pp, verify 752/0) rebuilt, copies
  synced, faculty pages and email regenerated. Italic kept for journal names (author asked bold vs italic; advised
  italic).
- Next: author hosts the six PDFs, pastes the URLs into FACULTY_LINKS, reruns the builder, reviews
  `docs/email/Institute_Research_Update_Nov2026.pdf`; A and B remain in
  `docs/2026-11-23_institute_research_update_email.md` as alternatives.

## 2026-11-23 (evening): November booklet built

- Extracted the October booklet into `booklet/content/original.json` (PyMuPDF; 6 faculty pages, 21 summaries,
  bold/italic kept; 0 hyphen-broken lines).
- Wrote `booklet/content/additions.py` (Part I + faculty additions) from the md drafts, the memo's public parts,
  the five CVs and the faculty websites (joshuacoven.github.io, sites.google.com/view/wei-li-finance,
  sites.google.com/site/gilbukh, sites.google.com/view/maggiehu-academic, yildiray-yildirim.com; all read
  2026-11-23; none listed a 2022–2026 journal article missing from the paper set).
- Built `Faculty_Research_Highlights_Nov2026.pdf` with ReportLab (Georgia + Helvetica Neue), 60 pp; verified
  with `booklet/verify_booklet.py` (619/619) and a residual-text check on both PDFs (no dropped blocks).
  Rendered and inspected cover, about, contents, Part I, faculty pages and sample summaries.
- Sonnet audit (round 1) of additions.py against the CVs, md drafts and memo: ~95 items checked, 9 findings.
  Fixed: "Homer Hoyt" -> CV wording "AREUEA Hoyt Dissertation Award"; working-paper title restored to the website's
  "Reach Household?"; recruitment-criteria paragraph removed from Strategic Direction (outward document);
  "proptech firms" dropped; "Department Vice Chair" removed from recognition (service, not an award).
  Kept with reasons: Yoon JBFA year 2023 (the article's own citation line reads "J Bus Fin Acc. 2023;50:236–266";
  her CV says 2022); Gilbukh price-to-rent 2023 (article: "Real Estate Econ. 2023;51:503–532"; CV says 2022);
  Li fragmentation paper R&R at RoF per website (CV: submitted to JFQA), flagged for the author; "fiscal
  consequences of household mobility" is supported by the Coven urban-flight summary in the booklet itself.
  Round 2 (Sonnet): all five fixes confirmed in additions.py and in the PDF text; 60 pages; 619/619; Strategic
  Direction reads cleanly after the removal; both year decisions confirmed against the article PDFs. Closed.
- Brief (10 pp) built the same evening at the author's request ("we can't make more than 10 pages"): see
  `docs/2026-11-23_booklet_nov2026_build.md`, section "The 10-page brief". Takeaways condensed from the bottom
  lines; numeric check passed. Sonnet audit of the brief: 21 takeaways + 11 extras checked, 6 findings; fixed the
  two qualifier changes (density "not the main driver" restored; Yoon "through independent managers" restored) and
  the cut IJCHM subtitle; the other three are deliberate omissions for space (PSC-CUNY award, AREUEA-ASSA honorable
  mention, "job market paper" tag), status of what remains unchanged. Rebuilt; 10 pages; copy refreshed.
- Coven R&R papers featured in both editions (author: they represent his research better; he is institutional
  ownership/finance; "we don't want to be seen as an urban economics department"). Summaries written from the
  papers (`booklet/content/coven_rr.py`; PDFs in `Joshua Coven/WP_*.pdf`); profile and themes rewritten; long
  edition 65 pp, brief 10 pp; verify 676/676. Sonnet audit of the two summaries against the papers: ~130 claims,
  0 wrong numbers, 12 wording points, all applied (mergers raise rents modestly while lowering prices; "backfire"
  -> "raise rents"; 64% to small landlords without "not owner-occupiers"; lenders paragraph reframed; AER:
  turnover/listings claims removed, land value tax "at a higher rate", NC lot-size evidence placed correctly, ages
  harmonized to 25–44, LTV/PTI framed by group, estate-planning sentence softened). Rebuilt and verified.
- Yildirim themes now include "Climate risk in housing and CMBS" (from his working-paper titles: physical climate
  risk and marketability of homes; high temperature and real estate; climate-risk allocation and pricing in CMBS;
  building decarbonization policy in CMBS) and "REITs, CMBS and institutional real estate capital" (author asked for
  institutional ownership; no working paper is explicitly about it, so it is expressed through REITs/CMBS; author to
  confirm). Override lives in additions.THEMES_OVERRIDE.
- R&R papers featured for every faculty member (author: "put revise and resubmit, only top two articles of each
  faculty"; "submitted can stay in the pipeline"): Gilbukh 1 (JUE), Hu 1 (AEJ: Micro; her Review of Finance R&R
  "Weathering the Storm" is not available on SSRN, so only one), Li 2 (RoF, JET), Yoon 1 (REE), Coven 2. Papers
  downloaded (NBER, SSRN via the author's Chrome session, Gilbukh's GitHub) and filed as `<faculty>/WP_*.pdf`;
  summaries in `booklet/content/rr_papers.py` (Coven's in `coven_rr.py`); featured R&Rs removed from the pipeline
  lists, submitted/in-progress items kept. Long edition 76 pp (34 units, 810 strings, 0 failures); brief 10 pp (Hu
  and Yildirim pages use a denser style; Hu's three unsummarized articles and grant folded into one line).
- Yildirim recognition added (author: "mention best paper award, check V91 for RTO"): EFMA-WRDS Conference Best
  Paper Award, 35th EFMA Annual Meeting (Kristiansand, 2026), for "A Traded-Market Value Process for Individual
  Homes and the Valuation of Purchase Rights" (with Jarrow), per the V91 title-page footnote in
  ~/research/Jarrow_RTO/paper/versions/V91/main_91.tex; pipeline title updated to the V91 title (earlier
  circulated as the rent-to-own paper; the website still lists "Payoff Risk and Option Valuation for Nontraded
  Assets").
- Sonnet audit of the five new summaries against the papers: ~174 claims, 0 wrong numbers, 25 wording points
  (dropped hedges, causal language, one misattribution: in the Li-Song TBA paper only asset-specific sellers get
  worse liquidity; high-value pooled sellers get better liquidity but a price discount). All 25 applied (e.g. "as
  much as 76% with top agents"; "predict fewer unfinished projects", 55% as a back-of-the-envelope figure; "tends
  to lower concentration"; "split evenly between two dealers"; Yoon "no comparable federal relief", closures
  "consistent with" landlords turning over tenants, no "evict/pushed out"). Rebuilt and verified.
- Award wording (author: "the award was on the paper related to RTO contract"): recognition and pipeline entries now
  name the rent-to-own contract paper with Jarrow first, with the current V91 title and the earlier circulated title.
- Maggie Hu restricted to real estate papers (author): "Fiduciary Duty of Loyalty and Corporate Culture" (RCFS) and
  "Numerological Heuristics and Credit Risk in P2P Lending" (ISR) dropped from her featured list, the IJCHM
  Covid/peer-to-peer-accommodation article dropped from "also published", focus and themes rewritten (no "corporate
  finance and fintech"); counts now 26 studies = 19 published + 7 R&R. Mechanism: additions.EXCLUDE_STUDIES /
  FOCUS_OVERRIDE / THEMES_OVERRIDE applied in load_faculty(). Long edition 72 pp (32 units, 752 strings, 0
  failures); brief 10 pp. Copies in Faculty Publications refreshed.
- Department web page (author asked "should we change it?"): read the Zicklin page through Chrome; assessment and a
  drop-in research paragraph in `docs/2026-11-23_department_webpage_copy_proposal.md`. Nothing published; the
  author decides and the Zicklin web team edits.
- Web package built at the author's "proceed": `docs/web/Department_Webpage_Copy_2026-11-23.docx` (+ PDF; plain black,
  7 pp): Section 1 replacement opening block; Section 2 a "Faculty Research" page listing all 26 featured papers
  under the three questions (journal/year or R&R status, one-line takeaway, link); Section 3 editor instructions
  (delete the duplicated block, rename "Faculty" to "Faculty Research", attach the 10-page brief). Built by
  `docs/web/build_webcopy_docx.py` from `webcopy_content.json` (generated from the booklet data). The grouping of
  papers under the three questions is the assistant's, defensible from each paper's bottom line; author to confirm.
  The website itself was NOT edited (no CMS access); the author sends the package to the Zicklin web team.
- INDUSTRY EDITION (author: the brief will go to industry contacts for consulting projects and in an email blast
  "so people know what we do"): `Faculty_Research_Highlights_Nov2026_Industry.pdf` (10 pp) built by
  `booklet/build_industry.py` from `booklet/content/industry.py` + the verified summaries. Pages: cover; Who We Are
  and What We Can Do (identity + six PROPOSED engagement modes: custom research, valuation/risk modeling, policy
  impact assessment, data partnerships, advisory/briefings, student project teams); Where Our Research Meets Your
  Questions (12-row expertise map: question -> faculty -> evidence, featured papers only); six faculty pages
  (expertise line, profile, areas, selected research with takeaways, current work, recognition; Yoon leads with
  housing finance); Working With Us (scoping, confidentiality, independence, deliverables; industry box; CONTACT
  with [verify] placeholders for email/phone/Newman Institute). Author must (1) confirm the engagement modes and
  the working-with-us terms, (2) fill the contact block, before any email goes out. Copy in Faculty Publications.
- Crosswalk (author, with a screenshot of the table): Yildirim's principal-markets cell now reads "CRE debt, CMBS,
  leases, REITs, residential valuation, climate and catastrophe risk, insurance" (supported by the IME 2026 paper and
  the climate working papers). The brief's page 3 lost its closing "shared research question" sentence to stay at 10
  pages. Industry edition: Yoon's profile leads with housing finance. All three PDFs rebuilt and copied.
- Brief page 2 (author, with screenshots): the three mission-statement paragraphs replaced by the two "who we are"
  paragraphs from the industry edition; "Why this positioning" deleted ("sounds odd and justifying what we do");
  the three questions now close the page. "Why this positioning" also removed from the long edition's identity page
  (its statement paragraphs kept). Both rebuilt, verified (752/752), copied.
- Brief page 4 (author: "we can't say loudly where we are heading and deepen; it may sound odd"): the strategic-goal
  box and the "intends to deepen" table replaced by the expertise map from the industry edition (question -> faculty
  -> evidence) plus the companion-volume note. The long edition keeps its Strategic Direction page. Brief rebuilt
  (10 pp), copied.
- Page-2 wording (author): "Research Identity" dropped everywhere ("it restricts us"); the big headline on the brief's
  page 2 deleted and the page now opens as "Research at the William Newman Department of Real Estate"; the
  three-column block uses the softer labels Field / Focus / In short (author's final choice after first
  asking for the originals), followed by the two who-we-are paragraphs, the quote box, the research proposition and the three
  questions. Same retitling in the long edition (Part I = "Research Focus and Strategy"; cover subtitle "Research
  Focus, Strategy and Recent Publications"). No "research identity" wording remains in either PDF. Both rebuilt,
  verified (752/752), copied.
- Who-we-are sentence: the author first found "is a research department" odd, then said "keep as is"; the original
  sentence stands (industry.WHO). An alternative ("educates undergraduate and graduate students in real estate and
  conducts research in the financial economics of real estate") was tried and reverted.
- Who-we-are sentence now "Our faculty study how capital..." (author: delete "six"). The covers still say "Six
  faculty profiles" in the in-this-edition line and the long edition's About page says "six faculty members";
  not changed unless asked.
- Who-we-are paragraph 2: journal names italicized; Journal of Urban Economics and Journal of Real Estate Finance
  and Economics added (both have featured 2022–2026 articles). Brief and industry edition rebuilt and copied.
- Data sentence now names Cotality (formerly CoreLogic) property, deed and mortgage records (author). Rebuilt, copied.
- Data sentence: "mobile-phone foot-traffic data" deleted (author). Rebuilt, copied.
- Brief made audience-neutral (author: one version for industry AND academia/other outsiders): page 4 retitled
  "Research Areas and Representative Work" with columns Research area / Faculty / Representative work (content
  unchanged); cover subtitle "Research Focus and Recent Publications, 2022–2026"; in-this-edition line updated. The
  industry edition keeps the "your questions / talk to" framing for consulting outreach.
- Design: the author rejected the Baruch-blue and teal variants ("keep the original"); those files were deleted from
  both folders (the themeable palette, BOOKLET_THEME in build_booklet.py, stays; default navy). The cover now
  carries a photo band of the Steven L. Newman Hall entrance below the navy title block (asset from the
  department's May 2026 newsletter; see booklet/assets/README.md, rights holder [verify]); cover layout
  re-spaced (title block 250 pt, photo 190 pt). Applied to all three editions; all rebuilt, verified, copied.
- Research-area table rebalanced (author: equal mentions per faculty, and areas may list several people): now 9
  shared areas, each faculty member named exactly 3 times (industry.MAP; brief page 4 and industry edition). Every
  evidence item is a featured paper or a listed working paper. Both rebuilt (10 pp each) and copied.
- Table (author): OTC row deleted (its papers folded into Wei Li's MBS row); new row "Housing credit, consumer lending
  and macroprudential rules" (Yoon, Yildirim, Gilbukh, Li). Now 8 areas; every faculty member named exactly 3 times.
  Both editions rebuilt (10 pp) and copied.
- Companion-volume note under the table deleted (author), in the brief and the industry edition. Rebuilt, copied.
- Three-questions page: faculty examples now alphabetical (Coven, Gilbukh, Hu, Li, Yildirim, Yoon) in all three
  questions (additions.PILLARS), and the crosswalk table rows too; brief and long edition rebuilt, verified, copied.
- Newman Institute block added to the brief's page 2 (author asked; assistant had recommended industry edition only):
  navy band "Applied research through the Steven L. Newman Real Estate Institute" + box naming the Institute's report
  series (NYC Housing Market Trends 2022-2025, NYC Construction Trends 2023, Onondaga/Micron reports 2023-24, condo/
  co-op conversion, opportunity zones) and the Research Roundtable, framed as Institute reports, not faculty research
  (source: Institute research page, read 2026-11-23; industry.NEWMAN). Page 2 type/spacing tightened to keep 10 pp.
  Provenance of the Roundtable sentence (author asked "where did you get this"): the Institute page states verbatim
  that the agenda is "shaped by our Research Roundtable, an informal advisory group of leaders from sectors including
  real estate development and management, finance and capital markets, brokerage, economics, sustainability, urban
  planning and public policy"; the block condenses that list. URL:
  https://zicklin.baruch.cuny.edu/faculty-research/centers-institutes/steven-l-newman-real-estate-institute/research/
- Yildirim focus paragraph reworded (author: real estate research, no "fixed income"): "research is in real estate
  finance: the financing, securitization and valuation of real estate and the risks that shape it..." with the
  featured studies listed; inflation-linked securities no longer named in the paragraph (the paper stays in the list).
  additions.FOCUS_OVERRIDE; all three editions rebuilt, verified, copied.
- Industry research-idea list written at the author's request: `docs/2026-11-23_industry_research_ideas.md` (18 ideas,
  each tied to a featured paper or listed working paper; brainstorm only, not in any outward document).
- NOT COMMITTED: the booklet code/content and this handoff are uncommitted in the Dropbox clone because the repo
  is still public and the commit would publish CV-derived statuses and the full summary text. Author: make the
  repo private, then `git add booklet docs .gitignore && git commit && git push`.
- Copied the PDF to `Dropbox/Yildiray_Eun/Faculty Publications/` (md5 identical).
- Saved the pasted research-identity memo as `docs/2026-11-23_research_identity_memo_CONFIDENTIAL.md`
  (git-ignored). Added `__pycache__/` and `booklet/build/` to .gitignore.
- Next: author works the [verify] list; decide on summaries for the three Hu papers; repo to private.

## 2026-11-23: folder set up, CVs filed, CV-vs-paper-set check

- Compared the five CVs (Coven, Gilbukh, Hu, Li, Yoon) and the Yildirim website against the 21-paper set.
  Only gap: the three Hu papers above. Yoon's CV is a scanned image; read visually, no text layer.
- Cloned the repo into Dropbox/BARUCH/Department_mission (the author had just created it on GitHub).
- The author copied the Faculty Publications set (21 PDFs, booklet, brief) into the folder; the assistant
  filed each CV into the matching faculty folder with a `CV_` prefix.
- Added .gitignore (all PDFs, .DS_Store) and this handoff. Committed and pushed the text files only.
- Next: author sets repo private; decide on the three Hu papers; then revisit FACULTY_RESEARCH.md against
  the CVs now in the folder (not yet audited line by line).
