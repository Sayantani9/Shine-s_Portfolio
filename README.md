# Sayantani Banerjee | Portfolio

Personal portfolio of **Sayantani Banerjee**: Computer Science student at Anna University, building AI products, research and communities.

A static site with no build step and no framework. Plain HTML, CSS and JavaScript, deployed on Vercel from this repository.

**Live site:** https://shine-sportfolio.vercel.app/ · **GitHub:** [@Sayantani9](https://github.com/Sayantani9) · **LinkedIn:** [Sayantani Banerjee](https://www.linkedin.com/in/g-sayantani-mb-65337230b/)

---

## What the site does

| Piece | How it behaves |
|---|---|
| **Name opening** | The name builds letter by letter, then the photo trail starts |
| **Photo trail** | Move the cursor across the top of the page and your pictures follow it, each with its title. On phones they sit in a swipeable strip |
| **Liquid glass** | The navigation bar, every section headline, every bar and the floating buttons are translucent glass with a highlight that follows the pointer |
| **Sunset scroll** | The page background drifts from soft lemon through green and cyan to pale blue as you scroll |
| **Pour scroll** | Section headlines fill with colour like liquid as they arrive |
| **Follow text** | A small label follows the cursor and says what a thing does ("Hold to open", "Click to know more") |
| **Star cursor** | A shining star by default, a magic wand over anything you can open |
| **Bars** | About, Mentorship, Research and the three Experience groups are single horizontal bars. Rest the cursor on one to open it, click to pin it open |
| **Rows** | In Experience, Achievements and Research, a coloured marquee runs only while the cursor is on a row. Click a row and the details, certificate and pictures drop down |
| **Journey path** | In Achievements, sticky notes sit along a winding path from the start to now. Click a year and both columns show only that year |
| **In their words** | A horizontal stack of cards. Hover widens a card, click reads the full post |
| **Eyes** | Blinking eyes sit on the right edge and follow the cursor. Hover or click and a solar system of links opens: LinkedIn, Instagram, GitHub, Medium, WhatsApp (work only), email and the resume |
| **Resume** | The Resume button in the navigation bar downloads the PDF directly |
| **Smooth scroll** | Mouse-wheel scrolling is eased across the whole page. It switches off for people who prefer reduced motion |

---

## Folder structure

```
index.html                 the whole site in one file: styling, behaviour and YOUR CONTENT
trail/                     photo-trail pictures and trail.json (titles)
photos/shine.png           transparent portrait in the hero
certificates/              certificates, named by slug (see below)
events/<slug>/1.jpg        pictures for an item, named by slug
events/mentee-<name>/      cropped LinkedIn posts for In their words
papers/                    full manuscripts linked from Research
resume/                    Sayantani_Banerjee_Resume.pdf
```

`index.html` is self-contained. Keep the picture folders (`photos`, `trail`, `certificates`, `events`, `papers`, `resume`) next to it so the images, certificates and resume download are found.

---

## Run it locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` by double-click also works, but the trail titles and some images load more reliably through a local server.

---

## Deploy: GitHub then Vercel

```bash
git add .
git commit -m "Portfolio V12"
git push
```

In Vercel: Add New, Project, import the repository, Framework Preset **Other**, leave Build Command and Output Directory empty. Every `git push` redeploys.

---

## Add pictures to the photo trail

1. Put the new picture in `trail/` (JPG, about 900 px wide, under 250 KB).
2. Add a line to `trail/trail.json` with the file name and the title shown over the picture:

```json
{ "src": "trail/hackathon-win.jpg", "title": "Hackathon Winner" }
```

The pictures cycle in order as the cursor moves. Titles stay short, for example "Toastmasters · Pathways Celebrity", "Hackathon Winner", "Codesy'26".

The Toastmasters photo has the wall posters behind it blurred, so the college name is not visible.

---

## Edit the content

All content is in `index.html`, in the block between `/* ===== YOUR CONTENT` and `/* ===== END OF YOUR CONTENT`. The top-level blocks are:

| Block | What it controls |
|---|---|
| `links` | LinkedIn, GitHub, Instagram, Medium, WhatsApp, email, resume, ORCID and the LinkedIn posts link |
| `about` | Summary, story, education (CGPA and school percentage), focus areas, toolkit |
| `mentorship` | Summary line, the three numbers and the 1:1 topics |
| `experience` | Three groups (Now, Ten internships, Leadership and start-ups). Each lists slugs |
| `achievements` | The Academic and Out of the box rows. `col` is `a` or `o`; `years` decides which sticky note opens it |
| `years` | The sticky notes on the journey path |
| `research` | Written, reviewed and other research, as slugs |
| `projects` | The project cards |
| `voices` | The cards in In their words |
| `details` | The text, facts and links shown when a row is opened, keyed by slug |

