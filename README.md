# WP CLI command generator

A single-page tool for building `wp portal_tracking` export commands for the RSK Biocensus portal (Formidable forms, views, actions, styles, pages, code snippets, Perfmatters, plugins and theme).

Open `index.html` in a browser. No build step and no dependencies.

## How to use

1. **Connect first:** copy the SSH and site folder commands for Dev2 or the live Portal.
2. **Choose what to export:** pick your initials, what to export, and filter by ID or name. Add a Git commit message and a note for the export log.
3. **Command to paste in the terminal:** the command updates as you type. Copy it when it says *Ready to copy* and run it from the site's `public_html` folder.

Tick **Preview only (dry run)** to add `--dry-run`. In exporter v4.1.0, dry run does not cover styles, pages, snippets or plugins, so those files are still written. The page warns you about this.

## Editing the options

All options are in the `Settings` block at the top of the script in `index.html`: `INITIALS`, `WHAT`, `BY`, `REL` and `CONN` (the SSH commands).

## Matches

RSK Biocensus Portal CLI Exporter **v4.1.0** (`portal_tracking` and `portal_tracking_theme`).

## Security

Never commit passwords, SSH keys (`*.key`, `*.pk`) or `.env` files to this repo.
