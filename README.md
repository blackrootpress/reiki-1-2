# Branchlight Reiki courses

Self-paced Reiki Level 1 and Level 2 courses by Luke Allis, hosted on GitHub Pages. Free while they're in beta.

- Live site: https://blackrootpress.github.io/reiki-1-2/
- Homepage: https://www.branchlight.net/ (hosted on Wix, not in this repository)

## Files
- `index.html`: course landing page, with the beta note, donations and companion zines
- `start.html`: sends learners to the right level. The landing page is also embedded on https://www.branchlight.net/reiki-courses, where browsers hide saved progress, so its button goes through this page
- `reiki-level-1.html`: Level 1
- `reiki-level-2.html`: Level 2
- `tree.webp`, `tree-lit.webp`: Luke's tree photo, for the landing page and the lesson banners
- `cover-*.webp`: zine covers
- `donate-qr.png`: PayPal donation QR code

Keep all of these in the same folder. The courses are plain HTML, CSS and JavaScript, with no build step.

## How it works
- Progress saves in the learner's browser (localStorage). Nothing is sent to a server, and there are no accounts. Changing the site's web address would reset saved progress, though resume codes would still work.
- **My progress** shows a resume code that restores completed lessons, current page and best quiz score on another device. A downloadable progress file also backs up the practice log.
- Clicking **Next** marks a lesson complete. The final quiz unlocks when every lesson is complete, and 80% passes.
- Level 2 opens once the Level 1 quiz is passed, or with the resume code from a finished Level 1. Anyone who already started Level 2 keeps access. This guides people through in order. It is not security: everything in this repository is public.
- Every lesson ends with a practice task, and learners can keep a **Practice log** to print or email.
- Attunement requests and practice logs go to luke@branchlight.net.

## Before charging for the courses
Files in a public repository can't be protected. Paid lessons would need to live somewhere with logins. Never commit passwords or paid course material here. Deleting a file does not remove it from the repository's history.

## Publishing
**Settings > Pages**: deploy from a branch, **main**, **/(root)**. Changes pushed to `main` go live in a few minutes.
