# Change Log

All notable changes to the "DevGotchi" extension will be documented in this file.

## [2.13.0] - 2026-12-19

### Added
- **💡 Suggest a feature** — new `DevGotchi: Suggest a Feature` command and a "💡 Suggest a feature" link under the dashboard. It opens a two-question GitHub idea form (*What should your DevGotchi do? / When would it trigger?*) in your browser. Nothing is sent until you submit it there.
- **📋 Copy Diagnostics** — `DevGotchi: Copy Diagnostics (for bug reports)` copies your DevGotchi version, editor, OS, pet age, level and class to the clipboard. No name, file paths or repo info.
- **GitHub Discussions** — Ideas, Show your DevGotchi (post your evolved pet!) and Q&A, linked from the README and the issue chooser.
- **`devgotchi.neverAskRating` setting** — turns off the rating prompt for good.

### Changed
- **Rating ask timing** — instead of waiting for a win, the rating prompt now appears only once your DevGotchi is 30 days old 🎂, shortly after VS Code starts and never while you're typing. **Later** snoozes it 30 days (twice at most), **Never** means never, and it never shows in the same session as the sponsor prompt.

## [2.12.0] - 2026-11-14

### Added
- **🥷 Sidebar dashboard** — DevGotchi now has its own Activity Bar icon. The compact sidebar view shows your scene, stats, active quest, boss and Focus Sprint without taking over an editor column, with Coffee, Break and a one-click jump to the full dashboard. Only one view plays sound effects at a time, so having both open doesn't double every chime.
- **👍 / 👎 feedback row** — a small "Enjoying DevGotchi?" row at the bottom of the dashboard. 👍 opens the rating page; 👎 opens a short GitHub feedback form with your version, editor and level already filled in. It hides itself once used.
- **Rate DevGotchi command** — opens the Marketplace reviews in VS Code, and the Open VSX reviews in Cursor, VSCodium and Windsurf, where Marketplace reviews aren't possible.
- **GitHub issue forms** — bug report, idea, and a "Something's not right" form for quick feedback.

### Changed
- **Rating ask timing** — the one-time rating prompt now waits for a win (a boss defeat, level-up or finished Focus Sprint) and appears a few seconds after it, instead of popping up at a random moment while you type.
- **Send Feedback** now opens the issue template chooser instead of a blank issue.

## [2.11.0] - 2026-10-26

### Added
- **🐍 Stale Branch Hydra** — a fourth real-state boss. HP is the count of local branches that are already merged into HEAD or whose tip commit is 30+ days old (current branch, `main`, `master` and remotes excluded). +10 XP per pruned branch; defeat pays +30 XP / +15 ☕ through the weekly Boss Affix. Lowest priority on the boss card. DevGotchi never deletes branches itself — prune with your own git commands.
- **👾 Boss pixel avatars** — every boss on the boss card (Burnout Boss, Bug Boss, Merge Conflict Kraken, Code Smell Boss, Stale Branch Hydra) now has an animated 16×16 pixel-art sprite in the same style as your character. Idle two-frame loop, a brighter aura at higher HP tiers, a white flash + shake when you deal damage, and a pixel burst on defeat. The Hydra grows a head per stale branch (up to 3). Animation pauses while the panel is hidden and respects reduced-motion settings.
- **Burnout Boss reactions** — the flaming skull strikes (red flash + shake) the moment you burn out, and bursts apart when you recover. It ignores ordinary health decay, which would otherwise twitch it every 30 seconds.
- **Typing boss fight uses the pixel Bug Boss** — the mini-game's 👾 emoji is now the animated Bug Boss sprite at 2× size. It flashes on every hit and bursts before the victory screen.
- **Code Smell Boss, function-length mode** — the Code Smell Boss now also counts functions, methods and constructors over 200 lines in your open files, on top of files over 300 lines. Function boundaries come from each language's own symbol provider (the same data as the Outline view), so it works for any language with an extension and needs no per-language parsing. Breaking up a long function pays +25 XP; the boss is only defeated once both files and functions are clear.


