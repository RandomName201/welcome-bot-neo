# Welcome-bot-neo

A server-only **Devvit Web** app for Reddit that welcomes new contributors and automates contextual replies on posts and comments via **DM**, **Modmail**, and/or **Stickied/Distinguished Comments**.

Messages are dynamically assembled using conditional templates and a **YAML keyword/flair rules engine** that supports both single-subreddit setups and multi-subreddit networks managed from a central wiki.

---

## Table of Contents
- [Features](#features)
- [Installation & Setup](#installation--setup)
- [How It Works](#how-it-works)
- [Where Rules & Messages Live](#where-rules--messages-live)
- [Message Templates & Conditionals](#message-templates--conditionals)
- [YAML Rules Reference](#yaml-rules-reference)
- [Common Recipes & Examples](#common-recipes--examples)
- [App Settings Reference](#app-settings-reference)
- [Moderator Menu Tools](#moderator-menu-tools)

---

## Features
* **First-Time & Every-Post/Comment Triggers:** Send one message to first-time contributors (`first_post`, `first_comment`) and run keyword- or flair-based automations on subsequent activity (`every_post`, `every_comment`).
* **Multi-Channel Delivery:** Deliver via DM, Modmail, or Comment—with independent templates and keyword rules per channel.
* **Smart History Check:** Inspects a user's last 100 posts/comments on the subreddit so existing regulars aren't treated as brand-new members after installation.
* **Central Wiki + Per-Subreddit Overrides:** Manage rules for an entire network of subreddits from one wiki page while giving individual subreddits custom welcome messages, subjects, footers, and rule overrides.
* **Built-in Safeguards:** Configurable send delay, automatic skip if content is removed/spammed by AutoMod, moderator/user ignore lists, minimum account age filter, and a dry-run mode.

---

## Installation & Setup

### 1. Deploy the App
```bash
npm install
npx devvit login
npm run deploy        # builds with Vite and uploads to Devvit
```
*(For local testing on a dev subreddit, set `"dev": { "subreddit": "yourtestsub" }` in `devvit.json` and run `npm run dev`.)*

### 2. Grant Moderator Permissions
Install the app on your subreddit and ensure the app account has moderator permissions:
* **`posts`** — required to distinguish, sticky, and lock bot comments.
* **`mail`** — required to send Modmail welcomes.

### 3. Configure Settings
Go to **Mod Tools → Installed Apps → Keyword Welcome Bot → Settings** to enable channels, set default templates, and configure filters.

---

## How It Works

When a post or comment is submitted, the bot runs through the following pipeline:

1. **Deduplication & Filters:** Ignores deleted authors, the bot itself, `AutoModerator`, listed `ignoreUsers`, subreddit moderators (if `ignoreMods` is enabled), and accounts younger than `minAccountAgeDays`.
2. **Event Classification:**
   * Checks Redis (`wb:seen:*`) and—if `historyCheck` is enabled—the user's recent subreddit history to determine if this is their first contribution (`separate` mode tracks first post and first comment independently; `combined` mode tracks first contribution of either kind).
   * Selects `first_post` / `first_comment` if it is their first contribution **and** actions are configured for that event. Otherwise, falls back to `every_post` / `every_comment` if configured.
3. **Delay & Removal Check:** If `delayMinutes > 0`, schedules the job for later. Right before sending, if `skipIfRemoved` is enabled, it aborts if the post/comment was removed or marked as spam.
4. **Rule Evaluation & Rendering:** Evaluates active YAML groups per enabled channel (`dm`, `modmail`, `comment`), renders conditional blocks and variables, and sends the message (or logs it if `dryRun` is enabled).

---

## Where Rules & Messages Live

### Rules Source
| App Settings → Keyword rules (YAML) | Active Rules Source |
|---|---|
| **Empty** *(default)* | Central wiki: `r/<Wiki Subreddit>/wiki/welcomebot/rules` *(default: `r/FreeThoughtIndia`)* |
| **Filled** | Local subreddit settings only (the central wiki is ignored) |

* **Wiki formatting:** The wiki page may contain plain YAML, a ```` ```yaml ```` fenced block, or a 4-space indented Reddit code block.
* **Caching:** Wiki rules are cached in Redis for **10 minutes**. If the wiki is unreachable, the bot continues using the last valid cached copy.

### Message & Setting Precedence
When resolving templates, subjects, and footers, the bot uses the highest-priority definition available:

1. **`subreddits.<name>`** in YAML (`<channel>_message` → `message`)
2. **`defaults`** in YAML (`<channel>_message` → `message`)
3. **App Settings** (`dmMessage` / `modmailMessage` / `commentMessage` → `sharedMessage`)

> **Tip:** Channel-specific keys (`dm_message`, `modmail_message`, `comment_message`) always override `message` at the same level.

---

## Message Templates & Conditionals

### Template Variables
| Variable | Description |
|---|---|
| `{{username}}` | Author's username (without `u/`) |
| `{{subreddit}}` | Subreddit name (without `r/`) |
| `{{title}}` | Post title (or parent post title for comments) |
| `{{permalink}}` | Relative permalink to the post or comment |
| `{{event}}` | Triggered event (`first_post`, `first_comment`, `every_post`, `every_comment`) |
| `{{kind}}` | Submission type (`post` or `comment`) |
| `{{channel}}` | Delivery channel (`dm`, `modmail`, or `comment`) |
| `{{matched}}` | Comma-separated list of unique keywords that matched |
| `{{keywords}}` | All matched group outputs not explicitly placed via `{{group:ID}}` |
| `{{group:ID}}` | Output of a specific keyword group by its `id` |

*(If a template contains neither `{{keywords}}` nor `{{group:ID}}`, matched groups are automatically prepended or appended based on each group's `placement` setting.)*

### Conditional Blocks (Nestable)
Use `{{#if <flag>}}...{{else}}...{{/if}}` and `{{#unless <flag>}}...{{/unless}}` to adapt a single template across events, channels, and matches:

```markdown
{{#if first_post}}
Welcome to r/{{subreddit}}, u/{{username}}! Thanks for making your first post.
{{else}}
Thanks for posting again, u/{{username}}!
{{/if}}

{{#if matched}}
{{keywords}}
{{/if}}

{{#if group:flair_tip}}
{{group:flair_tip}}
{{/if}}

{{#unless dm}}
*I am a bot, and this action was performed automatically.*
{{/unless}}
```

**Available Flags:**
* **Events:** `first_post`, `first_comment`, `every_post`, `every_comment`, `first`, `every`
* **Submission Type:** `post`, `comment`
* **Channel:** `dm`, `modmail`, `comment`
* **Matches:** `matched` (true if any group matched), `group:<id>` (true if that specific group matched)

---

## YAML Rules Reference

### Top-Level Structure
```yaml
options:
  match: word              # word (whole-word, Unicode-aware) | substring (default: word)
  case_sensitive: false    # true | false (default: false)

defaults:                  # Optional network-wide message defaults
  message: "Welcome u/{{username}} to r/{{subreddit}}!\n\n{{keywords}}"
  dm_subject: "Welcome to r/{{subreddit}}!"
  modmail_subject: "Welcome to r/{{subreddit}}, u/{{username}}"
  footer: "Questions? Message the moderators."

groups:                    # Shared keyword/flair groups
  - id: example_group
    ...

subreddits:                # Per-subreddit overrides
  targetsub:
    ...
```

### Group Properties (`groups:`)
| Key | Type / Values | Default | Description |
|---|---|---|---|
| `id` | `string` (`a-z`, `0-9`, `_`, `-`) | `groupN` | Unique identifier used in `{{group:ID}}` and `disable_groups` |
| `events` | `[first_post, first_comment, every_post, every_comment]` | All 4 events | Events on which this group runs |
| `channels` | `[dm, modmail, comment]` | All 3 channels | Channels that receive this group's output |
| `match_in` | `[title, body, flair, url, post_title]` | `[title, body]` | Fields scanned for keyword/regex matches |
| `mode` | `all` \| `first` | `all` | `all` outputs every matching rule; `first` stops at the first match |
| `format` | `inline` \| `bullets` \| `numbered` \| `lines` | `inline` | How multiple matched rule texts are joined |
| `header` | `string` | `""` | Text placed above the group output |
| `prefix` | `string` | `""` | Text immediately before the joined items |
| `separator` | `string` | `", "` | Separator between items (`inline` format only) |
| `last_separator` | `string` | Same as `separator` | Separator before the final item (e.g., `" and "` or `" or "`) |
| `suffix` | `string` | `""` | Text immediately after the joined items |
| `footer` | `string` | `""` | Text placed below the group output |
| `fallback` | `string` | `""` | Output used when **zero** rules in the group match |
| `placement` | `append` \| `prepend` | `append` | Where to insert output if template lacks `{{keywords}}` / `{{group:ID}}` |
| `max_items` | `integer >= 1` | `10` | Maximum number of matched rule texts to include |
| `universal` | `boolean` | `false` | Top-level only: forces group on every sub (cannot be disabled/overridden) |
| `only_in` | `string[]` | `null` | Restrict shared group to only these subreddits |
| `not_in` | `string[]` | `[]` | Exclude these subreddits from this shared group |

### Rule Properties (`rules:` inside a group)
| Key | Type | Description |
|---|---|---|
| `keywords` / `any` | `string[]` | Matches if **any** pattern matches. Supports plain words/phrases, `*` wildcards (e.g., `"jodh*"`), and `re:<regex>` |
| `all` | `string[]` | **Every** pattern in this list must match |
| `none` | `string[]` | **None** of the patterns in this list may match (exclusions) |
| `regex` | `string[]` | Raw regular expressions (shorthand for `re:<pattern>`) |
| `flair` | `string[]` | Exact full-string post flair match (case-insensitive) |
| `min_hits` | `integer >= 1` | Minimum number of distinct `keywords`/`any`/`regex` patterns required to match (default: `1`) |
| `text` | `string` | **Required.** Text added when the rule matches *(auto-skipped if `text` equals `r/<current_subreddit>`)* |
| `events` | `EventName[]` | Optional rule-level restriction narrowing the group's `events` |
| `channels` | `Channel[]` | Optional rule-level restriction narrowing the group's `channels` |

### Subreddit Overrides (`subreddits:`)
Keys can be a single subreddit (`mysub`) or comma-separated (`"subone, subtwo"`). Case and `r/` prefixes are normalized automatically.

* **Message keys:** `message`, `dm_message`, `modmail_message`, `comment_message`, `dm_subject`, `modmail_subject`, `footer`
* **`disable_groups`:** List of shared group `id`s to disable in this subreddit.
* **`replace_groups: true`:** Ignore all non-universal shared groups and use only this subreddit's `groups`.
* **`groups`:** Subreddit-specific groups. Using the same `id` as a shared group replaces that shared group.

---

## Common Recipes & Examples

### 1. Single-Subreddit Setup: Welcome New Users + Recommend Subreddits on Every Post
Set **First post actions** and **Every post actions** to `Comment` in App Settings, then use this YAML:

```yaml
options:
  match: word
  case_sensitive: false

subreddits:
  yoursubreddit:
    # Greet only on first_post, but always render {{keywords}} on every post
    message: |
      {{#if first_post}}Welcome u/{{username}} to r/{{subreddit}}! Thanks for joining the community.

      {{/if}}{{keywords}}

    # Disable all other shared groups from a network wiki (if using one)
    replace_groups: true

    groups:
      - id: topic_recommendations
        events: [first_post, every_post]
        channels: [comment]
        match_in: [title, body, flair]
        prefix: "Related communities you might enjoy: "
        separator: ", "
        last_separator: " and "
        suffix: "."
        max_items: 3
        rules:
          - keywords: [python, javascript, coding, developer]
            text: r/indiadevelopers
          - keywords: [bengaluru, bangalore, blr]
            text: r/bengaluru_speaks
          - flair: [Politics, News]
            text: r/indian_politics
```

### 2. Unconditional Recommendation on Every Post (No Keywords Needed)
To post a fixed recommendation on **every single post** regardless of keywords, set **Require match (every post)** to `false` in App Settings—or match any non-empty post title with `regex: ["."]`:

```yaml
groups:
  - id: always_recommend
    events: [first_post, every_post]
    channels: [comment]
    match_in: [title]
    rules:
      - regex: ["."]
        text: "Don't forget to check out our sister community r/targetsubreddit!"
```

### 3. Flair Verification & Reminders
Check exact flairs or remind users when they forget to flair a post:

```yaml
groups:
  - id: flair_check
    events: [first_post]
    channels: [comment]
    match_in: [flair]
    fallback: "Tip: Add a post flair next time so others can filter your post easily."
    rules:
      # Exact flair match (case-insensitive)
      - flair: [Question, Help]
        text: "Looking for help? Check our FAQ wiki while you wait for replies!"
      # Any other non-empty flair suppresses the fallback without adding extra text
      - regex: ["."]
        text: "Thanks for flairing your post!"
```

### 4. Multi-Condition Rules (`all`, `none`, `min_hits`)
```yaml
groups:
  - id: smart_reminders
    channels: [dm, modmail]
    format: bullets
    header: "**A few quick notes based on your post:**"
    rules:
      - any: [election, vote, polling]
        none: [satire, meme]
        text: "Political posts must include a credible news source."
      - all: [kerala]
        any: [tourism, trip, munnar, kochi]
        text: "Planning a trip? Check out r/keralatourism."
      - keywords: [scam, fraud, cheated, fake, warning]
        min_hits: 2
        text: "If you are reporting a scam, please redact all personal phone numbers and addresses."
```

---

## App Settings Reference

| Setting | Description |
|---|---|
| **Enabled** | Master toggle for the bot on this subreddit. |
| **Dry run** | Evaluates rules and logs rendered messages to the server console without sending anything. |
| **First post / First comment actions** | Channels (`DM`, `Modmail`, `Comment`) used for a user's first post or comment. |
| **Every post / Every comment actions** | Channels used for all subsequent posts or comments. |
| **Require match (first / every)** | When enabled, a channel only fires if at least one keyword group assigned to that channel matched. |
| **What counts as first (`firstMode`)** | `separate` tracks first post and first comment independently; `combined` triggers once on whichever comes first. |
| **History check** | Checks the user's last 100 posts/comments on the subreddit to detect prior activity before bot installation. |
| **Sticky / Distinguish / Lock** | Controls moderation actions applied to bot comments (`sticky` only applies to top-level comments on posts). |
| **Shared / DM / Modmail / Comment message** | Default templates used when not overridden by YAML `defaults:` or `subreddits:`. |
| **DM / Modmail subject & Footer** | Default subject lines and separator footer (`---`) appended to messages. |
| **Keyword rules (YAML)** | Local YAML override. Leave blank to pull rules from the central wiki. |
| **Central rules wiki subreddit** | Subreddit hosting `wiki/welcomebot/rules` when local Keyword rules are empty. |
| **Delay minutes & Skip if removed** | Waits `0–1440` minutes before sending, then skips if AutoMod/mods removed the item. |
| **Ignore mods / Ignore users / Min account age** | Excludes moderators, comma-separated usernames, and new accounts from triggering the bot. |

---

## Moderator Menu Tools

* **Post / Comment → Preview message:** Renders every `first_*` and `every_*` channel variant for that submission and DMs the preview (plus active rule source and any YAML errors) to you.
* **Post / Comment → Reset author's first-time status:** Clears the author's `wb:seen:*` Redis keys so their next submission triggers a first-time welcome again.
* **Subreddit → Stats:** Displays cumulative counts of sent messages, channel failures, and removed items skipped.
* **Subreddit → Validate keyword rules:** Parses the active YAML (local or wiki) and reports group/rule counts or exact syntax/schema errors.
* **Subreddit → Refresh wiki rules:** Clears the 10-minute Redis cache and immediately re-fetches and validates `wiki/welcomebot/rules`.
