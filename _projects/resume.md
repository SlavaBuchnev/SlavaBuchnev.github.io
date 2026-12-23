---
title: Resume Platform
date: 2026-12-23
technologies: [Typst, Python, GitHub Actions, GitHub Pages, YAML]
repo: https://github.com/SlavaBuchnev/Resume
layout: page
description: |
    A platform for creating and automatically publishing PDF resumes on Typst.
    It separates content from design: each person's data lives in a single YAML file,
    while Typst templates handle only the layout. The same content can be compiled
    into multiple templates and languages.
---

## What it does

The platform turns YAML files with personal data into ready-to-publish PDF resumes and a showcase website:

- **Content and layout are decoupled.** A user writes one `users/<name>.yaml` file with sections for each language (`ru`, `en`, ...) and named blocks (`experience`, `projects`, `education`, `skills`, `text`, etc.). Which blocks go into which columns (`left` / `center` / `right`) is chosen per template.
- **Typst templates without external dependencies.** Typst files handle schema validation (`schema.typ`), template routing (`router.typ`) and rendering (`template.typ`). The build script `build.py` uses only Python 3's standard library.
- **Multiple templates and languages from one source.** One YAML file can be compiled into several visual templates (for example `google-classic` or `harvard`) and several languages without duplicating data.
- **Showcase website.** Along with the PDFs, the build generates a static site (`web/`) and `resumes.json` listing the published resumes.

## CI/CD and contribution workflow

- **Pull request → validation.** When someone adds a new YAML resume, GitHub Actions runs validation (`validate.yml`): the Typst schema checks the data structure, template assignments and rejects incomplete placeholder text, so broken resumes never get published.
- **Push to `main` → deploy.** `deploy.yml` builds all PDFs and the site and publishes them to GitHub Pages.

The project is open for contributions: anyone can add their own resume by opening a PR with a YAML file.

## Links

- **Repository:** [github.com/SlavaBuchnev/Resume](https://github.com/SlavaBuchnev/Resume)
- **Live site:** [slavabuchnev.github.io/Resume](https://slavabuchnev.github.io/Resume/)
- **My resume (PDF):** [resume_google-classic_ru.pdf](https://slavabuchnev.github.io/Resume/v.s.buchnev/resume_google-classic_ru.pdf)