## [2.10.0] - 2026-10-11

### Added
- **Verified Sponsor Reward**: new `DevGotchi: Claim Sponsor Reward (verify with GitHub)` command, also linked in ⚙️ Settings and on the daily Sponsors toast. It uses VS Code's built-in GitHub sign-in, only when you click it, to ask GitHub directly whether you sponsor the project. There's no DevGotchi server. A verified sponsorship pays +500 ☕ once per GitHub account, then +100 ☕ per claim at most every 30 days while still sponsoring. Claims are tracked per GitHub login outside your progress data, so a reset or import can't re-earn the one-time bonus.
- **One-time sponsor ask**: unlocking ⚡ Legendary Dev or a 30-day streak shows a single "DevGotchi is free and always will be" message (in place of that achievement's usual toast) with 💖 Sponsor / Don't Ask Again. It asks at most once per milestone, Don't Ask Again means never, it never stacks with the rating prompt, and it's skipped entirely with Reduce Notifications on.
- **Sponsor buttons on the Marketplace / Extensions view** (`sponsor` field in package.json) and on the GitHub repo (`.github/FUNDING.yml`).
- **Collapsible Activity calendar**: click 📅 Activity to show or hide it. It starts collapsed and remembers your choice.

### Changed
- **Compact panel layout**: Stats now sit in a 2×2 grid (one column below 360px), Focus Sprint fits on a single row, the action buttons fill the available width (about 7 per row instead of 4), and spacing is tighter throughout, so the panel is much shorter.
- **More readable text**: the panel's font never actually loaded (the webview's security policy blocked the Google Fonts import), so it fell back to thin Courier New. The panel now uses your VS Code editor font, and share cards use SF Mono / Menlo / Consolas. Labels on stats, the active quest, Focus Sprint and the action buttons are semi-bold and slightly larger, and dim text is brighter.
- **Share card footer** now reads "Free forever — tip the dev: github.com/sponsors/johnfacey".

## [2.9.1] - 2026-10-07

### Added
- **New Icon**

## [2.9.0] - 2026-10-06

### Added
- **Unlockable Rooms**: the pixel-art scene now changes as you level up. ☕ Corner Coffee Shop (Lv 1) → ⛩️ Neon Dojo (Lv 10, the original scene) → 🌃 Neon Tokyo Office (Lv 20) → 🚀 Orbital Space Station (Lv 35). Each room has a matching procedural soundtrack (lo-fi, cyberpunk, city-pop synthwave, ambient), and Dynamic Boss Music layers on top of all of them. Auto mode (default) moves you in to each new room as it unlocks, with a level-up toast. Click the room badge on the scene to switch rooms, or pin one from the new Rooms section in the Shop. Unlocks are derived from level, so nothing new is stored beyond your room choice, and Prestiging never re-locks a room.
- **Language Affinity**: every class now has a home-turf language set, and saving a file in one earns +50% save XP. 🔮 Backend Mage: Python, Go, Rust, Java, C#, SQL and friends. 🗡️ Frontend Rogue: TypeScript, JavaScript, HTML, CSS, Vue, Svelte. 🛡️ DevOps Paladin: shell, Dockerfile, YAML, Terraform, Nix, Makefile (the Paladin's first XP-side bonus). It uses VS Code's own language detection, with a filename fallback for infra files that show as plain text when the language extension isn't installed. Bonus-only, so off-affinity saves earn exactly what they did before. Affinity saves get a status-bar flash and a ✦ in the Activity Log, and every save log line now shows its language.
- **8-bit Sound Effects**: synthesised chiptune SFX (no audio files): a coin chime for XP, a level-up fanfare, an achievement trill, a boss-defeat explosion and a shop ka-ching. Big moments first, at most two sounds per update. They play with or without music, on their own gain bus. New ⚙️ Settings option: All / Milestones only (no per-save chime) / Off, with a preview when you change it. Saving a file now refreshes the panel immediately instead of on the next 30s tick, so the XP bar and chime land the moment you save.
- **Rescue Missions**: return after 3+ days of no editor activity (outside Vacation Mode) and your developer is "stranded". You get cobwebs and dust over the scene, an SOS sound, and a three-objective welcome-back quest (save 5 files, code 15 minutes, make 1 commit) whose progress visibly clears the dust. Completing it fully restores stats, pays +XP/☕ scaled by days away, recovers half the streak the absence broke, and unlocks 🛟 Welcome Home. Deliberately non-punishing: no stat penalty for triggering it, no failure state; unfinished missions quietly retire after 7 days. Absence is tracked by a new persisted last-activity timestamp, so it works whether VS Code was closed or just left open and idle.
- **Raid Boss MVP** (from the roadmap): the Team Raid Boss card now shows each teammate's damage this fight (growth in their synced lifetime bug-fix count since the fight began; late joiners start from 0) with a 🏆 MVP tag on the leader, co-MVPs on a tie. Once the boss is cleared, the final board persists until the next fight and the clear toast and Activity Log line name the MVP. Derived entirely from the existing git-synced snapshots; no new sync mechanism.

