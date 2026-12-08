# WP Migration Extractor

[日本語](README.md)

> README.md (Japanese) is the original; this file is its translation with the same section structure.

Enter a WordPress site URL to retrieve its **posts, pages, and media** from the public REST API and download them as lists (CSV) and full-content data (JSON). It runs entirely in your browser — no installation, no server.

It is meant for situations where you have taken on a migration or content audit without admin access, and need to collect everything that is publicly available.

![The screen after retrieval](docs/artifacts/screenshot-result-en.png)

## Features

- **List CSVs** for posts, pages, and media
  - Title, URL, published and modified dates, slug, category and tag names (posts), parent page (pages), file URL, MIME type, width, height, and file size (media), and more
  - UTF-8 with BOM, so Excel opens them without garbled characters
- With **Full content**, a **JSON** file per post type in addition to the CSVs. It contains the fields the REST API returns as they are (except the API navigation links `_links`), including the post content (HTML)
- Progress display (items retrieved / total, pages) and a Cancel button (whatever was retrieved before canceling is still saved)
- Files that are not complete (canceled, failed pages, or stopped early) have `_partial` in their names. In an incomplete CSV, categories/tags whose names could not be retrieved are output as IDs
- Japanese and English UI. The language follows your browser's preferred languages (Japanese if any of them is Japanese) and can be switched with the button at the top right (or with `?lang=ja` / `?lang=en`)
- Summary: retrieved count checked against the total reported by the site (`X-WP-Total`), failed pages, and approximate file sizes

File names are `<host and path>_<type>.<extension>`, for example `wordpress.org-news_posts.csv`, `wordpress.org-news_posts.json`, `wordpress.org-news_pages.csv`, `wordpress.org-news_media.csv`.

## How to use

Open it in one of two ways:

1. **On GitHub Pages**: <https://togashikensuke.github.io/wp-migration-extractor/>
2. **Download and open locally**: download this repository as a ZIP (Code → Download ZIP), extract it, and double-click `index.html`

Then:

1. Enter the URL of the target site's home page (e.g. `https://wordpress.org/news/`)
2. Choose what to retrieve (posts, pages, media) and the output (list only / full content)
3. Click "Start", then save the files when it finishes
   - "Download" / "Download all": saves to your browser's download folder
   - "Save all to a folder" (Chrome / Edge only): pick a folder once and every file is written there. If files with the same names exist, you are asked before they are overwritten

We recommend checking the counts with "List only" first, then retrieving again with "Full content" if needed. Full content can reach tens of MB for sites with thousands of posts. All retrieved data is held in browser memory, so retrieving full content from a site with tens of thousands of posts may make the browser run out of memory.

## Limitations

- **Only publicly available content can be retrieved.** Drafts, private posts, settings, users, and plugin data cannot be retrieved.
- **It does not work on sites that block the REST API**, including sites where a security plugin or CDN blocks the REST API or strips the headers (CORS) browsers need to read it.
- **Post content is the HTML the site renders for display.** Shortcodes are already expanded, block editor delimiters are not included, and elements injected by plugins may be mixed in. The original (raw) editor data is only available when logged in.
- Custom post types and custom taxonomies are out of scope.
- Media is listed with its metadata (JSON) only; image and other files themselves are not downloaded.
- When opened from GitHub Pages (https), `http://` sites cannot be read because of browser security. In that case, open the downloaded `index.html` directly.
- In the CSVs, values starting with characters such as `=` `+` `-` `@` get a leading `'` so that Excel does not execute them as formulas. The unmodified values are in the full-content JSON.
- Rights to the retrieved content belong to each site's rights holder. Use this tool only with the rights holder's consent, such as on sites you manage or have been asked to migrate or audit.

## Nothing is sent elsewhere

Retrieved data stays in your browser. The only traffic is read requests from this page to the target WordPress site's REST API; nothing is sent to any other server. There is no analytics or advertising.

- A Content-Security-Policy in the page forbids loading external scripts and resources
- Requests to the target site carry no cookies or other credentials (even if you are logged in to it, only public data is read)
- To avoid loading the target server, requests are sent one at a time with a pause in between. Pages that fail because they are heavy are retried in smaller chunks, and retrieval stops after repeated failures

## Troubleshooting

When something fails, the screen lists the possible causes. Because of how browsers work, the cause cannot always be pinned down. The main messages are below (the source of truth for the wording is `MESSAGES` in `index.html`).

| Message | Main causes |
| --- | --- |
| Could not read a response from the site (network error or CORS) | Not WordPress / REST API disabled / a CDN or plugin strips CORS headers / a typo in the URL or the site is down. Browsers cannot tell these apart |
| No WordPress REST API was found | The site is not WordPress, or the URL does not point to its home page |
| The REST API could not be reached (404) | The REST API is disabled |
| Access to the REST API was denied (401 / 403) | A security plugin blocks the REST API for visitors who are not logged in, or a WAF / bot protection rejected the requests |
| An http site cannot be read from an https page | An http site was entered in the GitHub Pages version. Opening `index.html` directly works |

The retrieved count may be lower than the "Total (X-WP-Total)". The total can include items that the public API does not return, such as media attached to private posts. Failed pages and early stops are shown in the Notes column.

## For developers

- Everything (HTML / CSS / JS) is in the single file `index.html`. No dependencies, no build step. JS is not split into modules so that the page works when opened directly from disk (`file://`).
- There is a table of contents at the top of the script. Post types and CSV columns are defined in `POST_TYPES`, UI text (Japanese and English) in `MESSAGES`, and error handling (whether to retry, etc.) in `ERROR_KINDS`.
- The source of truth for the on-screen notice is `notice.items` in `MESSAGES`. The "Limitations" section of this README supplements it.
- Open `index.html?selftest` to run the built-in self-tests for the parts that do not need the network.
- The specification is in [docs/SPEC.md](docs/SPEC.md) and the test results are in [docs/RESULT.md](docs/RESULT.md) (both in Japanese).

## Screenshots

| Results (English UI) | Error example (Japanese UI) |
| --- | --- |
| ![Results](docs/artifacts/screenshot-result-en.png) | ![Error](docs/artifacts/screenshot-error.png) |

## License

[MIT License](LICENSE)
