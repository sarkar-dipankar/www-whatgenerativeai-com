# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Buyer decision layer: "Start here", "Work with us" offer pages, an evidence page and a project intake form.
- In-browser decision tools: workflow scorecard, workflow economics calculator and project brief builder.
- 14 English decision and workflow guides and three flagship pages; 12 thin pages expanded.
- Mega menu with inline vector graphics.
- Contact page with a Turnstile-protected form.
- `aeo.config.json` for answer-engine optimisation.

### Changed

- The site was migrated from Hugo to Astro and Tailwind CSS, and now includes the Agentic AI Playbook alongside the GenAI Playbook, in 10 languages, with downloadable PDFs.
- Deployment is done only through dnscap.

### Fixed

- Tailwind responsive styles were stripped by the CSS minifier, and Pagefind search never initialised.
- hreflang alternates are emitted only for languages that exist.
- Titles and structured data on translated pages.

[Unreleased]: https://github.com/sarkar-dipankar/www-whatgenerativeai-com/commits/main
