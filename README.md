# Task Date Links

Adds a real daily note link to a task when you complete it, so backlinks show what you finished each day.

Tasks writes plain text, such as `✅ 2026-10-10`. This plugin adds the link.

<img src="https://raw.githubusercontent.com/theluckystrike/task-date-links/HEAD/docs/task-date-links.gif" alt="Complete a task with the Tasks plugin and a link to today appears, then the back-fill of old done tasks" width="720">

## Quick start

```markdown
- [x] Send the invoice ✅ 2026-10-10
```

For old dates, run "Link the done dates in the current note", or select lines and run "Link the done dates in the selection". Select "Link the dates" to apply it.

## Features

### A link when you complete a task

When the Tasks plugin writes a done date, Task Date Links adds a link to that day before the Tasks fields:

```markdown
- [x] Send the invoice to Ana [[2026-10-10]] ✅ 2026-10-10 ^invoice
```

The link goes before the fields because Tasks reads fields from the end. Dates, priority, recurrence and block ids stay readable by Tasks.

Code blocks, also in callouts and lists, and front matter are skipped.

<img src="https://raw.githubusercontent.com/theluckystrike/task-date-links/HEAD/docs/done-link.png" alt="The task Send the invoice to Ana is checked and shows a link to 2026-10-10 before its done date" width="720">

Only the finished copy of a recurring task gets a link. Uncheck removes links added on completion in the same session. After a setting change, note rename or back-fill, those links stay. Links you typed and back-filled links stay.

### The daily note shows what you finished

The daily note’s Backlinks pane shows completed tasks with their whole lines. Graph view shows the same links.

<img src="https://raw.githubusercontent.com/theluckystrike/task-date-links/HEAD/docs/backlinks.png" alt="The daily note 2026-10-10 with the Backlinks pane that lists the completed task" width="720">

### Back-fill with a preview and one undo

For old dates, run "Link the done dates in the current note", or select lines and run "Link the done dates in the selection".

The preview shows up to 40 changed lines and counts the rest. Select "Link the dates" to apply it. "Undo the last back-fill" restores the lines, except those you edited since.

<img src="https://raw.githubusercontent.com/theluckystrike/task-date-links/HEAD/docs/back-fill-preview.png" alt="The preview window of a back-fill with four lines and the new links marked" width="720">

Each Free or Pro back-fill accepts at most 5,000 notes and 20,000 changed lines total. Larger plans are refused before writes. Use smaller selections or Pro folder rules. Apply checks the full plan again; notes changed afterward are skipped for another preview.

Undo keeps conflicts, missing notes and I/O failures across reload. Restore missing notes or exact linked lines, then retry. Finish recovery before another back-fill replaces it. Overlaps show busy notices. Re-enable retries failed recovery saves after pending writes. Failed enables report errors; enable again when storage recovers. Operations are not atomic.

<img src="https://raw.githubusercontent.com/theluckystrike/task-date-links/HEAD/docs/back-fill-done.png" alt="The note after the back-fill with the notice that explains the undo command" width="720">

### Your date format and link text

The core Daily notes format is the default. Override it with a moment format, such as `DD-MM-YYYY`. Formats with unsafe characters (`#`, `|`) fall back to `YYYY-MM-DD`. Link text format `MMM D` gives `[[2026-10-10|Oct 10]]`.

<img src="https://raw.githubusercontent.com/theluckystrike/task-date-links/HEAD/docs/settings.png" alt="The settings tab with link on completion, the daily note format and the link text format" width="720">

### Daily notes in a folder

The plugin uses the core Daily notes folder. For `Journal/Daily`, it writes `[[Journal/Daily/2026-10-10|2026-10-10]]`. The date text links to that folder, even with duplicate note names.

Set "Daily note folder" to override the core folder. The date format gives the path inside it.

Completion and back-fill use this folder. A line that links the date with or without the folder gets no second link. Settings reject unsafe folders and `.` or `..` segments. Unsafe saved folders fall back to date links without a folder.