### Changed
- **Your scene may move on update.** The starting scene is now the ☕ Corner Coffee Shop, and the original Neon Dojo unlocks at Level 10. Players below Level 10 will see the coffee shop, and players at 20+ / 35+ move straight into the Tokyo Office / Space Station (Auto mode). Pin any unlocked room from the Shop to choose your own.
- **🎵 Cyberpunk Music is now 🎵 Room Music**: the soundtrack follows your current room. The Neon Dojo plays the original track unchanged.
- **Class descriptions** in the class picker, Shop and status-bar tooltip now list each class's Language Affinity.
- **Saving a file refreshes the panel immediately** (XP bar, quests, stats) instead of waiting for the next 30-second tick.
- **Activity Log save lines** now include the file's language, e.g. `📝 File saved (python ✦)  +5 XP  +1 ☕`. Standup summaries still count them as saves.

### Security
- Teammate names and emails from `.devgotchi/team/*.json` are now HTML-escaped when read. The Team view renders them via `innerHTML`, so a crafted snapshot file committed to the repo could previously inject markup into a teammate's panel.

## [2.8.0] - 2026-09-25

### Added
- **The Legacy Code Dungeon**: a 7-chapter narrative questline, new 📖 Story button. Each chapter is one objective (save/commit/fix/time, same shape as a daily quest) with its own flavor text; completing one starts a next-day gate, so the full arc plays out over at least 7 real days instead of being grindable in one sitting. Finishing all 7 chapters grants an exclusive 💀 Legacy Slayer skin.
- **Community Quest Packs**: a shareable JSON format for themed quest sets, importable from a local file (`DevGotchi: Import Quest Pack from File`, zero network calls) or, opt-in, from a URL (`DevGotchi: Import Quest Pack from URL`) with an explicit confirmation dialog disclosing the request — the only thing in DevGotchi that ever makes a network call, and only when you ask it to. Since this is the first place the extension ever consumes someone else's content, every field is strictly validated (bounded targets/rewards, allow-listed quest types) and HTML-escaped before it's stored. Two example packs ship in the repo's `quest-packs/` folder: "100 Days of Code" and a "Hacktoberfest Quest Pack" (a separate, stackable track from the existing seasonal Hacktoberfest event). New 🎁 Quest Packs section in the Quests modal, with per-pack removal.
- **Boss Affixes**: a Diablo-rift-style weekly mutator, shown as a banner on the panel — deterministically picked from the ISO week number, so it rotates automatically every Monday with no server and no persisted state. Mostly positive/flavorful (Sprint Surge, Boss Rush, Quest Rally, Iron Streak, Slow Burn, Caffeine Week), plus one that ties into something you already control directly (Double Trouble: active bugs drain stats twice as fast).
- **Timesheet Mode**: a new 📊 Export Timesheet button in Settings exports your real coding time (tracked the same "ignore offline/idle time" way as quest time already was) as a Date/Hours CSV for the last 7/30/90 days or all history — no rate applied, just honest billable hours for freelancers to plug into their own invoicing.