Each information appears once. To add an achievement, add a short row in `achievements` and a record with the same slug in `details`.

### Certificates and pictures for any item

Name files after the item's slug and drop them in; the site finds them automatically.

* Certificate: `certificates/<slug>.jpg` (or `.png`, `.pdf`). For several: `<slug>-2.jpg`, `<slug>-3.jpg`.
* Pictures: `events/<slug>/1.jpg`, `2.jpg`, `3.jpg` in order.

Slugs for experience, achievements, research and projects:

| Slug | Item |
|---|---|
| `eai-strategy-consulting-intern` | Strategy Consulting Intern, EAI |
| `drudow-intern` | Growth Intern at Drudow |
| `how-did-i-complete-10-internships` | How did I complete 10 internships? |
| `infosys-springboard-pragati-intern` | Infosys Springboard Pragati Intern |
| `gssoc-campus-ambassador` | GSSoC Campus Ambassador |
| `gssoc-mentor-intern` | GSSoC Mentor Intern |
| `gssoc-coding-intern` | GSSoC Coding Intern |
| `program-coordinator-apprenticeship` | Program Coordinator Apprenticeship |
| `research-intern-at-ssn` | Research Intern at SSN |
| `nexus-spring-of-code-developer` | Nexus Spring of Code Developer |
| `elite-coders-winter-of-code-developer` | Elite Coders Winter of Code |
| `elite-coders-summer-of-code-mentor` | Elite Coders Summer of Code Mentor |
| `ecokadai-market-survey` | Market Survey Intern |
| `entrepreneurship-development-cell` | Leading the Entrepreneurship Development Cell |
| `chief-coordinating-officer` | Chief Coordinating Officer |
| `vice-president-memberships` | Vice President, Memberships |
| `community-lead` | Community Lead |
| `sanghamitra-ventures-junior-developer` | Junior Developer |
| `yz-sv-tif-unified` | YZ × SV × TIF, unified |
| `icpc-2025-institute-rank-1` | ICPC 2025, Institute Rank 1 |
| `genesis-2026-srm-vadapalani` | Won GENESIS at SRM Vadapalani |
| `clash-of-coders` | 2nd Position, Clash of Coders |
| `techgium-lnt` | TECHgium, L&T Technology Services |
| `cii-foundational-applied-machine-learning-and-ai` | Foundational Course on Applied Machine Learning and AI |
| `smart-india-hackathon` | Smart India Hackathon |
| `isro-finalist` | Vayunetra for ISRO |
| `cognizant-finalist` | Present, Proof! |
| `ideathon-anna-university` | First Runner-up of 500+ teams |
| `toastmasters-triple-crown-rockstar-pathway-champion` | Triple Crown, Rockstar & Pathway Champion |
| `area-a3-international-speech-contest` | Bronze Medalist, Area A3 Speech Contest |
| `seattle-global-social-business-pitch` | Won the Global Social Business Pitch |
| `start-up-tn-global-student-entrepreneurship-awards` | Finalist, Global Student Entrepreneurship Awards |
| `iit-madras-incubators-summit-founderx` | Ideas to Impact, Top 10 Start-ups |
| `windergy-india` | Windergy India 2026 |
| `makeai-and-medicall` | MakeAI & Medicall |
| `parts2power` | Parts2Power |
| `codesy-dhanalaxmi-shrinivasan-college` | Codesy |
| `yuci-global-event-srm-easwari` | YUCI, Global Event |
| `asisc-and-memorial-debates` | ASISC, Clifford Hicks & Frank Anthony Debates |
| `house-head-captain-and-writer` | House Head Captain & Writer |
| `bharatnatyam` | Bharatnatyam |
| `recycle-2025-iit-guwahati` | Shuddh: The Self-sustainable, Self-cleaning, Smart, AI-driven Waste Segregator and Waste to Wealth Generator for a Clean, Green Zero Waste Future |
| `conceptual-prototype-design-of-the-shuddh-smart-waste-segregation-system` | Conceptual Prototype Design of the SHUDDH Smart Waste Segregation System |
| `ai-driven-adaptive-traffic-signal-control` | AI-Driven Adaptive Traffic Signal Control Using Computer Vision and Existing CCTV Infrastructure |
| `mind-2026-samarkand` | Generative model for extended dance sequence generation from a video |
| `iqac-ssn-2026` | Computational identification and classification of Shirobedhas using temporal dance features |
| `multifunctional-materials-radiation-measurements` | Fin Dual-Doped RFET based SRAM circuit under heavy ion irradiation |
| `peer-review-2026-1` | Peer review 1 of 4, Journal of Environmental Management |
| `peer-review-2026-2` | Peer review 2 of 4, Journal of Environmental Management |
| `peer-review-2025-1` | Peer review 3 of 4, Journal of Environmental Management |
| `peer-review-2025-2` | Peer review 4 of 4, Journal of Environmental Management |
| `shuddh-provisional-patent` | Provisional Patent, SHUDDH |
| `iit-madras-stem-research` | STEM Research, IIT Madras |
| `research-assistant-intern` | Research Assistant Intern |
| `project-sanghamitra-ventures-yz` | Sanghamitra Ventures & YZ? |
| `project-runway` | RUNWAY: Occlusion-Aware Overtaking Advisory |
| `project-freshy` | FRESHY: AI-Powered Grocery Inventory Intelligence |