<img src="https://raw.githubusercontent.com/theluckystrike/task-date-links/HEAD/docs/daily-folder.png" alt="The back-fill preview shows date links to Journal/Daily with the date as link text" width="720">

### More dates and week and month notes (Pro)

Turn on the start, scheduled, due or created date, and a completed task gets a link for each one. Turn on the weekly or monthly note, and each linked date also links its week or month, such as `[[2026-W41]]` and `[[2026-10]]`. Folder rules let you use the plugin in some folders only, or skip a folder such as `Archive`.

<img src="https://raw.githubusercontent.com/theluckystrike/task-date-links/HEAD/docs/pro-settings.png" alt="The Pro settings for the created date, the weekly and monthly notes and the folder rules" width="720">

### Back-fill the whole vault (Pro)

"Link the done dates in the whole vault" back-fills the whole vault after a preview.

<img src="https://raw.githubusercontent.com/theluckystrike/task-date-links/HEAD/docs/vault-preview.png" alt="The preview window of a whole vault back-fill, with nine tasks in three notes" width="720">

## Install

Open Settings, then Community plugins, then Browse, and search for "Task Date Links". Select Install, then Enable.

To install by hand, download `main.js`, `manifest.json` and `styles.css` from the latest release. Put them in `<vault>/.obsidian/plugins/task-date-links/`. Reload the community plugins, then turn on Task Date Links.

## Usage

Complete a task with "Toggle task done" in Tasks. The link appears after Obsidian saves the done date.

Only today’s or yesterday’s done dates get automatic links.

| Command | What it does |
| --- | --- |
| Link the done dates in the current note | Preview, then link the done dates of the note. |
| Link the done dates in the selection | The same for the selected lines only. |
| Link the done dates in the whole vault | The same for the whole vault. Pro. |
| Undo the last back-fill | Puts back the lines of the last back-fill. |

To keep one note out, add the property `task-date-links: false` to it. The plugin then adds no link on completion there. Each back-fill skips the note and counts it in the preview and the final notice. Only the boolean `false` counts, not the quoted text `"false"`.

A link that you delete by hand is not added again in the same session.

## Pro

The free version has no time limit. Follow these steps to activate Pro.