## [2.7.0] - 2026-09-25

### Added
- **Seasonal Events**: a full year-round calendar of recurring, time-boxed events — each lives automatically every year on the same real-world date(s), no manual reset needed. Seven events ship with it:
    - **Pi Day 🥧** (March 14): ship 3 commits to earn **3.14 Coder**.
    - **April Fools' 🤡** (April 1): just have DevGotchi open that day to earn **Prankster**.
    - **May the 4th 🌌** (May 4): fix 5 bugs to earn **Jedi Debugger**.
    - **Summer Hack Season 🏖️** (June–August): complete 10 Focus Sprints to earn **Code Beach**.
    - **Programmer's Day 💾** (Sept 13): make 1 commit to earn **256 Club**.
    - **Hacktoberfest 🎃** (October): merge 4 pull requests — detected from local git history (GitHub's default merge-commit message or a squash-merge's trailing `(#123)`), no account or API access needed — to earn **Hacktoberfest Hunter**.
    - **Debug the Halls 🎄** (December): fix 25 bugs to earn **Holiday Debugger**.
    - Every skin is limited — earned only, never purchasable — and a themed banner (unique colors per event) appears on the panel while its event is active, showing a "complete" state once earned; progress also shows in the Quests modal. Both disappear once the event's window ends. High-frequency triggers (bug fixes, Focus Sprints) tick silently off their existing reward pipelines instead of adding another popup on top of an already-frequent one; rarer triggers (PR merges) still get their own toast.
- **Merge Conflict Kraken**: a second live boss, same family as the Bug Boss — HP is the real count of files with unresolved git merge conflicts, sourced straight from the git extension's own state (no shelling out). Tiered by conflict count (Conflict Tentacle → Merge Kraken → Rebase Leviathan → Git Cthulhu). Resolving conflicts pays XP as you go; clearing every conflict defeats it for +30 XP, +15 ☕. Takes priority over the Bug Boss on the boss card, since a live conflict blocks work.
- **Code Smell Boss**: a third boss — HP is the count of currently-open files over 300 lines. Scoped to open documents (a free, in-memory check, no workspace scan) rather than the whole repo, so it only sees what you actually have open. Shrinking a bloated file under the threshold pays 40 XP; clearing every open file defeats it for the same +30 XP, +15 ☕ bonus. Lowest priority of the three real bosses — it only shows once nothing more urgent (a merge conflict or a lint error) is going on.
- **Prestige**: once you hit the Level 50 cap, a 🌟 PRESTIGE button appears — resets you to Level 1 (back to "Junior Developer") in exchange for a permanent, stacking +5% XP bonus per prestige. Lifetime stats, streak, achievements, and inventory are untouched.
- **Secret Achievements**: two hidden "???" badges that only reveal themselves once unlocked — **Night Owl** (save a file between 3–4am) and **Quick Draw** (fix a bug within 60 seconds of it appearing).
- **Daily Login Calendar**: a new 📅 Calendar view overlays a repeating 30-day cycle on top of your existing login streak — Day 30 of every cycle pays a one-time +100 XP, +100 ☕ bonus on top of the normal daily bonus.
- **Idle Detection**: no real editor activity (selection changes, editor switches, window focus) for 10 minutes reads as AFK — stat decay pauses and your avatar visibly falls asleep instead of draining while you're at lunch. Resumes the instant you're back.
- **Dynamic Boss Music**: the procedural soundtrack now intensifies as the Bug Boss grows — double-time kicks, a brighter/louder bass and arp, urgent 16th-note fills, and a low pulsing alarm siren past 80% HP, all scaled to the same pacing as the boss's own HP bar. The music icon flips to 👾 while it's active.
- **Year in Code Wrapped**: a new 🎁 tab in the Share modal — a Spotify-Wrapped-style annual card covering lifetime total XP, bosses slain, longest streak ever, and your most productive coding hour, with a fun flavor tag (Night Owl 🦉, Early Bird 🐦, etc.). Fires as a one-time notification roughly once a year; reopen anytime from the tab.
- **Buy the Dev a Coffee**: a new 💖 Sponsor button opens GitHub Sponsors and, once per day, grants a small in-game coffee-bean bonus (+25 ☕) for checking it out — there's no way for a VS Code extension to verify an actual sponsorship, so this rewards clicking through rather than paying.

