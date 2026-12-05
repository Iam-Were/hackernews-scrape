# hackernews-scrape CLI

A Node.js command-line tool that scrapes [Hacker News](https://news.ycombinator.com/) and prints the top stories as ranked JSON (2020).

![Node.js](https://img.shields.io/badge/Node.js-CLI-339933) ![cheerio](https://img.shields.io/badge/parse-cheerio-e88c1f) ![commander](https://img.shields.io/badge/flags-commander-555)

## How it works

```mermaid
flowchart LR
  F["hackernews -p 40"] --> P["Pages needed<br/>ceil(40 / 30) = 2"]
  P --> G[Fetch pages 1..n<br/>in parallel]
  G --> J[Join the HTML]
  J --> C[cheerio extracts<br/>title, uri, author, points, comments, rank]
  C --> V[Validate each field]
  V --> O[(Ranked JSON)]
```

Each Hacker News page holds 30 stories, so the tool works out how many pages it needs, fetches them together with `Promise.all`, and keeps only stories up to the rank you asked for.

## Output

```json
[
  {
    "title": "Story title",
    "uri": "https://example.com/article",
    "author": "someone",
    "points": 123,
    "comments": 45,
    "rank": 1
  }
]
```

| Field | Check |
| --- | --- |
| `title`, `author` | Non-empty, cut to 256 characters |
| `uri` | Must match a URI pattern |
| `points`, `comments` | Whole numbers, never below zero |
| `rank` | Parsed as a number |

## Install

```bash
cd hackernews-scrape/tl_project
npm run install-hackernews
```

This links the command globally, so `hackernews` works from any folder. You need [Node.js and npm](https://nodejs.org/en/download/).

## Use

| Command | Does |
| --- | --- |
| `hackernews` | Top 30 stories |
| `hackernews -p 40` or `hackernews --posts 40` | Top 40 stories (1 to 100) |
| `hackernews --help` | Show the options |

## Libraries

- **cheerio** for selecting HTML elements
- **node-fetch** for the requests
- **commander** for the command and its flags
