# Sheikh Kaif, healthcare data developer

[![Site checks](https://github.com/kaif15-14682/Personal-Portfolio/actions/workflows/site-checks.yml/badge.svg)](https://github.com/kaif15-14682/Personal-Portfolio/actions/workflows/site-checks.yml)

My portfolio. I write SQL, build Retool dashboards and train TensorFlow models from Dhaka, Bangladesh, and I'm training in revenue cycle management at DocPro Health.

**Live site:** https://kaif15-14682.github.io/Personal-Portfolio/

[![Home page of the portfolio](assets/preview.jpg)](https://kaif15-14682.github.io/Personal-Portfolio/)

## What's on the page

- **Hero:** three labels on a ribbon of light: 50+ dashboards built in Retool, the 53,080 histopathological images in my thesis, and the 6 steps to a paid claim. Each label's line follows the ribbon as it moves. Clicking a label jumps to the part of the page where that work runs in full.
- **Projects:** operations dashboards, the ProstadeNet thesis, a Laravel school management system, Rampart (a Bash tool that checks CSV files before loading them), stroke risk prediction, Flutter apps and the Yui & Kai planner (a shared planner for two people on shift work). Each card has a picture, one figure, and links to a walkthrough or the code. The list can be filtered by kind of work.
- **Dashboards:** a case study on a simulated claims set, so no real patient or payer data is shown. The page generates 12 weeks of claims in your browser, and two SQL queries find why first-pass acceptance dropped. Every number on the board is counted from those rows.
- **Healthcare:** one medical claim from the front desk to paid, with a denial on the way.
- **Experience:** five roles on a timeline, then education and competitions.
- **Skills:** each skill, and the projects where it was used.
- **ProstadeNet:** a histopathological image on its way to a grade, with feature maps computed in your browser, a sample of any grade from 0 to 5 to try, and the ten tuning steps from 96.07% to 99.83%.
- **Numbers:** the main figures from the projects, and what each one counts.
- **Stroke risk prediction:** why 94% accuracy wasn't enough.
- **School management system:** the Laravel app from the screen down to the database.
- **Contact:** email, LinkedIn and GitHub.

Two buttons in the top bar (in the menu on phones and tablets) change how the page plays. **Quick view** turns off the intro and the scroll animations and shows the whole page at once. **Autoplay** plays it as a guided tour, and any scroll, tap or key press stops the tour.

## How it's built

One HTML file with plain CSS and JavaScript: no framework and no build step.

- A small WebGL2 renderer draws the ribbon of light and adapts it to the device, as described below.
- GSAP with ScrollTrigger drives the pinned sections, and Lenis smooths scrolling.
- Scripts, fonts and pictures are all served from this repository, so the page doesn't wait on any other server.
- The page follows the reduced-motion setting. The footer shows its weight and load time, measured in your browser.
- Visits are counted with GoatCounter, which uses no cookies and stores no personal data. Its script loads after the page.
- Every push runs four checks in GitHub Actions: Lighthouse, the W3C HTML checker, a typo check and a broken-link check.

### Adaptive rendering

The page measures its frame rate after the intro and scales the ribbon to the device. Text, pictures and other animations stay the same.

| Device | Ribbon |
| --- | --- |
| Desktop | 260 strands, drawn on every frame |
| Phone | 150 strands, drawn about 30 times a second while nothing moves |
| Slow device: below 42 fps, or capped at 30 fps by a battery saver | 60% of the strands, at 1x resolution |
| Very slow device: below 24 fps for about 8 seconds, or no hardware WebGL2 | A still CSS glow |

The ribbon only steps down during a visit. Reloading the page starts it again at full detail.

### Autoplay at different resolutions

Autoplay plans its route from the size of the browser window, so nothing is skipped on a smaller screen. Time goes where there is something to read: every step of a scroll story gets its own time, the case study gets the longest stops, and a move to the next section takes under a second. Pressing Autoplay again after a stop carries on from the same place.

| Screen | Case study | Full tour |
| --- | --- | --- |
| 2K (2560 × 1440) | Fits in the window, so its three steps play in place | About 1 min 20 s |
| 1080p (1920 × 1080) | Also fits, with slightly tighter rows | About 1 min 30 s |
| 1080p at 125% scaling | Taller than the window, so each step has two stops: its explanation and its query's result | About 1 min 40 s |
| Phone (390 × 844) | Two stops per step as well, in a single column | About 1 min 45 s |

In Quick view, or with reduced motion turned on, it jumps one screen at a time and pauses about 4 seconds on each.

## Run locally

```bash
git clone https://github.com/kaif15-14682/Personal-Portfolio.git
cd Personal-Portfolio
python -m http.server 8000
```

Then open `http://localhost:8000`. Opening `index.html` straight from disk works too, but browsers then block the fonts and the thesis feature maps.

## Structure

```
index.html     The whole site: markup, styles and scripts
404.html       The page for wrong addresses
assets/        Tab and home-screen icons, share image and preview image
assets/fonts/  The three fonts, latin subset, with their licences
assets/js/     GSAP, ScrollTrigger, Lenis and GoatCounter
assets/work/   Project pictures
```

## Credits

- Microscope photo (`tissue.webp`): [National Cancer Institute](https://commons.wikimedia.org/wiki/File:Prostate_cancer_%281%29.jpg), public domain.
- Histopathological images (`isup-samples.webp`), cropped: [PANDA challenge](https://panda.grand-challenge.org/data/), [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Bulten et al., "Artificial intelligence for diagnosis and Gleason grading of prostate cancer: the PANDA challenge", Nature Medicine 28, 2022.
- The dashboard picture is rebuilt from the simulated claims on the page. Names and records in the app pictures are sample data.
- Fonts: Geist, Geist Mono and Instrument Serif, under the SIL Open Font License.
- Scripts: GSAP and ScrollTrigger (GreenSock standard license), Lenis (MIT) and GoatCounter (ISC).

## Contact

[Email](mailto:sheikhkaif977@gmail.com) · [LinkedIn](https://www.linkedin.com/in/sheikh-kaif) · [GitHub](https://github.com/kaif15-14682)