## [2.6.0] - 2026-09-24

### Added
- **Character Class presence, everywhere**: your chosen class now shows up well beyond the panel.
    - Status bar gets a new class badge, tinted in your class's accent color, sitting alongside the main stats item as a persistent reminder of who's watching over your code.
    - The main status bar item's class glyph now gently animates between two frames (🔮↔✨ Backend Mage, 🗡️↔💨 Frontend Rogue, 🛡️↔⚡ DevOps Paladin) instead of sitting static.
    - Toasts for level-ups, achievement unlocks, the daily login bonus, completing all daily quests, and the weekly recap are now tagged with your class emoji.
    - Backend Mage's commit toast and DevOps Paladin's daily bonus toast get a class-flavored line when their passive applies; Frontend Rogue's save bonus shows as a quick status bar flash (saves fire too often for a popup every time).

## [2.5.0] - 2026-09-21

### Added
- **Character Classes**: pick a class the first time you open the panel — free, and grants a permanent passive bonus. Backend Mage 🔮 (+25% XP from commits), Frontend Rogue 🗡️ (+25% XP from saves), or DevOps Paladin 🛡️ (energy & motivation decay 15% slower). Your class retints the avatar's hoodie and chest glow in the panel scene. Respec anytime from the Shop for 200 ☕.
- **Shareable Weekly Recap card**: the Share modal now has tabs for a 🕹️ Stats Card, a 📊 Weekly Recap card, and a 📋 Standup post. The Recap card renders a GitHub-contribution-graph-style heatmap of the past year with this week's XP/commits/bugs-fixed/sprints called out and the current 7-day column outlined. The weekly recap notification gets a "Share Recap" action that opens straight to it (`DevGotchi: Share Weekly Recap`).
- **Standup generator**: a new 📋 Standup button in the Activity Log header turns today's log entries into a ready-to-paste "what I did today" post for Slack, with a one-click copy.
- **🐦 Flex This**: one-click share for the Stats Card and Weekly Recap — copies a pre-written, hashtag-ready caption to the clipboard and immediately prompts to save the matching card image, so both halves of a social post are ready together.

### Fixed
- Toggling the background music off and back on repeatedly could go silent after the first toggle — the volume ramp-up only ever fired once per session instead of on every "on".

### Changed
- Marketplace listing: reworded display name/description and reordered keywords for discoverability.

## [2.4.0] - 2026-08-17

### Added
- **Activity calendar**: a new 📅 card on the main panel shows a GitHub-contribution-graph-style heatmap of the last year of activity, drawn straight to canvas. Every XP-earning action (saves, commits, bug fixes, quests, boss defeats, focus sprints) lights up that day's cell.
- **6 new cosmetic skins**: Code Wizard 🧙, Debug Ninja 🥷, Autobuild Mode 🤖, Alien Contractor 👽, Night Shift 🧛, and Principal Engineer 🤴 join Business Suit and Space Suit in the Coffee Shop — same coffee-bean economy, no new mechanics, just more ways to show off your avatar (including in exported Share Stats Cards).

## [2.3.0] - 2026-08-17

### Added
- **Team Raid Boss**: the Team view now shows a shared HP bar equal to the whole team's combined active error count, synced the same way the rest of Team Mode already works (git commits, no server). Watch the HP bar drain as everyone fixes bugs — the first teammate to open the Team view after the combined count hits 0 (with 2+ contributors) gets a one-time bonus (+25 XP, +20 ☕) and a log entry, then a fresh fight starts from 0. Only appears once there's more than one teammate's snapshot to combine.

## [2.2.0] - 2026-08-03

