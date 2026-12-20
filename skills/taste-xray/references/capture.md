# Getting the screens onto Hosai

Reviewers judge what they see, so upload the real screens, not a summary.

## From the codebase (best)

1. Pick 5–15 screens: the most used routes first, then any the user named. Include one screen per distinct layout.
2. Call `start_upload` and follow its guide: build the screens with the team's real components and styles, and stand-in data that looks real (names, amounts, dates). Never upload secrets or production data.
3. One state per screen, opened by a hash (`#screen=billing`) or, for a multi-page build, a page path. Give the elements you will point at stable `id`s.
4. `publish` with the `upload_id`, a title `Taste X-ray: <product>`, and `states` naming each screen.

## From a prototype already on Hosai

Use `get_prototype` and `get_files` to read it. Don't upload it again: add the suggestions to its latest version with `prototype_id`.

## From a live website

Only with a browser tool. For each page: load it, wait for it to settle, save the rendered HTML with its CSS, fonts and images as a static site (rewrite asset URLs to relative paths), then upload the folder with `start_upload` and publish it with one state per page. Leave out pages behind a sign-in unless the user is signed in and asks for them. Before uploading, go through each saved page: remove secrets (API keys, tokens, session ids in URLs or scripts) and replace real customer or personal data (names, emails, amounts, addresses) with stand-in data that looks real, as you would for the codebase. If a page can't be cleaned, leave it out and say so. Without a browser tool, ask for the codebase instead.

## One HTML file

For a small product with a handful of screens, one self-contained HTML file with each screen behind a hash (`#screen=settings`) is fine: `publish` it with `html` and `states`.
