# Twitter/X — Hermes Agent Skill

Read, post, search, like, retweet, reply, quote, bookmark, and manage Direct Messages on X/Twitter.

## Installation

```bash
uv tool install git+https://github.com/Infatoshi/x-cli.git
```

## Cookie-Based MCP Auth (No API Keys)

Uses Safari browser session cookies. Cookies stored in Keychain:
- `twitter-auth-token` (account: hermes)
- `twitter-ct0` (account: hermes)

Extract with:
```bash
python3 extract_safari_cookies.py
```

## x-cli Commands

```bash
x-cli tweet get <url>
x-cli tweet post "hello"
x-cli tweet search "query" --max 20
x-cli user timeline openai --max 10
```

## Browser Fallback

If x-cli fails, use `browser_navigate` to the tweet URL + `browser_snapshot` to read.

## Optional Hermes Tweet Companion

For Hermes sessions that should use a native plugin route instead of local
cookies or browser fallback, install `hermes-tweet/SKILL.md` and enable the
Hermes Tweet plugin:

```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
rsync -a hermes-tweet/ ~/.hermes/skills/social-media/hermes-tweet/
```

Keep `XQUIK_API_KEY` in the Hermes runtime environment and keep writes gated by
`HERMES_TWEET_ENABLE_ACTIONS=true`.

## Known Issues

- **twikit 2.3.3 broken** (March 2026): Twitter changed JS bundle format. Fix:
  `pip install git+https://github.com/ryanstoic/twikit.git@fix/ondemand-regex-webpack-format`
- Cookies expire periodically — re-extract from Safari when auth fails

## Setup

Copy `SKILL.md` to `~/.hermes/skills/social-media/twitter/SKILL.md`.