### Added
- **Settings panel**: a new ⚙️ Settings button on the panel (and `DevGotchi: Open Settings` command) lets you toggle Weekly Recap notifications, reduce achievement popups (they still log to the Activity Log), and choose a stat decay speed (Relaxed / Normal / Intense). Settings are stored separately from progress, so resetting or importing progress never touches them.
- **Progress export/import**: `DevGotchi: Export Progress` saves your full save (stats + settings) as a portable JSON file; `DevGotchi: Import Progress` restores from one after an explicit confirmation, so you can back up progress or move it to another machine. Both are also available as Export/Import buttons inside the new Settings panel.
- **Vacation Mode**: a new toggle in Settings (and `DevGotchi: Toggle Vacation Mode`) freezes stat decay, burnout, and streak-breaking entirely while it's on — so a few days off doesn't come back to a burnt-out avatar or a broken streak. A banner shows on the panel while it's active; turn it off to resume normally right where you left off.
- **Feedback link**: a "💬 Send Feedback / Report a Bug" link inside the Settings panel (and `DevGotchi: Send Feedback` command) opens the GitHub issues page directly.
- **Team Mode**: an opt-in, per-workspace way to see teammates' progress — no server, no accounts. When enabled (Settings, or `DevGotchi: Toggle Team Mode`), your progress is written to `.devgotchi/team/<you>.json` in the repo; syncing happens through your team's normal git commits and pushes. A new 👥 Team button/view (also `DevGotchi: Open Team View`) shows everyone's level and streak. Only shown for repos with more than one contributor — a "team" of one is just clutter.
- A "What's New" popup now shows existing users a summary of new features when the extension updates to a new version.

## [2.1.0] - 2026-07-06

### Added
- **Bug Boss**: the panel's boss card now reflects real active lint/build errors — HP is tied 1:1 to your actual error count (Syntax Wraith → NullPointerDemon → StackOverflow Behemoth → Overwhelmulus as errors pile up). Clearing every error defeats the boss for a bonus (+30 XP, +15 ☕). Falls back to the original health-based Burnout Boss when there are no active errors.
- **Weekly Recap**: once every ~7 days, a notification summarizes what changed since the last one — XP earned, commits, bugs fixed, focus sprints completed, level progress, current streak. Stays silent for weeks with no activity.
- **Focus Sprint (Pomodoro mode)**:
    - Start a 15/25/50-minute timed sprint from the panel or Command Palette (`DevGotchi: Start Focus Sprint`).
    - 1.5x XP multiplier and 50%-slower Focus decay while a sprint is active.
    - Completion awards a bonus (+40 XP, +25 ☕); cancelling early forfeits it.
    - Live countdown in the panel (new Focus Sprint card) and in the status bar.
    - New command: `DevGotchi: Cancel Focus Sprint`.
    - New **Deep Work** achievement (13th badge) for completing 10 Focus Sprints.
- **Share Stats Card**: a new 📤 Share button (and `DevGotchi: Export Stats Card` command) opens a shareable stats card with two export options:
    - **Copy as Markdown** — a paste-ready stats block for a GitHub README or PR description.
    - **Save as Image** — a cyberpunk-styled PNG rendered client-side in the panel, saved wherever you choose.
    - Fully local: the card is drawn from data already on your machine, nothing is sent anywhere except the file/text you explicitly export.
- **Review prompt**: engaged users (3+ achievements or Level 5+) are asked once to rate DevGotchi on the Marketplace, with "Remind Me Later" / "Don't Ask Again" respected.
- Refreshed Marketplace listing copy (description, keywords) and a new panel screenshot reflecting the 2.0 cyberpunk UI.

## [2.0.0] - 2026-06-08

### Added
- **Cyberpunk UI Redesign**:
    - Full visual overhaul using a dark navy + neon purple/pink/blue/gold palette.
    - Monospace pixel-style font (`Share Tech Mono`) throughout the panel.
    - Neon glowing stat bars, avatar frame pulse animation, and neon-bordered cards.
    - Profile card with avatar, level badge, XP bar, coffee beans chip, and daily streak chip.
    - Active Quest and Burnout Boss mini-cards visible on the main panel at all times.
    - All modals, buttons, and skill/shop items restyled to match the cyberpunk aesthetic.

