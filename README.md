# ray-sublime extensions

The index of extensions for [ray-sublime](https://github.com/ray-language/ray-sublime):
one file per extension in `extensions/`, and `index.json` — all of them put
together — which is what the editor reads (its `extensions_index` setting;
this repo's by default).

## Publishing an extension

1. Build a zip of your extension: `extension.json` at the top of the zip, or
   inside one folder. A service or server you ship as a binary goes in one zip
   per platform (`macos-aarch64`, `macos-x86_64`, `linux-x86_64`,
   `linux-aarch64`, `windows-x86_64`, `windows-aarch64` — the
   `platform()-arch()` key raylang's `std/update` uses); one with no binaries
   is a single `any` zip.
2. Put the zips somewhere they are served over **https** and will not change
   (a GitHub release of your own repo is the usual place).
3. Add or change `extensions/<id>.json` (see below) and run
   `python3 tools/build_index.py` to regenerate `index.json`.
4. Open a pull request. The check downloads every zip it names and refuses the
   entry unless each one is exactly the size and sha256 it says, holds an
   `extension.json` with that id and version, and asks for exactly the
   permissions the entry shows.

```json
{
  "id": "acme.jira",
  "name": "Jira",
  "description": "Issues, from the editor and for the agent.",
  "publisher": "acme",
  "homepage": "https://github.com/acme/ray-jira",
  "versions": [
    {
      "version": "0.3.1",
      "engines": "^0.1.0",
      "date": "2026-09-20",
      "permissions": ["network:acme.atlassian.net", "process"],
      "artifacts": {
        "macos-aarch64": { "url": "https://…/jira-0.3.1-macos-aarch64.zip", "sha256": "…", "size": 812345 },
        "linux-x86_64": { "url": "https://…/jira-0.3.1-linux-x86_64.zip", "sha256": "…", "size": 790112 }
      }
    }
  ]
}
```

Every entry names its **categories**, one or more of: `languages`, `linters`,
`formatters`, `agent`, `git`, `themes`, `snippets`, `tools` — what the editor
filters by:

```json
  "categories": ["linters", "agent"],
```

An entry may also show itself:

```json
  "icon": { "url": "https://…/icon.png", "sha256": "…", "size": 18544 },
  "screenshots": [
    { "url": "https://…/marked.png", "sha256": "…", "size": 37554, "caption": "The TODOs, marked in the file" }
  ],
  "readme": { "url": "https://…/README.md", "sha256": "…", "size": 1200 }
```

PNG, JPEG or WebP only — never SVG, which can run script — told by the file's
first bytes; an icon or a README up to 256 KB, a screenshot up to 1 MB, at
most five. The editor fetches them itself, checks each against its sha256, and
never lets a README's own images be fetched: looking at an extension does not
tell anyone who is looking.

Keep old versions in the list: an editor that cannot run the newest one
installs the newest it can.

## What the editor does with it

It shows, for each extension, the newest version it can run on that machine,
and before downloading anything it shows what the extension asks for. What it
downloads is checked against this index — size, sha256, id, version,
permissions — before anything is unpacked. Nothing is updated without the
reader taking the update.

## What people make of it

Once a day, `tools/stats.py` counts for every extension its downloads (of the
zips its versions name, when they are GitHub release assets), the stars of its
homepage's repository, and the 👍 and 👎 on its discussion here — one per
extension, in *Show and tell*, titled with its id, opened by the same job when
it is missing. It writes them to `stats.json`, apart from the entries: those
are reviewed in pull requests, these change every day. The editor sorts by them
and shows them; voting is reacting to the discussion.

## Checking locally

    python3 tools/validate.py          # every entry, downloading every zip
    python3 tools/build_index.py --check
