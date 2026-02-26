# AGENTS.md

## Cursor Cloud specific instructions

This repository is a **documentation-only "Awesome List"** of open-source data engineering tools. The sole content file is `README.adoc` (AsciiDoc format). There is no application code, no tests, no build system, and no services to run.

### Development workflow

- Edit `README.adoc` following the style and alphabetical ordering described in `CONTRIBUTING.md`.
- Preview changes by rendering to HTML: `asciidoctor README.adoc -o /tmp/README.html` (then open `/tmp/README.html` in a browser).
- `asciidoctor` is installed via the system package manager (`apt`) as a dev dependency.

### No lint/test/build commands

There are no linters, automated tests, or build pipelines configured in this repository. Validation is manual: render the AsciiDoc and visually confirm formatting and links.
