# RaceLaw Auditor

**Discipline:** Software Engineering

A client-side legislative search tool that cross-references the viral list of "145 race-based laws" in South Africa against official legal records. It exists so anyone can quickly check whether a cited statute is actually in force, was repealed decades ago, or is a constitutional redress measure under Section 9(2) of the Constitution.

Live demo: https://bongamanzini.github.io/racelaw-auditor/

## What it does

- Searches cited South African statutes by title and filters them by decade from 1910 to 2026.
- Tags each entry with its legal status: **Active**, **Repealed**, or **Constitutional Redress**.
- Links directly to original South African Government Gazette notices.
- Summarizes statutory entries in plain language, running entirely in the browser with no backend delay.

## Data sources

- **South African Government Gazette** — official state notices and statutory publications.
- **SAFLII (Southern African Legal Information Institute)** — public database of South African statutes and court rulings.
- **South African Law Reform Commission (SALRC)** — official repeal lists from Project 25.

## Stack

- HTML5 and Vanilla JavaScript
- Tailwind CSS
- In-browser search and filtering

## Running locally

No build step or dependencies are required; the app runs directly from `index.html`.

```bash
git clone https://github.com/BongaManzini/racelaw-auditor.git
cd racelaw-auditor
```

Open `index.html` in a browser, or serve it with a static HTTP server such as:

```bash
python3 -m http.server 8000
```
