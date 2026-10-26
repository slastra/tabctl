# Usage details

Multiple browser profiles and the favicon field in JSON output. The [README](../README.md#usage) has the basic commands.

## Multiple browser profiles

Each browser profile with the extension enabled connects independently, so all
of their tabs appear together. The first profile to connect uses the plain
browser name. Each additional profile takes a numbered suffix.

```bash
$ tabctl list
chrome.1.234    Inbox (Work Gmail)
chrome2.5.678   Reddit

tabctl list --browser chrome     # every Chrome profile
tabctl list --browser chrome2    # just the second one
```

The suffix follows connection order, so it can change when you restart a
browser. Do not hardcode a profile suffix in a script. List the tabs and act
on the result instead.

## Favicons

`--format json` includes `favIconUrl`. This is the icon the browser already
resolved for the tab. A consumer therefore does not need to guess one from the
domain or call a third-party icon service.

```json
{
  "id": "firefox.1.2",
  "title": "GitHub",
  "url": "https://github.com",
  "favIconUrl": "https://github.com/favicon.ico"
}
```

The value is an empty string when the tab has no icon, on browser-internal
pages, and when the extension is older than 2.2.0. It is usually an `http(s)`
URL. A page that declares an inline favicon reports a `data:` URI instead, so
handle both. The `tsv` and `simple` formats are positional and unchanged.
