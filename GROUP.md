# Keyword Welcome Bot (Devvit Web, server-only)

Welcomes users on their **first post / first comment** (and optionally on every post/comment)
via **DM**, **Modmail** and/or a **sticky comment / reply**. The message is built from a template
plus **keyword-driven lines** defined in YAML. No custom post, no HTML: everything lives in
**App Settings** (Mod Tools → Installed Apps → Keyword Welcome Bot → Settings).

## Setup
```bash
npm install
npx devvit login
# set "dev": { "subreddit": "yourtestsub" } in devvit.json, or pass it on the CLI
npm run dev          # devvit playtest
npm run deploy       # build (vite) + devvit upload
```
Give the app account mod permissions (posts + mail) so it can sticky comments and send modmail.

## How a message is built
1. Pick the template for the channel (`dmMessage` / `modmailMessage` / `commentMessage`, blank = `sharedMessage`).
2. Evaluate keyword groups for that event + channel.
3. Insert group output at `{{group:ID}}`, the rest at `{{keywords}}` (or append/prepend if the template has neither).
4. Fill variables, add footer.

### Template variables
`{{username}} {{subreddit}} {{title}} {{permalink}} {{event}} {{kind}} {{channel}} {{matched}} {{keywords}} {{group:ID}}`

### Conditional blocks (nestable)
```
{{#if first_post}}Thanks for your first post!{{else}}Welcome back!{{/if}}
{{#if comment}}...{{/if}}  {{#if dm}}...{{/if}}  {{#if group:state_subs}}...{{/if}}
{{#unless matched}}No extra tips for you today.{{/unless}}
```
Flags: `first_post first_comment every_post every_comment first every post comment dm modmail matched group:<id>`

## Where the keyword rules come from

| Settings → Keyword rules | Rules used |
|---|---|
| **Empty** (default) | Central wiki: `r/<Central rules wiki subreddit>/wiki/welcomebot/rules` (default **r/FreeThoughtIndia**) |
| **Filled** | This subreddit's settings only. The wiki is never read. |

- The wiki path is fixed: **`welcomebot/rules`**. Only that page is ever read.
- The page must be readable by the app account (wiki enabled, page not mod-only).
- The page can be plain YAML, YAML inside a ```` ```yaml ```` fence, or 4-space indented (Reddit code block).
- Fetched at most every 10 min (cached in Redis). If the wiki is unreachable, the last good copy is used.
- Mod menu → **Welcome Bot: refresh wiki rules** forces an immediate re-fetch + validation.
- The preview DM and "validate keyword rules" show which source is active.
- Starter wiki content: `subreddit-network-rules.yaml` in this repo.

## Subreddit-specific messages & keywords (one YAML for the whole network)

Messages can now live in the YAML too, so the central wiki can give every sub its own welcome.

```yaml
defaults:                      # network-wide message (optional)
  message: "Welcome u/{{username}} to r/{{subreddit}}!\n\n{{keywords}}"

groups:                        # shared groups, used everywhere...
  - id: politics_news
    not_in: [whitepillbharat]  # ...except here (also: only_in: [a, b])
    rules: [...]

subreddits:
  whitepillbharat:             # case / "r/" prefix don't matter
    message: "Namaste u/{{username}}! r/{{subreddit}} is for positive news only.\n\n{{keywords}}"
    dm_message: "..."          # optional per-channel: dm_message / modmail_message / comment_message
    dm_subject: "Good vibes only, u/{{username}}"
    modmail_subject: "..."
    footer: "..."
    disable_groups: [interest_subs]   # drop shared groups by id
    groups:                       # extra groups only for this sub (same id = replaces the shared one)
      - id: positive
        prefix: "You may also like "
        rules:
          - keywords: [isro, achievement, gdp]
            text: r/celebratingindia
    # replace_groups: true        # ignore ALL shared groups, use only these

  "celebratingindia, indiavibes":  # comma-separated key = same block for several subs
    message: "..."
```

**Universal groups**: add `universal: true` to a top-level group and it runs in *every* sub, no matter what:
`disable_groups`, `replace_groups`, same-id sub groups and `only_in`/`not_in` can't touch it (validation rejects attempts).
Plain top-level groups are shared by default but subs may opt out; universal ones are enforced.

```yaml
groups:
  - id: network
    universal: true
    ...
