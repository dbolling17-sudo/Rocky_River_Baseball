# Maintaining the site

The simplest way to update the site is to ask Claude in the Rocky River
Baseball project, in plain English. Claude edits the right file, checks the
build, and shows you a preview before anything goes live. This guide records
how each common update is done, so every future session does it the same way.

## Common requests

| You say | What changes |
| --- | --- |
| "Add a workout on Oct 15 at 3:15" | New block in `src/data/calendar/2026-27.yaml` |
| "Cancel Thursday's workout" | `cancelled: true` on that event (it stays visible, struck through) |
| "We beat Lakewood 7-4" | `result: W` and `score: "7-4"` on that game |
| "Post this announcement..." | New file in `src/content/news/` |
| "Change the team store link" | `teamStore` in `src/data/settings.yaml` (menu, footer and home Quick Links all update; delete it to hide the store) |
| "Change the banner at the top" | `announcement` in `src/data/settings.yaml` (delete it to hide the banner) |
| "Here's the varsity roster" | `src/data/rosters/2027.yaml` |
| "Add a sponsor" | `src/data/sponsors.yaml`, logo in `src/assets/photos/sponsors/` |
| "Add these photos from Saturday" | Files in `src/assets/photos/<year>/`, album in `src/data/albums.yaml` |

## Calendar entries

```yaml
- date: 2026-10-15        # year-month-day
  time: "3:15 PM"         # optional, keep the quotes
  endTime: "4:45 PM"      # optional
  type: workout           # game, scrimmage, practice, workout, team-event,
                          # meeting, fundraiser, youth, tryouts, other
  title: Fall strength and conditioning   # optional for games
  level: All              # Varsity, JV, Freshman, All
  opponent: Lakewood      # games only
  homeAway: home          # home, away, neutral
  location: RRHS weight room
  result: W               # W, L, T once the game is played
  score: "7-4"
  notes: Bring running shoes.
```

- The home page and calendar decide what is "upcoming" using today's date in
  the visitor's browser, so nothing needs updating when a date passes.
- Everyone who tapped **Add to my calendar** gets changes automatically
  (phones check every few hours).
- Start a new file each season, e.g. `2027-28.yaml`. Old seasons stay as archives.
- Events marked `sample: true` are placeholders from the initial build. Remove
  them when the real schedule is entered.

## Google Calendar

Once `googleCalendar.ics` is set in `src/data/settings.yaml`, the team Google
Calendar is the main place to manage the schedule. About once an hour a GitHub
Action (`.github/workflows/sync-google-calendar.yml`) copies it into
`src/data/calendar/google-calendar.yaml`, and Cloudflare rebuilds the site if
anything changed. Never edit that file by hand; change the event in Google.

- **Event type comes from the title.** Words like Workout, Lift, Conditioning
  go under Workouts; Practice; Tryouts; Game, "vs." or "@" are games (the team
  after "vs." or "@" becomes the opponent); Clinic or Camp is Youth; Meeting or
  Info Night; Fundraiser; Team, Cleanup or Banquet is a team event.
- **Home games without "vs.":** from March through June, a title that matches
  none of those words (for example "Benedictine") is a home game against that
  team. "@" with or without a space ("@Bay", "@ Bay") is an away game.
- **Varsity, JV or Freshman** in the title sets the level.
- **Cancelled:** start the title with "Cancelled" (or cancel the event); it
  shows struck through.
- Location and description carry over. Repeating events work, including
  "this event only" changes.
- Game results (W/L and score) are added by Claude in `2026-27.yaml`; ask.
- To run the sync right away: GitHub, Actions, "Sync Google Calendar",
  Run workflow.

## Pirate Spotlight (highlights from X)

Send Claude the link to a post on X (Share, Copy link) and, optionally, a
one-line caption. Claude adds it to `src/data/highlights.yaml`; the newest two
show on the home page and all of them on the Pirate Spotlight page (Community menu).
The post must be public. If X is slow or blocked, the caption and a link show
instead of the video.

## Photos

- Send photos at full size; the site makes small, fast versions automatically.
- Every photo needs a short description (`alt`) for visitors using screen readers.
- The media release on file authorizes player names and photos online (confirmed
  by Coach Bolling, Oct 2026).
- For hundreds of photos from one event, link to an outside album with `link:`.
- New batch: `python3 tools/prepare-photos.py <folder> 2026/<album-name>` copies the
  photos into `src/assets/photos/`, turns them upright, strips hidden camera data
  (location, phone model) and numbers them. Then add the album to `src/data/albums.yaml`.
- **Rotating home-page photos:** add `featured: true` under any photo in
  `albums.yaml`. Featured photos rotate at the top of the home page (newest album
  first, its cover photo leading). Remove the line to take a photo out of rotation.
  With no featured photos, the home page falls back to `heroPhoto`, then the logo.
- `when: Fall 2026` on an album shows that instead of the exact date (use it when
  the date isn't known; `date` still decides the order).
- No player names in photo descriptions unless Coach Bolling provides them.
- Photos sent by email often arrive shrunk (the River Bucs batch came in at 640px
  wide). Ask for the originals by text, AirDrop or a shared Google Photos/Drive
  link when sharper photos are wanted, and replace the files with the same names.

## Roster privacy

Only name, number, grade, position and bats/throws are shown. Do not add home
towns, birthdates, phone numbers or emails for players.

## Going live (record of accounts and settings)

| Item | Value |
| --- | --- |
| Code repository | https://github.com/dbolling17-sudo/Rocky_River_Baseball (public) |
| Hosting | Cloudflare Workers, project `rocky-river-baseball` (free tier), builds automatically from `main` |
| Backup address | https://rocky-river-baseball.dbolling17.workers.dev |
| Custom domain | https://rrpiratesbaseball.com (and www), bought 2026-10-07 through Cloudflare Registrar |
| Domain registrar and renewal date | Cloudflare Registrar, renews each October (auto-renew recommended) |

If the address ever changes, update `site` in `astro.config.mjs` to the new
address so links and the calendar feed use it.

## Previews before hosting is connected

For changes not yet published, Claude shares previews as a private
Claude artifact: run `npm run build`, copy `dist/` to a scratch folder, run
`node tools/relative-preview.mjs <folder>`, and publish the folder's
`index.html` with the other files (leave out `calendar.ics`, which artifacts
cannot serve). Current preview: https://claude.ai/artifact/KuG3mQ7roYBwpDuvkgWjNQ

## Email signature

Coach Bolling's email signature lives at https://rrpiratesbaseball.com/email/signature.html
(hidden from search engines). Open it, press **Copy signature**, and paste into Gmail or
Outlook signature settings; the page has step-by-step instructions.

- The signature's images (logo and icons) are served from `public/email/`, so they show
  up in recipients' inboxes. Don't rename or delete those files, or old emails lose their images.
- To change the wording, edit the block between `SIGNATURE START` and `SIGNATURE END` in
  `public/email/signature.html` (or ask Claude). The cell number is on its own line under the website and email.
- To redraw the icons: `node tools/make-email-signature-images.cjs`.

## Printable and social-media schedules (/schedule/)

The /schedule/ page shows the 2027 varsity schedule graphic and links to three downloads in
`public/schedules/`: the varsity image (JPG), the varsity PDF and the all-levels master schedule PDF.
These files are snapshots, not live: when games change in Google Calendar, ask Claude to rebuild
them. The build scripts live in the project's shared folder (`schedule/make-schedule-pdf.py` and
`schedule/make-varsity-social.py`); copy the new files over the ones in `public/schedules/` with
the same names so the links keep working.
