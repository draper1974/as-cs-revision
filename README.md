# Computer Science Revision Hub – Cambridge International AS Level (9618)

One self-contained HTML revision resource per chapter. The hub page (`index.html`) links to every resource; each resource lives in its own folder as `index.html`.

Live site: https://draper1974.github.io/as-cs-revision/ · All courses: https://draper1974.github.io/

| Folder | Resource | Chapter | Paper |
|---|---|---|---|
| `ch1-deep-space-relay/` | Deep Space Relay | 1 Information Representation | 1 |
| `ch2-skyport/` | Skyport | 2 Communication | 1 |
| `ch3-automaton-workshop/` | The Automaton Workshop | 3 Hardware | 1 |
| `ch4-deep-dive-command/` | Deep Dive Command | 4 Processor Fundamentals | 1 |
| `ch5-grand-hotel/` | The Grand Hotel | 5 System Software | 1 |
| `ch6-museum-after-dark/` | Museum After Dark | 6 Security, Privacy and Data Integrity | 1 |
| `ch7-tech-tribunal/` | The Tech Tribunal | 7 Ethics and Ownership | 1 |
| `ch8-dig-site/` | The Dig Site | 8 Databases | 1 |
| `ch9-clockwork-workshop/` | Clockwork Workshop | 9 Algorithm Design and Problem-solving | 2 |
| `ch10-night-market/` | The Night Market | 10 Data Types and Structures – Data Types and Arrays (Part 1) | 2 |
| `ch10-railway-depot/` | The Railway Depot | 10 Data Types and Structures – Files and ADTs (Part 2) | 2 |
| `ch11-shipyard/` | The Shipyard | 11 Programming | 2 |
| `ch12-theme-park/` | The Theme Park | 12 Software Development | 2 |

## Adding a new resource
1. Create a new lowercase folder, e.g. `ch13-new-resource/`.
2. Put the resource file in it and rename it to `index.html`.
3. Add a card for it in the root `index.html`.

Folder names are case-sensitive on GitHub Pages, so keep them lowercase.

## Course bar and saved progress

Every resource's `index.html` has three small additions. Keep them if a file is ever replaced, or add them again:

- a `<nav id="cshub-bar">` straight after `<body>` – "All chapters", "Reset progress" and "Next" links, with its `<style id="cshub-style">` in the `<head>` (plus the tab icon and link-preview `<meta>` tags);
- a `<script>window.CSHUB=…</script>` straight after the bar, naming the course, folder and save key;
- a `<script id="cshub-progress">` just before `</body>` that reads the resource's own saved best scores and writes a short summary to `localStorage['cshub-progress']`, which the hub pages and https://draper1974.github.io/ read to show progress bars.

`404.html` is the "page not found" page.
