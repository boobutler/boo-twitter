# Boo Twitter

Hermes Agent skill for X/Twitter workflows through local `x-cli` commands.

## Native Hermes Tweet Companion

This repository also includes an optional Hermes Tweet companion skill for
Hermes sessions that need catalog-listed X/Twitter reads, monitors, extraction
jobs, or approved actions through Xquik.

```bash
hermes plugins install Xquik-dev/hermes-tweet --enable
mkdir -p ~/.hermes/skills/social-media/hermes-tweet
rsync -a hermes-tweet/ ~/.hermes/skills/social-media/hermes-tweet/
hermes tools list
```

Keep `XQUIK_API_KEY` in the Hermes runtime environment and keep writes disabled
unless the session explicitly enables `HERMES_TWEET_ENABLE_ACTIONS=true`.

Use Boo Twitter for local `x-cli` and cookie-based workflows. Use Hermes Tweet
when the session should stay on the native plugin route and avoid direct
browser-cookie handling.
