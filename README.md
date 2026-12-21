# Libre Glucose — Noctalia bar widget

Compact FreeStyle Libre readout for the [Noctalia](https://noctalia.dev) v5 bar:
current glucose + the sensor's own trend arrow, coloured by range, grey when data is lost.
Data comes from LibreLinkUp (unofficial API, same as LibreLinkUpDesktop / pylibrelinkup).

| Reading (mmol/L) | Colour |
|---|---|
| < 3.9 | red |
| 3.9 – 9.9 | green |
| 10.0 – 12.9 | yellow |
| ≥ 13.0 | orange |
| reading older than 10 min, or 3 failed polls in a row | grey (last value kept) |

All thresholds, colours, units (mmol/L or mg/dL), colour style (text or background),
poll interval and stale timeout are in **Settings → Plugins → Libre Glucose**.

## Files

- `plugin.toml` — manifest and settings schema
- `service.luau` — headless fetcher (login, token cache, polling, backoff); publishes `glucose` state
- `widget.luau` — bar widget rendering that state
- `translations/en.json` — setting labels

## Install (development)

```sh
ln -sfn ~/Projects/noctalia-GC-widget ~/.local/share/noctalia/plugins/libre-glucose
noctalia msg plugins enable frigaut/libre-glucose
```

Store the LibreLinkUp password in your Secret Service keyring (GNOME Keyring, KWallet,
KeePassXC…); `secret-tool` (libsecret) prompts for it without echo:

```sh
secret-tool store --label="LibreLinkUp" service librelinkup account you@example.com
```

Then add the **Libre Glucose** widget to a bar (Settings → Bar → add widget) and enter the
same email in the plugin settings. `.luau` edits hot-reload; manifest
edits apply on the next config reload.

## Behaviour notes

- The login token is cached in the plugin data dir (`session.json`, mode 0600) and reused
  until it expires, so the service does not log in on every poll.
- The password is never stored in a file: it is read from the keyring with `secret-tool lookup`
  only when a (re)login is needed. After changing it in the keyring, click the widget to retry.
- A rejected login, or a pending Terms-of-Use / Privacy-Policy acceptance in the app, **pauses
  automatic retries** (to avoid locking the account). Fix the settings or click the widget to retry.
- Network/API errors back off exponentially (up to 15 min); HTTP 429 waits at least 5 min.
- Left click forces a refresh (throttled to once per 10 s). Middle click opens widget settings.

## Debugging

```sh
grep libre-glucose ~/.cache/noctalia/noctalia.log | tail
noctalia msg plugin frigaut/libre-glucose:fetcher all refresh   # force a poll
noctalia msg plugin frigaut/libre-glucose:fetcher all logout    # drop cached token
```