1. Sponsor theluckystrike on GitHub Sponsors with [$29 once](https://github.com/sponsors/theluckystrike/sponsorships?tier_id=690565&frequency=one-time&metadata_source=task-date-links) or [$9 a month](https://github.com/sponsors/theluckystrike/sponsorships?tier_id=690564&frequency=recurring&metadata_source=task-date-links).
2. In Obsidian, open the settings of Task Date Links and select "Sign in with GitHub".
3. Paste the code the plugin shows at github.com/login/device and approve.


## Settings

After a minor or major update, this plugin opens one What's new tab in the background. The tab and settings card suggest other NoteMods plugins and Zovo Chat and link to notemods.com for feedback ([privacy](https://notemods.com/privacy/)). The tab sends no data. Turn the tab off in Settings.

| Setting | What it does |
| --- | --- |
| Pro | Sign in, status, Refresh and Sign out. |
| Link a task when it is completed | On by default. |
| Daily note format | A moment format. Empty means the format of the Daily notes plugin. |
| Daily note folder | Empty uses the core Daily notes folder. `/` uses the vault root. |
| Link text format | An optional moment format for the text after the pipe. |
| Remove the link when a task is reopened | On uncheck, removes a link that the plugin added in the same session. |
| Start, scheduled, due and created date | Pro. Link these dates of a completed task. |
| Weekly and monthly note | Pro. Link the week or month of each linked date, with a format for each. |
| Only these folders, Skip these folders | Pro. One folder for each line. |

## FAQ

### Do I need the Tasks plugin?

No. The plugin reads done dates from notes, including dates typed by hand.

## NoteMods Pro

One sponsorship activates Pro in this plugin and across every NoteMods plugin. The current lifetime price is [$29 once](https://github.com/sponsors/theluckystrike/sponsorships?tier_id=690565) or [$9 a month](https://github.com/sponsors/theluckystrike/sponsorships?tier_id=690564&frequency=recurring) on GitHub Sponsors, before the next lifetime tier moves to $49 and then $79.

| Plan | Price | Included |
| --- | --- | --- |
| Free | $0 | Core features with no account required |
| NoteMods Pro | $29 once or $9 a month | All Pro features in this plugin and every NoteMods plugin |

Explore the [NoteMods starter vault](https://notemods.com/starter-vault/), browse [free NoteMods tools](https://notemods.com/tools/), or use the [quick install guide](https://notemods.com/install-now/) to get set up in minutes.
## Payment, account and network

The core features are free. Pro features need a GitHub Sponsors sponsorship of theluckystrike: $9 a month or more, or $29 once. A total payment of $29 meets the payment requirement for Pro without further payment. Sign-in and the checks below still apply. Your notes stay readable and editable with or without Pro.

[One payment turns on Pro in every NoteMods plugin](https://notemods.com/pro/).

GitHub handles the payment. Sponsor at https://notemods.com/pro/go?p=task-date-links&s=readme. You need no account for the free features. Pro needs the GitHub account that sponsors.

Until you select "Sign in with GitHub" in the settings, Task Date Links makes no network requests. Sign in uses the GitHub device flow. Task Date Links sends its public client ID and the scope `read:user` to `https://github.com/login/device/code` and shows you a code. While you enter the code at https://github.com/login/device, it asks `https://github.com/login/oauth/access_token` every few seconds to check the sign-in status. The scope permits profile reads only. GitHub needs this access to show the sponsorship tier. It grants no repository scope and no write access.

After sign in, Task Date Links sends one query to `https://api.github.com/graphql`. It checks if the signed-in account sponsors theluckystrike. It asks for the tier and the total payment to theluckystrike. The plugin reuses a successful check for 7 days. Failed checks can retry after 6 hours. Select Refresh to request an earlier check. It sends no note content, file names or other vault data, and it has no telemetry.

After a successful check, Pro can work offline for up to 14 days. Sign out or a negative sponsorship answer turns Pro off. The plugin stores the GitHub token through the secret storage API of Obsidian. It does not put the token in its saved settings or its local sponsorship data. The local storage of this device keeps your GitHub login, the tier and the time of the last check. Sign out clears the token. You can also revoke the access in your GitHub settings, under Applications.

## Support

Report bugs and feature requests in this repository's issue tracker.

```
npm ci
npm run build
npm test
```

## License

MIT

## Community

Questions, bugs or plugin ideas? Talk to me and other Obsidian users in [Zovo Chat](https://t.me/+k2MM-BIc7SQ5OWM0) on Telegram. It has a topic for these plugins. You can also open an issue here.

## Thirty-second quickstart

1. Open Obsidian Settings, select Community plugins, and enable Task Date Links.
2. Open the Task Date Links settings tab to review default vault options.
3. Run the main command from the Obsidian command palette to test it on any note.

## Free and Pro comparison

| Feature | Free | NoteMods Pro ($29 once or $9 monthly) |
| --- | --- | --- |
| Core plugin workflow | Included | Included |
| Saved presets and Pro options | Limited | Included across all 278+ NoteMods plugins |
| Activation method | None needed | Instant GitHub sign-in with no license keys |
| Obsidian Starter Vaults | [35 free Starter Vaults](https://notemods.com/starter-vault/) | [35 free Starter Vaults](https://notemods.com/starter-vault/) |

- [Get lifetime Pro ($29 once)](https://github.com/sponsors/theluckystrike/sponsorships?tier_id=690565)
- [Try 60 free Obsidian browser tools](https://notemods.com/tools/)
- [Download 35 Obsidian Starter Vaults](https://notemods.com/starter-vault/)
