# HBountyTracker

**Version 1.0.0** | Live at [thegreatstag.com/projects/hbountytracker](https://www.thegreatstag.com/projects/hbountytracker)

Finds Torn bounty targets you can hit right now. One static page, no build step, no server. Everything runs in the visitor's browser on their own API key.

A freebie by [The Great Stag](https://www.thegreatstag.com). Open source, so anyone can check exactly what happens to their key.

## What it does

1. **Bounty list.** Pulls the whole board from `GET /v2/torn/bounties`, 100 per page. Stacks multiple bounties on one head into a single row. Torn serves one shared snapshot, so if `bounties_timestamp` hasn't moved since the last search, the saved copy is reused and the sweep costs one call.
2. **Your filters.** The board shows unfiltered while it loads, then snaps to the search limits (max level, min reward, Fair Fight Score as the fair fight cap). Everything stays editable on the board, plus name, level range and minimum account age.
3. **Fair fight.** One FFScouter call per 205 targets (`/api/v1/get-stats`). Optional, and only runs if you give it the key you registered on ffscouter.com. It scouts every target your search allows, past the fair fight cap too, so the strips and the check order can see both sides of your score. Rows FFScouter has no estimate for get a gray background.
4. **Live status.** One `GET /v2/user/{id}/profile` per target. With fair fight and a score, the first pass goes: your band first (within 1.5 of your score, either side), then everyone under it, then everyone over it, biggest bounty first in each. Targets with no fair fight go last. Without a score, it follows the board's sort. Timers (hospital, jail, protection, bounty expiry) count down locally from the last call. Every status check carries a `timestamp` parameter, so Torn's 30-second service cache never hands back an old answer. Re-checks are covered in **Smart re-checks** below.
5. **Fresh.** Fresh isn't a status of its own. It's how the first 10 seconds of Okay look once a hospital timer runs out. After those 10 seconds the target gets one check, since someone may have hit them in the window. That check jumps to the front of the queue, ahead of the first pass. It runs only while the tab is showing (and not with live checks off): if the timer ends while you're on another tab, the check waits and runs first when you come back. Until it lands, they show as **Okay** with a small "confirming" dot. Same for jail, without the 10 seconds.
6. **High value.** Every Okay target worth **$250k or more**, within 1.5 of your **Fair Fight Score**, either side, biggest bounty first. Below $250k, selling the loot pays as well, so those stay out. Each card gets the value colors (see below). Needs an FFScouter key and a score.
7. **Easy fights.** Every Okay target, closest to your **Fair Fight Score** first, on either side of it. At the same distance, the one under your score wins, then the bigger bounty. Both strips look past the board's fair fight filter on purpose. With an FFScouter key, targets FFScouter has no estimate for stay out. Without one, Easy fights is simply the highest bounties you can hit.
8. **Fresh out of the hospital.** Everyone who turned Fresh in the last 5 minutes, newest first: the strip that tells you what the Fresh sound was about. They stay the full 5 minutes with their latest status, even back in hospital. It shows up when the other strips do, and once it's there it stays on screen even when empty, so the layout never jumps.
9. **Available soon.** Every match whose hospital timer is still running, soonest out first, with big countdowns, level and fair fight.
10. **Targets to pin.** Every target with 2 bounties or more and $1m or more stacked, not pinned yet. Two lists zipped together: biggest stack, best fair fight match, second biggest stack, second best match, and so on (best match uses the Easy fights rule). Anyone already shown is skipped. Without fair fight and a score, it's biggest stack first. No extra calls: it reads the board you already have.

11. **Personal targets.** Anyone you tagged by hand, bounty or not, no cap. Add them from any card or row, or by player ID (or a profile link) with **Add personal target** on the board. Only ever removed by you (two presses). Checked first at the start of every hunt. The section is hidden while it's empty, and sits at the very top.
12. **Pinned.** Bounty targets you pinned, 10 at most. Always first on the board, with a pink stripe and tint. See **Pins and personal targets** below.

Cards with more than one bounty get a **+N more** button: press it to see the value of every bounty on that target.

Every strip is a carousel with every qualifying target: swipe on touch, drag with a mouse, or use the arrows. With a mouse, the list stays exactly where you let go, and a fast drag keeps gliding and slows to a stop (not with "reduce motion" on). The arrows move by whole cards.

## Pins and personal targets

The pin button on cards and rows is **Pin bounty**: it tracks the bounty on that player for as long as there is one, plus 2 days.

**Add to personal targets** opens a small note box first. Enter or a click away saves (with whatever you typed, or no note). Escape saves with no note. Notes are 80 characters at most, show on the card and under the name on the board, and the small pencil button edits them (Escape there keeps the old note).

| | Pinned | Personal targets |
| --- | --- | --- |
| Who | A bounty target you pinned | Anyone you tagged |
| Needs a bounty | Yes | No |
| Cap | 10 | None |
| Removed | Automatically, 2 days after being marked for deletion | Only by you |

A pin is **marked for deletion** when its bounty is gone: not on the board after a refetch, expired, or you marked a hit on their last bounty. The card and the row say so, with a countdown. A new bounty during those 2 days lifts the mark (after a hit, only a board read newer than the hit can show that). **Keep as personal** moves the target to Personal targets, where nothing removes it.

Both run on their own clock, from their last known status:

| Status | Re-checked |
| --- | --- |
| Okay | Every minute |
| Hospital, jail | Every 5 minutes, in case a revive or a bail ends it early, plus the usual check when the timer ends |
| Traveling, abroad | Every 5 minutes |
| Protected | Once, when protection ends |

These re-checks have their own budget: never more than 15% of your pace in any minute, on top of the 25% for everyone else. Personal and pinned targets also get fair fight, in the same FFScouter calls.

## Section controls

Every strip has **Hide** and, except Pinned, **Pin to board**. One section can be pinned to the board at a time.

- **Hide.** The strip goes, and its fast re-checks stop with it (High value and Easy fights lose their 90-second top 10, Pinned and Personal lose their own clock). Hidden Fresh out of the hospital means no Fresh sound. Hidden strips line up in a "Hidden:" bar; one click brings each back.
- **Pin to board.** The strip's targets go to the top of the board, in the strip's own order. Pinning another strip replaces it. The button shows a small ring with a dot while pinned.
- On the board: Pinned targets first, always. Then the pinned strip. Then everyone else, in the board's sort. Each block gets a header. The board's filters and status chips apply to every block, so High value and Easy fights, which look past the fair fight filter in their strips, are filtered on the board.

Hidden and pinned sections are remembered on the device.

## Fair fight colors

The fair fight number sits on a colored pill. The colors follow Torn's own formula, FF = 1 + 8/3 × (their battle stat score ÷ yours), so every anchor is a real stat ratio:

| FF | Their battle stat score vs yours | Label | Color |
| --- | --- | --- | --- |
| 1.00 to 1.50 | 0% to 19% | Free win | Blue |
| 1.50 to 2.25 | 19% to 47% | Easy | Teal |
| 2.25 to 3.00 | 47% to 75% | Fair fight | Teal to amber |
| 3.00 to 3.67 | 75% to 100% | Even | Amber to orange |
| 3.67 to 4.50 | 100% to 131% | Stronger than you | Orange to red |
| 4.50 and up | over 131% | May be impossible | Dark red |

The color slides smoothly between anchors. Hover a pill for the ratio and the label. Torn's in-game number caps at 3.00; FFScouter's doesn't. Fair fight changes respect, not bounty money, so here it's a difficulty meter.

## Value colors

One scale, used by the High value strip and every row of the board. Each tier sets the border, the background (the same color at 10%) and a soft glow:

| Current value | Color |
| --- | --- |
| Under the poop threshold ($10k) | Poop brown, with a 💩 tag |
| $10k to $50k | White |
| $50k to $250k | Dark orange to bright orange |
| $250k to $750k | Green, fading into gold |
| $750k to $1.5m | Gold to purple |
| $1.5m and up | A color cycle over purple: faint at $1.5m, full at $3m |

Every gradient runs on a log scale. On the board, neighbors in the same tier merge into one shape, each row keeping its own shade, with a thin line in the tier's color between rows. On phones the cards glue together. With "reduce motion" on in your system settings, the color cycle stops on a still gold and purple mix.

**Discard poop**, in the board filters, hides every bounty under the poop threshold and skips their status checks. Pinned and personal targets stay. Set the threshold in devmode, Board (0 turns poop off).

## Smart re-checks

Once everyone has had a first check, the tool only spends calls where they matter:

| Target | Re-checked |
| --- | --- |
| Pinned or personal | Their own clock and their own 15%, see **Pins and personal targets** |
| Okay, in the top 10 of High value or Easy fights | Every 90 seconds, stretched so these alone never pass 25% of your pace. Not while that strip is hidden |
| Okay, active in the last hour | Every 10 minutes |
| Okay, offline an hour or more | Every 20 minutes |
| Okay, offline a day or more | Every 30 minutes |
| In hospital | Never while the timer runs. One check 10 seconds after it ends |
| Marked hit | Never, until the hospital timer from the hit ends |
| Jail, and anything else | Every 10 minutes. Travelers every 5 |

"Offline" comes from `last_action` in the same profile call, so it costs nothing extra. Re-checks never use more than 25% of your pace in any minute. With nothing due, the loop goes quiet until a timer ends.

## Current value

A target can carry several bounties. One hit claims one bounty, so the board shows the **current value**: what your next hit pays. That's the highest single bounty on the target, because Torn's own board shows the highest one per target. After a hit, the next bounty moves up and becomes the new current value.

The Value column, the Ready strip, Available soon, sorting and the value filters all use the current value. The Bounties column shows the rest: "+4 more, $400k stacked".

> **To be tested and confirmed:** that a hit always claims the highest bounty first. Built on one real hit that matched it. If Torn turns out to use another order (oldest first, say), only `recalc()` changes.

Each row links to the target's profile and attack page. Nothing is automated on torn.com.

## Hospitalized, hits and gains

1. Open **Attack** on a target. A **Hospitalized** button appears.
2. Press it once they're in hospital, whether you put them there or someone beat you to it. The tool checks them once, about 5 seconds later, to pick up the real hospital timer. If you switch tabs before then, that check waits until you come back. Then they follow the normal flow: Available soon, Fresh, Okay.
3. For one minute, the button asks **Was it you?**
   - **No**, or no answer: nothing is counted.
   - **Yes**: a hit goes in your gains. For one minute it turns into **Undo**, in case you misclicked. After that minute they're hidden everywhere, with a "Just hit" tag, and get **no status checks** until the hospital timer from your hit ends. Then they're back everywhere with a "Hit" tag.

If the check after the press shows they never went to hospital, the tag clears right away.

Every Yes goes in a ledger in your browser, at the value shown when you pressed Hospitalized. That's what the banner under Find targets adds up: *"This tracker gained $X for you in N hits"*. A Public key can't read your attack log, so the tool can only count what you mark.

The **Hit** chip shows every target in the ledger, even ones whose bounty left the board, with **Gained** and **Times hit** columns, and a **Remove** button (two presses) that takes a target out of the ledger. Devmode Storage can erase all gains (two presses). Gains live in local storage, so clearing your browser's site data erases them too, and the embedded page and the standalone page keep separate ledgers.

## The board buttons

- **Refetch board.** Reads the bounty board again. If Torn's board hasn't changed, page 1 says so and that's the only call.
- **Refresh list.** Status checks only, no board. High value first, then Easy fights, then everyone else the loop walks. One call per target; the button's tooltip shows the count and the time at your pace.

Drag the edge of any column header to resize it, like a spreadsheet. Widths are saved on the device. **Reset columns** goes back to automatic.

## Sorting

Highest or lowest value, Okay first, lowest or highest level, lowest or highest fair fight, ending soonest, name A to Z or Z to A, checked longest ago or most recently. From the Sort menu, or by clicking the Target, Level, Status, Value, Bounties, Fair fight and Checked headers.

## API inspector

**Inspect calls** (next to the pace line, or "Watch every API call live" under the key) opens a live view of every call the tool makes. For everyone, not only devmode: transparency is the point.

- **Live log.** Oldest at the top, newest at the bottom; the view follows new calls while you're at the bottom. Columns: time, service, request, call, **Status** (what state the target was in, for Target profile calls; `n/a` for calls about no single target), response code, time taken, size. Calls are grouped in colored blocks, one per job the engine was doing, each with a header that says what the job is: Connect (gray), Board sweep (gold), Fair fight (blue, FFScouter), Initial profile fetch (green: first status and timers for each target), Re-checks (teal), Timer ended, confirming (orange), Manual checks (purple), Refresh list (pink). The response code is colored too: green when it worked, red when Torn or FFScouter refused (with Torn's error code), orange when no answer came back, gray while waiting. Each call expands to the full request (URL, headers), the full JSON answer, timing, size, and why the engine made it right then ("Initial profile fetch, never checked", "Fresh is over, confirming Okay", "Board page 12 of 69"...). Filter by service or call type, pause the stream, clear, export as JSON. Each time the tab goes to the background, a gray **Paused, tab in background** line marks the spot in the log.
- **Queue.** What's waiting at the pacer, and the next 10 status checks with their reason and when they're due.
- **Calls left.** The summary line says how many calls the first pass still needs and how long that takes at your pace. Once it's done: how many re-checks are due now.
- **Every call explained.** The catalog of all six calls: service, endpoint, when it runs, what it's for, the fields the tool reads, and how many ran this session.
- **Learn mode.** Adds, on top of the log: a live **engine map** (Connect, Board sweep, Fair fight, Initial profile fetch, Re-checks) lighting up the step running now, a **budget breakdown** of where this session's calls went, and a **side-by-side table** of the three calls that do the work (board, target profile, fair fight: what each asks, answers, costs, caches, how often, what it feeds). Each job block gets a card: what the job is, why it ran, what it feeds, and what it cost (calls, time, share of your pace). Each call gets a card: why that call, for which target, its place in line at the pacer, what changed (*"Hospital, 12m left → Okay"*), and where the target sits now (*"Easy fights #3, board row 41"*). Plus the plain-English card for every call type, each linking to its Codex chapter.
- **Codex.** The long version, in its own tab: the big picture, a real request from your session taken apart piece by piece, how the board is paged, the three layers of caching, rate limits and how tabs share them, the scheduler, fair fight math with a calculator, keys and the walls around them, sections and pins, how the tool got here, and a glossary. The numbers in it are live: your pace, your budget, your calls.

Keys are always masked (`••••••••••••3fA9`), in the log and in exports. The log lives in memory only: the last 500 calls, with full answers for the last 80. Gone on reload.

| Service | Call | When | What it's for |
| --- | --- | --- | --- |
| Torn | `GET /v2/key/info` | Connect | What kind of key this is, before anything else runs |
| Torn | `GET /v2/user/profile` | Connect | Who you are: name, ID, level, account age |
| Torn | `GET /v2/torn/bounties` | Start the hunt, Refetch board | The bounty board, 100 per page |
| Torn | `GET /v2/user/{id}/profile` | Status loop, Refresh list, Check now, Hospitalized | Target profile: one target's live status, last action and account age |
| FFScouter | `GET /api/v1/check-key` | Connect, only with an FFScouter key | Is the key registered? |
| FFScouter | `GET /api/v1/get-stats` | After the board, Refetch fair fight | Fair fight for up to 205 targets |

The two typefaces are served from this site (`fonts/`), so nothing goes to Google or any other font host. Nothing goes to The Great Stag, and there's no analytics.

## Devmode

The **Devmode** button in the header opens a panel for the engine's internals. The choice is remembered.

- **Engine.** First, **Pace and live checks**: the Torn calls per minute slider (20 to 90, default 60), **Live checks (only while this tab is showing)**, and what that means. The read-only pace line and **Inspect calls** stay visible to everyone under the progress bar. Then run each part on its own: refetch the board (every page, forced), re-check every match, re-check stale only (older than 2, 5, 10 or 30 minutes), pause or resume the status loop, clear the hand-picked queue, refetch fair fight, freeze all calls, start over. Each shows its live cost in calls, and the time at your pace, before you press. No devmode setting can keep the tool running in a background tab or past the inactivity stop.
- **Board.** Sliders for max level, max fair fight, and a value range (from / up to, on a log scale from $1k to $1b). They filter the board you already have and cost no calls. The **poop threshold** ($10k by default, remembered on the device). Column toggles for every column, plus an Account age column that's off by default.
- **Storage.** Everything the tool keeps in your browser (pins and personal targets included), with its size and a Clear button. Keys are never shown. Clearing Gains takes two presses. "Wipe everything" takes two presses, disconnects, and erases the gains too. The rate-limit log can't be cleared, because it keeps you under Torn's cap.

## Alerts

- **Sound** when a matching target turns Fresh (a board match, or anyone in your band): two rising notes. Not while Fresh out of the hospital is hidden. The target shows up there.
- **Pinned sound** for pinned and personal targets: three lower notes, when a hospital or jail timer runs out. Flights have no timer in the API, so for travelers it plays when a check finds them back in Torn.
- Sounds play only while this tab is showing. In a background tab, nothing plays, and a missed sound is never played later. The target still shows in Fresh out of the hospital, silently.
- No sounds after the inactivity stop, or while the hunt is paused.
- At most one sound every 2 seconds. The **Sound** button in the header turns them all off.
- Hit-tagged and protected targets never alert.
- No browser notifications, no tab title or favicon changes, no focus stealing. Nothing reaches outside the tab.

## New player protection

Torn protects every account for its first 14 days, and the protection ends the moment the account turns 14 days old. Other players can't attack it in that window, unless it joins a faction war. There's no level rule: it's purely account age.

The status check uses the profile endpoint rather than basic because profile carries `age` and `signed_up` for the same single call. Protected targets get a teal "Protected" block counting down to sign-up plus 14 days, a "New player" tag, and no place in the Ready strip. The "Min account age" filter set to 14 hides them. If you're under 14 days yourself, other protected players older than a day count as fair game, which matches Torn's rule.

The API doesn't say who is in a faction war, so a protected player who is fighting one still shows as protected.

## Which key works

A dedicated **Public Only** key. That's all the tool needs: `/key/info`, `/user/profile`, `/user/{id}/profile` and `/torn/bounties` are all public.

Connect calls `GET /v2/key/info` first. It answers for any key, so the page can name the key type and stop a key that can't do the job before anything else runs. A Custom key would need **User → Profile** and **Torn → Bounties**. A Minimal, Limited or Full key works too, but the page warns you after Connect: a Public Only key is safer, since this tool never needs more.

The key you registered on FFScouter is a Custom key built from FFScouter's own list (battle stats, attacks, profile and so on). Torn → Bounties isn't on it, so Torn refuses the bounty board with "access level too low". It belongs in the FFScouter field, with a Public Only key in the Torn field.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole app: markup, styles, script. |
| `_headers` | Cloudflare security headers (CSP, framing, referrer), plus long caching for the fonts. |
| `fonts/` | The two typefaces (Atkinson Hyperlegible Next, Big Shoulders Display), served from this site. SIL Open Font License, copies included. |

## Demo mode

Add `?demo` to the URL, or press **Try the demo**. Made-up players and bounties, statuses that move, new accounts under protection, no API calls. Good for the project page and for testing. The demo follows the same rules as the real thing: its fake checks and its sounds pause in a background tab, and it stops after 20 minutes with no input.

## Limits worth knowing

- Torn allows 100 calls per minute per player, shared across every tool and script they run. The default pace is 60. It's adjustable from 20 to 90 in devmode, Engine, "Pace and live checks". The pace line shows both numbers apart: what you used out of your pace, and what your pace leaves for your other tools.
- The pace is a hard cap on any rolling minute, shared by every open tab of the tool and kept across reloads. The tool can't see calls from your other Torn tools, so leave them room.
- A status check is one call per target. Checking 200 targets takes about 3 to 4 minutes at 60 per minute. With fair fight and a score, the first pass also covers targets above your score, so it's longer. Narrow filters go faster.
- Re-checks never use more than 25% of your pace in any minute (see Smart re-checks). Confirm checks, Refresh list and Check now skip the line.
- **Background tab.** Everything pauses while the tab is in the background (another tab in front, or the window minimized): the board sweep, the first pass, confirm checks, re-checks, hand-picked checks, Check now, Refresh list, FFScouter and sounds. A call already on its way still lands. Back on the tab, whatever came due runs once, confirm checks first. A tab that's showing keeps working even when another window has focus. Embedded on thegreatstag.com, it follows that page's tab: clicking around the tool on the page doesn't pause it, switching tabs does.
- **Inactivity stop.** After 20 minutes with no click, key press, scroll or touch, every call and every sound stops and a banner says so, with no exceptions (the first pass and the board sweep stop too). Time spent on another tab counts. Timers keep counting. Press Resume to carry on. Mouse movement doesn't count, since a bumped mouse isn't someone using the tool. No setting turns it off.
- If Torn answers "too many requests", everything waits 30 seconds, then carries on.
- Torn warns that repeated requests with invalid keys can get an IP banned for a while. So a key Torn refuses (wrong key, owner in federal jail, inactive, paused) is never sent again: it's dropped from storage, and only a fingerprint is kept so the tool recognises it. A saved key that was refused is not sent on the next visit either. Paste a different key to carry on. If a paused or inactive key works again, clear "Refused keys" in devmode Storage.
- If Torn blocks your IP (error 8), nothing goes to Torn for 10 minutes, in every tab. Torn doesn't say how long a block lasts, so the tool waits on the safe side.
- "Wipe everything" keeps the rate limit log, the refused keys and the IP block cooldown. They are what keeps you inside Torn's rules.

## Privacy (Torn API terms)

| Field | Value |
| --- | --- |
| Data Storage | **Only locally.** In the visitor's browser. Nothing on a server. |
| Data Sharing | **Nobody.** The Torn key goes only to api.torn.com, in a header. |
| Purpose of Use | **Public community tools.** Finding bounty targets and showing their live status, only while this tab is showing. |
| Key Storage & Sharing | **Not stored or shared.** Saved in the browser's local storage only if "Remember on this device" is ticked. Never sent to The Great Stag. Disconnect wipes it. |
| Key Access Level | **Public.** A Public Only key is all the tool needs. |
| Outside services | **FFScouter (ffscouter.com), opt-in.** Only with an FFScouter key: that key and the target IDs go to FFScouter for fair fight estimates ([terms](https://ffscouter.com), [privacy policy](https://ffscouter.com/privacy)). Nothing else: the fonts are served from this site. |

The same table is shown in full above the key fields on the page, never folded away.

## Torn rules

How the tool meets Torn's scripting rules and API terms.

| Rule | How the tool meets it |
| --- | --- |
| API only | Every request goes to api.torn.com or ffscouter.com. Nothing reads or scrapes torn.com pages. The Attack button is a plain link. |
| Showing tab only | Every Torn and FFScouter call waits at one gate that opens only while this tab is showing. |
| No alerts from a background tab | Sounds play only while the tab is showing, and missed sounds are never replayed. No notifications, no tab title or favicon changes. |
| 20 minute stop | No click, key press, scroll or touch for 20 minutes: every call and every sound stops. No exemptions, no setting to turn it off. |
| ToS table | Torn's five rows with Torn's own values, plus an Outside services row, always visible above the key fields. FFScouter's terms and privacy policy are linked there and next to its key field. |
| Key level | Public Only is all it needs. A stronger key gets a warning after Connect. |
| No outside fonts | The fonts are served from this site. The only outside service is FFScouter, and only if you add its key. |
| Invalid keys dropped | A key Torn refuses is never sent again. An IP block (error 8) stops every call for 10 minutes. |
| Rate cap | 60 calls a minute by default, 90 at most, shared across every tab of the tool, with a 30 second wait on error 5. |

## Changelog

### v1.0.0 (December 2026)

- First numbered version, tagged `v1.0.0` in git, so a staff review can point at this exact code.
- The ToS table uses Torn's own values (Only locally, Nobody, Public community tools, Not stored or shared, Public), with the explanation after each one. New row: Outside services.
- Fonts are served from this site. Google Fonts is gone, and the security policy no longer allows it.
- A Minimal, Limited or Full key gets a warning after Connect: a Public Only key is safer.

### Torn compliance update (December 2026)

- The tool now works only while its tab is the one showing. In a background tab, no Torn call, no FFScouter call and no sound. That covers the board sweep, the first pass, confirm checks, re-checks, hand-picked checks, Check now, Refresh list and the check after Hospitalized.
- Back on the tab, whatever came due runs once, confirm checks first. A missed sound is not played later.
- The pace line says "Paused: this tab is in the background", and the API inspector logs a gray marker each time the tab is hidden.
- The inactivity stop is now 20 minutes (was 30), with no exceptions: the first pass and the board sweep stop too, and so do sounds.
- Devmode "Never stop for inactivity" is gone, and its old saved setting is deleted on load.
- "Keep checking while this page is open" is renamed "Live checks (only while this tab is showing)".
- The demo follows the same rules.
- The "How your key is used" table is always visible above the key fields, using Torn's five row labels.
- The FFScouter key field links FFScouter's terms and privacy policy.
- Docs, Codex, inspector and in-app text updated to match.

## License

MIT. Open Source - TGS 2026. See [LICENSE](LICENSE).
