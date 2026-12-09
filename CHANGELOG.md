# Changelog

A short note for each release of the live site. Newest first.
Versions are git tags (`v1.0.0`), so any release can be found and rolled back.

## v1.7.3 (2026-12-09)

- Both Laterloft case studies no longer say Instagram's saved folder cannot be searched. Instagram's Saved now has a keyword search, so the problem is stated as what it is: one long grid you have to scroll. The waitlist site was corrected first.
- The pictures of laterloft.com are re-captured from the live site, so they show the current wording and the newer demo, which uses real screenshots from the app.

## v1.7.2 (2026-11-28)

- On a phone, the screens shown beside a case-study section are about 1.7x larger, so you can actually see what is on them.
- Laterloft's pictures are reframed: the phones were running off the bottom of two of them, and the rest had room to spare. They are now larger and fully in frame.

## v1.7.1 (2026-11-28)

- The About page now arrives in the same order as the rest of the site: the greeting, the text, the photo, then the resume.
- On a wide screen the photo no longer runs on past the end of the writing beside it; the two now finish level. On narrower screens the photo sits below the text, as before, and it now moves there sooner so neither column gets too narrow to read.

## v1.7.0 (2026-11-28)

- Headings are now set in Fraunces, a serif, against Inter for everything else. The site had been one typeface throughout.
- Clicking a project card now carries its picture and title into the case study instead of cutting to a new page, and moving between pages no longer reloads the whole site.
- The page now arrives in the order it should be read: the heading first, then the line under it, then the skills, then the work.
- The word "design" in the heading rolls over to "manage" and back once, shortly after the page settles.
- All of it is off for anyone whose system is set to reduce motion.

## v1.6.0 (2026-11-28)

- New case study: Laterloft.com, the waitlist site for the Laterloft app. It sits second, after the app itself.
- New case study: Laterloft, an Android app for saving Instagram reels and YouTube Shorts into your own categories and finding them again. It leads the Projects page, so the other four each move down one place and the Next project links now run Laterloft, Spunk, Life, Event Management, Website redesign and back to Laterloft.
- Every case study is shorter. The writing is down by about two thirds, to one or two lines a section, each one carrying a decision or a finding instead of a recap.
- Case-study sections without a picture now run the full width of the page instead of sitting in a narrow column with empty space beside them, and from 1440px up the pictures beside the text are larger.

## v1.5.0 (2026-11-26)

- The menu on tablet and phone now slides and fades open instead of snapping, and closes a little quicker than it opens.
- The "Next project" link at the end of a case study responds when you point at it or tab to it: the arrow moves and the title underlines. The sidebar nav links got the same treatment.
- The Projects page arrives in order: the skill pills, then the heading, then the cards, about half a second in total.
- Case-study sections fade up as you reach them, and a thin bar across the top of the page shows how far through you are.
- All of it is off for anyone whose system is set to reduce motion, and the pages read exactly as before with JavaScript turned off.

## v1.4.3 (2026-11-26)

- The project card titles on the Projects page now read as titles: larger and in the heading weight, instead of sitting at almost the same size and weight as the "Mobile app · 2026" line beside them. On very narrow phones that line now drops below the title rather than squashing it.

## v1.4.2 (2026-11-15)

- The email and LinkedIn icons in the desktop sidebar are half again as large, with the same spacing between them. Their size elsewhere is unchanged.

## v1.4.1 (2026-11-15)

- New contact address: apurva.singh.ux@gmail.com, used by the sidebar copy button, the contact row and the About page.

## v1.4.0 (2026-11-15)

- On tablet and phone, where the sidebar is replaced by the menu button, every page now ends with a "Get in touch" row: the email address and a LinkedIn link. Before this, a visitor had to open the menu to find any way to make contact.

## v1.3.1 (2026-11-15)

- On screens wider than 1440 the content now fills the width instead of leaving empty space on the right, so the project cards and case-study images get bigger. Images are served at the larger sizes, so they stay sharp.

## v1.3.0 (2026-11-15)

- The Projects page opens with a row of skill pills, a heading and a short intro, above the project cards.

## v1.2.0 (2026-10-16)

- The email icon (sidebar and mobile menu) now copies the email address and shows "Copied!".
  Screen readers hear it too. If copying isn't possible, it opens the mail app instead.

## v1.1.0 (2026-10-16)

- New case studies: Event Management (admin dashboard) and Website redesign (NYAF school registration for BriBooks).
- Life: refreshed mockups from Figma, updated section 04 text, and a new gallery: item sheets, cart and order.
- Projects page: four tiles (Spunk, Life, Event Management, Website redesign); Back to top now shows.
- Next project links run Spunk → Life → Event Management → Website redesign → Spunk.

## v1.0.2 (2026-10-10)

- Home: Back to top only appears when there are more than 3 projects.
- About: each Experience line (company, role, dates in brackets) stays on one line on desktop;
  Education entries get the same gap as Experience. Between 1024 and 1199px the resume
  uses the 2x2 layout so lines never wrap.

## v1.0.1 (2026-10-10)

- Each page has one address: `/about/` now redirects to `/about`, and the canonical tag matches.
- The 404 page is kept out of search results.

## v1.0.0 (2026-10-10)

First live version at https://apurva-singh-ux.vercel.app

- Homepage project grid generated from the case studies.
- Case studies: Spunk (dating app) and Life (school canteen, uniform and supplies).
- About page and a 404 page with a Morse easter egg.
- WCAG 2.2 AA accessibility pass; Lighthouse 100 on every page.
