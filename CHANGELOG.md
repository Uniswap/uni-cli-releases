# Changelog

What changed in each `uni` release, newest first. Each release's page carries the same notes beside its downloads. `uni upgrade` installs the newest release.

## v0.3.0 (2026-12-11)

### Breaking changes

- `uni` now sends anonymous usage events by default instead of waiting for an answer\: the first tracked command prints a one\-time notice on stderr and sends nothing\, and later runs send\. To keep nothing sent\, run `uni analytics off`\, or set `UNI_ANALYTICS=off` or `DO_NOT_TRACK=1`\; an install that already answered no stays off\, and nothing is ever sent when `CI` is set\.
- `uni` no longer asks the usage\-data question at a terminal and no longer reads stdin at all\; the line that repeated on stderr every run until the question was answered is replaced by the notice shown once\.
- `uni analytics on|off|status` no longer reports `consent: unanswered`\, and `source` is now always present\, with the new values `default`\, `notice` and `unreadable`\.

### Improvements

- Usage analytics stay off\, rather than falling back to the default\, when `~/.uniswap/analytics.json` cannot be read\, and `uni analytics status` explains that and tells you to run `uni analytics on` or `off` to rewrite the file\.
- Requests `uni` makes for quotes and swaps now identify the tool\, its version\, operating system and architecture in the `User-Agent` header\, whether usage analytics are on or off\.
- Each release now also appears in a changelog that lists every release newest first\, beside the downloads\.
