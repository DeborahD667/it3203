# HTTP and HTTPS — IT 3203 Milestone 3

Author: Deborah Daramola

## Open the website
Extract this ZIP and open `index.html`. Keep the other files and the `assets` folder alongside it. There is no build step or package installation. The website uses plain HTML, CSS and JavaScript.

## Website files
- `index.html`: home, introduction, contents and request-response diagram.
- `concepts.html`: seven terms and HTTP examples.
- `evolution.html`: HTTP history, version comparison and performance trade-offs.
- `https.html`: TLS, certificates, connection limits and HTTP/HTTPS comparison.
- `references.html`: numbered RFC sources and further reading.
- `about.html`: author, site guide and learning goals.
- `quiz.html`: 10-question assessment and results.
- `styles.css`: the single external stylesheet for every page.
- `script.js`: the single external JavaScript file for navigation and the quiz.
- `assets/`: original SVG diagrams.

## Responsive behavior
The base layout is for narrow screens. At `40rem` (640px with a 16px initial font size), the menu changes from a toggle to horizontal wrapping links and quiz buttons can sit side by side. At `64rem` (1024px), the home introduction becomes two columns. Articles use a maximum width and fluid side padding. Images preserve aspect ratio. Comparison tables scroll in labelled keyboard-focusable containers instead of widening the page. Text inputs and menu controls have a minimum height of 44px. Quiz answer labels are also at least 44px high.

All pages use a viewport meta tag. Users can zoom; no viewport setting disables zoom. Buttons work by tap or keyboard. JavaScript updates `aria-expanded` and restores menu focus after Escape. Without JavaScript, the menu remains visible. The quiz displays a message explaining its JavaScript requirement.

## Quiz rules
Two text questions, seven single-choice questions, and one select-all question. Each is worth one point, with seven points required to pass. The select-all question uses exact-match grading. Text answers ignore case and extra spaces. A timestamp deadline enforces the 600-second limit, including after returning from a background tab. Results show pass/fail, score, time, each answer and the correct answer. Retake and Start Over clear the attempt and restart the clock. Quiz state does not persist after reloading or leaving the page. This is a client-side learning exercise, not a secure exam.

## Publish the update to GitHub Pages
1. Extract the source ZIP.
2. Open your existing website repository on GitHub.
3. Upload the seven HTML files, `styles.css`, `script.js`, and the `assets` folder to the same published location as the old `index.html`. Replace the matching old files. Do not upload only the ZIP or add an extra enclosing directory.
4. Remove the old `quiz.js` from the repository. The new pages use `script.js`. The old `assets/quiz-results.jpg` is no longer needed.
5. Commit the changes. Keep the current Pages branch/folder if it already works.
6. In repository Settings > Pages, check the published site URL. Wait for the deployment to finish and refresh the site, using Ctrl+F5 if cached files remain.
7. Verify all seven links and the quiz on the public URL, then perform the real smartphone test described in the testing materials.
8. Put the direct clickable site URL in D2L Comments. Attach the source ZIP and export the accompanying design/testing presentation to PowerPoint. If the URL changes, update the Teams student-work tracking file.

Publication is pending because the existing repository URL/access was not supplied. No GitHub deployment is claimed in this package.

## Changes from Milestone 2
All seven HTML files and `styles.css` changed. `script.js` replaces `quiz.js` and runs on all pages. The research includes a clearer HTTP/3 trade-off discussion and an HTTP/HTTPS comparison table. The About page focuses on the website rather than an old results screenshot. The two SVGs remain original project assets.

## Evidence and remaining work
The separate testing package includes screenshots at desktop, tablet and mobile-sized browser settings, plus quiz behavior evidence. Mobile simulation is not an actual smartphone test. Add real-device screenshots and device/browser details to the report before submission. Also verify the deployed public GitHub Pages site.
