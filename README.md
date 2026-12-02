# Sowpnil Roy — Research Portfolio

**Live site → [sowpnil-roy.github.io/portfolio](https://sowpnil-roy.github.io/portfolio/)**

Personal research portfolio of **Sowpnil Roy**, an AI & machine learning researcher and Computer Science Engineer from Dhaka, Bangladesh (B.Sc. in CSE, Ahsanullah University of Science and Technology).

My research asks one question: *how far can careful models go when data, sensors or hardware are limited?*

[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-Sowpnil%20Roy-4285F4?logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=TS1I8cgAAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0008--4547--5639-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0008-4547-5639)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sowpnil--roy-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sowpnil--roy/)
[![GitHub](https://img.shields.io/badge/GitHub-Sowpnil--Roy-181717?logo=github&logoColor=white)](https://github.com/Sowpnil-Roy)
[![Email](https://img.shields.io/badge/Email-sowpnil.cse%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:sowpnil.cse@gmail.com)

---

## What's on the site

| § | Section | What it shows |
|---|---------|---------------|
| 1 | **Research map** | An interactive diagram linking methods → problems → published papers |
| 2 | **Publications** | Peer-reviewed IEEE papers with summaries and ready-to-copy citations (IEEE, APA, BibTeX) |
| 3 | **Journey** | Timeline of research, education, work, leadership and awards, with filters |
| 4 | **Projects** | Live products and past builds, each linked to its site or code |
| 5 | **Methods & skills** | Research methods, ML tools, languages, frameworks and design skills |
| 6 | **About** | A short personal note |
| 7 | **Contact** | Email and profile links |

Light/dark mode ("Night"), a downloadable CV, and a responsive layout for phones are built in.

## Publications

| Year | Paper | Venue | Role |
|------|-------|-------|------|
| 2026 | Physics-Guided Band Configuration and Lightweight Machine Learning for Multispectral Crop Disease Detection: A Radiative-Transfer Simulation Benchmark | ICCIT 2026, IEEE (accepted) | First author |
| 2026 | Neural Network Approach in Gene–Disease Association Mining | IEEE QPAIN 2026 | First author |
| 2025 | Efficient Exercise Monitoring with Reduced Sensor Usage: A Machine Learning Approach | IEEE QPAIN 2025 | First author |
| 2025 | Smart Agriculture Systems: A Machine Learning and IoT Approach to Sustainable Farming | IEEE ECCE 2025 | Co-author |

**In preparation:** *InterruptLLM* (preemptive scheduling for low-latency multi-tenant LLM inference) and *Bangla fake news detection with transformer models (BERT)*.

Full list and citation counts: [Google Scholar](https://scholar.google.com/citations?user=TS1I8cgAAAAJ).

## Live projects

- **[Road To Scholar](https://roadtoscholar.com/en)** — find funded Masters & PhD supervisors: universities, funding and professors country by country, with a source for every fact. English & Bangla.
- **[CrackView](https://crackview.com/)** — real-time AI interview assistant with live transcription, Bangla/Banglish answers and an ATS-friendly resume builder.

More builds (3D, Android, web, Arduino, games) are in the **Projects** section of the site and on my [GitHub](https://github.com/Sowpnil-Roy?tab=repositories).

## Repository layout

```
portfolio/
├── index.html                    # the whole site, as one self-contained file
├── sitemap.xml                   # sitemap submitted to Google Search Console
├── google20cae862d4e96ecf.html   # Search Console ownership file. Do not delete
├── assets/
│   ├── sowpnil-roy.jpg           # profile photo used for search & social previews
│   ├── profile.jpg               # same photo, original filename
│   ├── Sowpnil_Roy_CV.pdf        # CV linked from the site
│   └── favicon-32.png, favicon-192.png, apple-touch-icon.png
└── .github/workflows/static.yml  # deploys to GitHub Pages on every push to main
```

### How `index.html` works

`index.html` is a **bundled single file**. Its fonts, images and scripts are embedded inside it, so the page works offline and with no build step. When it loads:

1. A small loader script unpacks the embedded assets.
2. It swaps the page for the real site, which is stored as a JSON string in `<script type="__bundler/template">`.

The content (publications, journey items, projects, skills) lives in that template, in arrays such as `const pubs = [...]` and `const projects = [...]`. To edit text, change it inside the template string and keep the JSON escaping valid. Editing it by hand is easy to break, so a small script is safer than a text editor.

## Search engine setup

The site is set up so Google can find it when someone searches **"Sowpnil Roy"**:

- **Two copies of the SEO tags.** The title, meta description, canonical URL, Open Graph and Twitter tags are in both the raw HTML and the bundled template. Crawlers see them before *and* after JavaScript runs.
- **Structured data (JSON-LD).** A `schema.org` graph describes a `ProfilePage`, a `Person` (Sowpnil Roy) and an `Organization` (Road To Scholar, with Sowpnil Roy as founder).
  - The `Person` links to Google Scholar, ORCID, LinkedIn and GitHub through `sameAs`.
  - It lists *Swapnil Roy* as an `alternateName`, because Google often autocorrects "Sowpnil" to "Swapnil".
- **Plain-HTML summary.** A short summary (name, publications, projects, profile links) sits in the raw HTML for crawlers that don't run JavaScript. It is replaced by the full site as soon as the page loads.
- **Search Console.** `sitemap.xml` is submitted in Google Search Console, and the site is verified there with `google20cae862d4e96ecf.html`.

After changing the content, update `<lastmod>` in `sitemap.xml`. Then use **URL Inspection → Request indexing** in Search Console.

## Deployment

Every push to `main` triggers the **Deploy static content to Pages** workflow. It publishes the repository root to GitHub Pages. The site is usually live about a minute after the workflow finishes.

To preview locally:

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```

---

© Sowpnil Roy · [sowpnil-roy.github.io/portfolio](https://sowpnil-roy.github.io/portfolio/)
