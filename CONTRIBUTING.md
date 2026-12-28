# Contributing

## What gets in

A source belongs here if it does at least one of these:

- Defines, standardizes or changes how people understand the pattern.
- Reports first-hand experience, including failure.
- Teaches something that no listed source covers.

Summaries of sources already listed do not qualify. Vendor content is welcome when it is useful, and the entry must say who the vendor is.

## Adding an entry

Edit `README.md` and add one row to the table of the right period, in chronological order:

```markdown
| 🟡&nbsp;2021 | **[Title](https://example.com)**<br>Author, Publisher · video | What the reader gets from it. |
```

New entries go under "More from this period". The visible table is for the few sources that someone short on time should read, so propose moving an entry there in the pull request.

1. **Period:** use the original publication date, not the date of an update or repost.
2. **Level:** 🟢 needs no prior knowledge of the pattern; 🟡 assumes you are building one; 🔴 assumes you run several, or covers specialized topics such as OAuth.
3. **Format and language:** after the author, name the format if it is not an article, and the language if it is not English.
4. Open the link and read it before adding it. Link to the original, not a copy.

Maintained documentation with no fixed date goes in "Living references". Start a new period only when the way people use the pattern has changed.

## Dead links

A [workflow](.github/workflows/links.yml) checks every link on each pull request and every Monday. When the weekly check fails, it opens an issue or updates the existing one.

Replace a dead link with the new address, or with a [Wayback Machine](https://web.archive.org/) snapshot marked "archived" after the author. Remove the entry only if neither exists.

Some sites block automated requests with status 403. The check accepts that status, so those links need an occasional look by a person.

To run the check locally, install [lychee](https://github.com/lycheeverse/lychee) and run:

```sh
lychee --include-fragments .
```

## License

Contributions are released under [CC0 1.0](LICENSE).