- **Procedural Cyberpunk Music**:
    - Ambient music synthesised entirely with the Web Audio API — no external files or network requests.
    - Layered composition: kick drum, hi-hat pattern, walking A-minor bass line, pentatonic arpeggio, slow-swelling pad chords, and a sparse synth lead.
    - Toggle on/off with the 🎵 Music button; fades in/out smoothly.

- **Achievements System**:
    - 12 unlockable badges tracking lifetime milestones: First Keystroke, Ship It, Code Monk, Legendary Dev, Week Warrior, Iron Discipline, Exterminator, Commit Machine, Caffeinated, Back from the Edge, Quest Master, and Getting Warmed Up.
    - Achievement unlocks show a VS Code notification and are recorded in the activity log.
    - Dedicated 🏅 Awards panel listing earned and locked achievements with progress context.

- **Activity Log**:
    - Scrollable real-time feed of XP gains, coffee earnings, level-ups, achievement unlocks, random events, and burnout state changes.
    - Entries are colour-coded by type (purple = XP, gold = coffee, blue = events, pink = achievements, red = burnout).
    - Capped at 50 entries; toggled via the 📡 Log button.

- **Random Events**:
    - Approximately 12% chance per passive tick of triggering a surprise event.
    - Pool of 10 events: both positive (coffee stash found, rubber duck breakthrough, open-source PR merged) and negative (production incident, git blame, surprise code review).
    - Each event is logged to the activity log and shown as a VS Code notification.

- **Burnout State**:
    - Entering full burnout (health = 0) triggers a red glitch overlay, a pulsing critical warning banner, and locks most action buttons.
    - Only Coffee and Take a Break remain available during burnout.
    - Recovering above 30 health automatically exits burnout and unlocks the *Back from the Edge* achievement.

- **Lifetime Stat Tracking**:
    - New persistent counters: `totalBugsFixed`, `totalCommits`, `totalCoffeeEarned` — used to gate achievements across sessions.

## [1.1.1] - 2024-01-17

### Added
- **Patched**:
    - **XP Gain**: Change to the XP Gain.
- **RPG Mechanics**:
    - **Leveling System**: Gain XP from coding activities to level up your developer.
    - **Dynamic Stats**: Track Health, Motivation, Focus, and Energy in real-time.
    - **Mood System**: Avatar reacts to stats and time of day (e.g., "Productive", "Tired", "Burnt Out").
- **Economy & Shop**:
    - **Coffee Beans**: Earn currency by saving files and completing challenges.
    - **The Shop**: Purchase cosmetic skins (Space Suit, Business Suit) and stat-boosting items (Ergo Chair, Mech Keyboard).
    - **Inventory**: Manage and equip purchased items.
- **Skill System**:
    - **Skill Tree**: Unlock passive abilities like "Caffeine Tolerance" and "Iron Focus" to improve stat sustainability.
- **Workflow Integrations**:
    - **Git Integration**: Awards XP and Motivation for commits and merges.
    - **Linter Sync**: Active errors drain stats; fixing errors grants XP bonuses.
- **Gameplay Features**:
    - **Daily Quests**: Complete random daily objectives (e.g., "Fix 3 Bugs") for extra rewards.
    - **Daily Login Bonus**: Earn rewards for logging in daily, with a streak multiplier.
    - **Night Mode**: Avatar automatically sleeps between 10 PM and 6 AM.
    - **Leaderboard**: Compare your level against rival developers.
    - **Tutorial Mode**: Interactive guide for new users explaining UI features.
    - **Management**: Options to rename your avatar or reset progress entirely.
- **Mini-Games**:
    - **Boss Battle**: Type code snippets quickly to defeat the Bug Monster.
    - **Bug Hunt**: Click bugs in a grid to clear them.
    - **Speed Test**: Test your typing speed for rewards.
- **UI Improvements**:
    - Interactive Webview Panel with action buttons for Coffee, Breaks, and Menus.
    - Status Bar item displaying current Level, Mood, and Health.
    - Visual feedback for leveling up and earning rewards.