### In their words

Each card in `voices` has a `post` field. Paste the person's LinkedIn post link there and the card's button opens that post. Until then it opens the shared LinkedIn posts link in `links.linkedinPosts`.

Cropped screenshots of each post are kept in `events/mentee-<name>/1.jpg`:

| Slug | Contributor |
|---|---|
| `mentee-ashwini-s` | Ashwini S |
| `mentee-shraddha-r` | Shraddha R |
| `mentee-jessica-rachel-s` | Jessica Rachel S |
| `mentee-kammineni-gangothri` | Kammineni Gangothri |
| `mentee-dhanyatha-d` | Dhanyatha D |
| `mentee-sherlin-r` | Sherlin R |
| `mentee-elakkiya-esakkiappan` | Elakkiya Esakkiappan |
| `mentee-navya-siyyadula` | Navya Siyyadula |
| `mentee-madhuri-mylu` | Madhuri Mylu |
| `mentee-sujithra-s-v` | Sujithra S V |
| `mentee-hemanth-karal-varmaa-m` | Hemanth Karal Varmaa M |
| `mentee-micheal-anto-jerrish` | Micheal Anto Jerrish |
| `mentee-krishna-kumar-p` | Krishna Kumar P |
| `mentee-doddi-moukthika-reddy` | Doddi Moukthika Reddy |
| `mentee-kevin-james` | Kevin James |

The "Add your voice" form collects a name, a profile, the words and consent, then opens an email addressed to you with everything filled in. **It is not a real social sign-in.** Instagram and WhatsApp offer no login for websites, and LinkedIn and Google logins need a server. If you want true sign-in later, the usual route is Supabase or Firebase authentication, which keeps comments in a database and lets you approve them before they show. Until then you read each note, check the profile, and add approved notes to `voices`.

---

## Type scale and colours

All text sizes come from nine tokens at the top of the `<style>` block in `index.html`: `--fs-label`, `--fs-sm`, `--fs-body`, `--fs-card`, `--fs-h4`, `--fs-h3`, `--fs-h2`, `--fs-stat`, `--fs-display`. Use a token instead of a new number so the page keeps one calm rhythm. Headings are weight 700, titles 600.

Accent colours are `--cyan`, `--lemon` and `--lime`. The sunset background stops are in the `SUN` list in the script at the bottom of `index.html`.

---

## Privacy notes

* The Drudow offer letter and NDA are not in this repository. The site states only the role and start date.
* The CII certificate is published with the date of birth, father's name and enrolment number blanked out.
* The ECWoC contributor ID has its authenticity key blurred.
* LinkedIn screenshots are cropped to the post only. Your browser tabs, inbox and the attached ID photos are not published, and each contributor's headline line is removed.
* **Delete the raw `pics/` folder** from the repository (`git rm -r pics`). Those uncropped screenshots show private tabs and email addresses, and Git keeps history.
* The WhatsApp button uses a `wa.me` link, which contains your phone number. `resume/Sayantani_Banerjee_Resume.pdf` also shows it.

The certificates, papers and IDs still print the wording they were issued with. Re-export or replace those files if you want them to match the site.

---

## Link policy

Only links that were opened and checked, or that you supplied, are used. Two conference domains were deliberately **not** linked: `recycleiitg25.com` (taken over by an unrelated spam site) and `mind2026.uz` (could not be verified). Before adding any conference or journal link, open it and check what it shows today.

---

## Version history

| Version | What changed |
|---|---|
| **V12** | Full redesign, delivered as one self-contained `index.html`: liquid glass, name opening and cursor photo trail, sunset and pour scroll, follow text, star and wand cursor, long-hover bars, journey path with year sticky notes, two-column achievements, horizontal card stack for contributors, eyes and solar-system contact, resume in the navigation bar. Content merged so each fact appears once. Co-curricular, Start-up work, Contact form, speaking video and the old timeline removed |
| V11 | Strategy Consulting Intern role at Energy Alternatives India |
| V10 | One type scale, feedback screenshots wall |
| V9 and earlier | Mentorship section, college shown as Anna University, six written papers, certificates and verified links |

© 2026 Sayantani Banerjee. All rights reserved.