```

Message precedence, highest first: **`subreddits.<sub>` → `defaults` → App Settings**.
Per channel: `<channel>_message` beats `message` at the same level. Subjects and footer follow the same order.
Unknown keys (typos like `mesage`) are rejected when the YAML is validated.

## Keyword rules YAML
```yaml
options:
  match: word            # word (whole word, unicode aware) | substring
  case_sensitive: false

groups:
  # "Consider posting in r/haryana or r/rajasthan."
  - id: state_subs
    events: [first_post, every_post]       # default: all four events
    channels: [dm, modmail, comment]       # default: all
    match_in: [title, body]                # title, body, flair, url, post_title (parent post title for comments)
    mode: all                              # all = every matching rule, first = only the first match
    format: inline                         # inline | bullets | numbered | lines
    prefix: "Consider posting in "
    separator: ", "
    last_separator: " or "
    suffix: "."
    rules:
      - keywords: [haryana, gurugram, gurgaon, हरियाणा]
        text: r/haryana
      - keywords: [rajasthan, jaipur, "jodh*"]     # * = wildcard
        text: r/rajasthan

  - id: guidelines
    channels: [dm, modmail]                # keep these out of the public comment
    format: bullets
    header: "**A few reminders for this topic:**"
    rules:
      - any: [election, vote, voting]
        none: [satire]                     # skip if any of these appear
        text: "No vote brigading or link-sharing to polls."
      - all: [rumour, whatsapp]            # ALL must appear
        text: "Unverified forwards need a source."
      - regex: ["\\bmeme(s)?\\b"]
        flair: [Shitpost]                  # also require this post flair
        text: "Memes are only allowed on weekends."
      - keywords: [abuse, slur, gali]
        min_hits: 2                        # need 2 different keywords
        events: [first_comment, every_comment]
        text: "Keep it civil, Rule 1 is enforced strictly."

  - id: flair_tip
    events: [first_post]
    channels: [comment]
    match_in: [flair]
    fallback: "Tip: add a flair next time so people can find your post."   # used when no rule matched
    rules:
      - regex: ["."]                        # any flair at all
        text: "Thanks for flairing your post!"
```
Keyword forms: plain word/phrase, `*` wildcard, `re:<regex>` raw regex. Per rule you can narrow with
`events:` and `channels:`. The rules box is validated on save; if bad YAML somehow gets through, the bot
still sends the base message and the preview menu shows the error.

## Settings cheat sheet
| Setting | What it does |
|---|---|
| First post / first comment actions | Channels used for first-timers (DM, Modmail, Comment) |
| Every post / every comment actions | Channels for everyone else (keyword-triggered automations) |
| Require match (first / every) | Only fire if a keyword group matched for that channel |
| What counts as first | Separate first post & first comment, or first contribution of any kind |
| History check | Looks at user's last 100 posts/comments so regulars aren't "welcomed" after install |
| Sticky / distinguish / lock | Bot comment behaviour |
| Delay minutes + skip if removed | Wait for AutoMod/mods, then skip removed content |
| Ignore mods / users / min account age | Filters |
| Dry run | Logs instead of sending |

## Mod menu
- **Post / comment → preview message**: DMs you every rendered variant for that item.
- **Post / comment → reset author's first-time status**.
- **Subreddit → stats** and **validate keyword rules**.

## Notes
- First-time state is stored in Redis per subreddit (`wb:seen:*`). Duplicate trigger deliveries are de-duped per item.
- A failing channel (user blocks PMs, etc.) doesn't stop the others; failures are counted in stats.
- The sticky comment only applies to posts; on comments the bot replies (sticky isn't possible on replies).


## Image OCR (thumbnail text)

Turn on **Image OCR** in settings. For posts, the bot OCRs the thumbnail
(`post.getEnrichedThumbnail()`) and the text becomes the `image` field for keyword matching.

- `image` is in the default `match_in` (`[title, body, image]`). If a group sets its own `match_in`, add `image` to it.
- OCR runs at send time (after **Send delay**), so a short delay (1 to 2 min) gives Reddit time to generate the thumbnail.
- Results are cached per post for 7 days. A missing thumbnail or a failed OCR isn't cached, so it can be retried later.
- Text below **OCR minimum confidence** is ignored. The bot also has a timeout and caps how many characters it uses.
- Template variable: `{{image_text}}`. The preview DM shows the OCR text.
- Stats: `ocr_ok`, `ocr_empty`, `ocr_no_thumbnail`, `ocr_low_confidence`, `ocr_failed`.
- **Engine:** paste your code into `src/server/ocr/engine.ts` (placeholder included). It must export `runOcr(url) → { text, confidence, ms }`.
