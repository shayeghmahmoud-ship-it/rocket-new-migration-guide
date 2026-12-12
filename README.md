# Rocket.new closes on December 31, 2026 — move your app before it goes dark

Rocket.new has announced its shutdown. Building stopped on December 5, 2026, and the platform closes on **December 31, 2026**. When it closes, hosted sites and custom domains go offline. Your app's data lives in your own Supabase project — that part survives. This guide collects the documented facts and the exact steps to move an app to hosting you own.

Full guide with deadlines: https://gateanchor.com/migrate-from-rocket-new

## What exactly dies on December 31

- Your hosted site/app and its custom domain go offline.
- Any resource loaded from Rocket's own domains dies with it — including AI-generated images served from `img.rocket.new` and AI function URLs configured in your app's `env.json` (Rocket's own mobile guide confirms a new app version must be published after re-hosting those endpoints).
- The real values of your API keys and secrets. The export ZIP contains only **placeholder values** — the real values are visible only in Rocket's Settings → Environment panel, and only until the platform closes.

## The steps

1. **Copy your real values today.** Settings → Environment: save every real key value somewhere safe. After December 31 they are unrecoverable.
2. **Back up your data.** Export your full Supabase database (schema + rows), not just the code.
3. **Export your code** (paid plans) and keep the ZIP. Free-plan users cannot export — ask Rocket support in writing for your project, and see https://gateanchor.com/rocket-free-plan-rescue if they cannot send it.
4. **Re-host everything Rocket served**: download any `img.rocket.new` images into your own storage; re-host AI endpoints on your own accounts and ship an updated build.
5. **Deploy on your own accounts** and test the money flows (sign-in, payments, emails) end to end before the deadline.

## Check your own app in seconds

Free checker — paste your app's address and see whether it still depends on Rocket hosting or resources: https://gateanchor.com/will-my-app-die

## If you would rather have it done for you

GateAnchor (Gate Nations LLC, Mississippi, USA) moves apps off closing platforms onto accounts the owner controls: fixed prices published ($199 / $399), a free written audit before any payment, and a full refund if we cannot make your app run. https://gateanchor.com/rocket-new-migration-service
