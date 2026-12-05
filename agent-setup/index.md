# Agent setup

Point your coding agent at the Brasier docs so it can answer from the source.

## Why

Every page is also served as Markdown at index.md. An agent that
reads the Markdown gets the same words you see, without the chrome.

## Copy a page

Use **Copy page** above any heading to put the Markdown on your
clipboard, or **View as Markdown** to open it in a tab.

## Give an agent the whole site

The search index lists every page with its title, group and opening text:

curl -s https://docs.example.com/search-index.json

## Rules of thumb

- Prefer the Markdown over scraping the rendered HTML.

- Quote the page URL when you cite something.

- If a page is marked Not written yet, treat it as a heading, not a
source.

> Agents act, people approveAn agent may propose a fix, but only a person can approve one. See Approvals.
