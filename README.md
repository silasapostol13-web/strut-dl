# strut-dl

The redirect page that gets Instagram and TikTok users to the App Store — and the
experiment that found the one way to do it.

**Live:** used as the link in bio for [Strut](https://apps.apple.com/us/app/strut-walk-more-scroll-less/id6761438303).

## The problem

Social apps open links in an in-app WebView, not Safari. Inside that WebView an
`apps.apple.com` link is a dead end: Apple 302-redirects it to the `itms-appss://`
scheme, the WebView has no handler for a scheme it doesn't own, and the user gets a
blank page. No error, no fallback — the tap just does nothing.

Every install coming from a bio link was being silently dropped.

## The finding

The only reliable escape is a **genuine user tap on a native-scheme anchor**. It cannot
be triggered by script, a redirect, or an automatic navigation — iOS requires the tap to
be user-initiated. That is the whole mechanism, and it's what this page is built around:

- **Safari, Chrome, desktop** — redirected straight to the App Store. The page never renders.
- **Instagram, TikTok, Snapchat, Facebook on iOS** — one tap on an `itms-apps://` anchor.
- **Android** — an "iPhone only" notice.

> ⚠️ Do **not** add an `x-safari-https://` escape. It has been dead in Instagram since
> 2026-03-03 ([shalanah/inapp-debugger#16](https://github.com/shalanah/inapp-debugger/issues/16)).

## How it was worked out

None of this is documented by Apple or by the social platforms, so it was determined
empirically — on a real iPhone, inside the real Instagram browser, one variable at a
time. Each round is preserved here rather than deleted, so the reasoning is auditable:

| Round | Question it isolated |
|---|---|
| [`t/`](t/), [`t2/`](t2/) | Which schemes survive at all, using stock apps only |
| [`t3/`](t3/) | Do the results hold across a reload, or was it session state? |
| [`t4/`](t4/) | Is the behaviour caused by the *scheme* or by the *destination*? |
| [`t5/`](t5/) | When Safari opens, does it navigate to the URL or run a search? |
| [`t6/`](t6/) | Did Safari actually arrive, or did it only appear to? |

Four schemes were tested across the rounds — `x-web-search://`, `itms-apps://`,
`https://`, and `x-safari-https://` — because "it opened something" is not the same as
"it arrived at the App Store," and rounds 5 and 6 exist specifically to tell those apart.

## Layout

```
index.html    the live redirect page
go/           tap-through step
land/         success confirmation
preview/      full-page preview
t/ … t6/      preserved experiment rounds (noindex)
```

## Why it's public

The finding is useful to anyone shipping an iOS app who markets through social — the
failure is silent, so most people never learn they're losing installs to it. The
experiment rounds are kept intact so the conclusion can be checked rather than taken
on faith.
