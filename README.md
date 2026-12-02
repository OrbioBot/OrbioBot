<div align="center">
  <img src="https://orbiobot.xyz/static/icons/orbiobot.png" alt="Orbiobot" width="84">
  <h1>Orbiobot</h1>
  <p><strong>One Discord bot and dashboard for creator alerts, live notifications, and role syncing.</strong></p>
  <p>
    <a href="https://orbiobot.xyz">Website</a> ·
    <a href="https://orbiobot.xyz/faq">FAQ</a> ·
    <a href="https://orbiobot.xyz/docs">Docs</a> ·
    <a href="https://orbiobot.xyz/dashboard/support">Support</a>
  </p>
</div>

Orbiobot is the successor to NotiFansly. It is a multi-platform creator notification bot that watches public creator profiles on Fansly, OnlyFans, and Fanfix, then sends clean, customizable alerts to Discord. Creators can also connect a Fansly account with a permissionless Management Session to sync follower and subscriber roles automatically.

If you are looking for a **Fansly Discord bot**, **OnlyFans Discord bot**, **Fanfix Discord bot**, or one creator alert bot that covers all three, Orbiobot keeps everything in a single dashboard instead of running separate tools for each platform.

## Supported platforms

| Platform | Post alerts | Live alerts | Creator role sync | Notes |
| --- | --- | --- | --- | --- |
| [Fansly](https://orbiobot.xyz/services/fansly) | Yes | Yes | Yes | Full Fansly support, including subscriber roles, tier roles, post backfill, custom formats, embed colors, and live images. |
| [OnlyFans](https://orbiobot.xyz/services/onlyfans) | Yes | Yes | No | Public post and live monitoring. Private feed restricted profiles can be added for live alerts only. |
| [Fanfix](https://orbiobot.xyz/services/fanfix) | Yes | No | No | Public post alerts from recent profile posts. Locked post media is not readable. |
| Patreon | Planned | Planned | Planned | Not available yet. Patreon support is on the roadmap. |

Automatic creator-side role syncing currently uses Fansly Management Sessions only. Public profiles on Fansly, OnlyFans, and Fanfix can be monitored without connecting an account on those platforms.

## Features

- **Post and live alerts in Discord.** Choose the server, channel, mention role, and message format for every creator.
- **Fansly role syncing.** Creators connect a Fansly Management Session with no permissions granted. Orbiobot claims it once, stores the resulting credential encrypted at rest, and syncs follower, subscriber, and tier roles on the server.
- **Multi-platform dashboard.** Manage Fansly, OnlyFans, and Fanfix creators from one account instead of juggling several bots.
- **Server claims.** The bot only operates in servers claimed through the dashboard by a user with Manage Server permission.
- **Delegated server mgrs.** A verified creator can grant a trusted Discord user access to role setup and sync controls for one server. Grants are explicit, expiring, audited, and revocable. Mgrs never see management tokens or raw fan data.
- **Creator personalization.** Custom post and live message formats, embed colors, and live images are available on paid plans.
- **Creator opt-out.** Creators can ask for their account to be blocked across the service, which removes their monitored entries and stops future alerts.
- **No desktop app required.** Server-side Fansly syncing replaces the old desktop workflow. The legacy NotiFansly desktop apps stop working with the transition.

## Plans

Billing is handled by Whop. All paid plans are billed monthly.

| Plan | Price | Included |
| --- | --- | --- |
| Free | $0 | 1 server, 1 active platform, and 5 creators total per server across all platforms. |
| Creator Sync | $5/mo | Fansly role syncing and notification personalization for a verified creator account. No extra servers, platforms, or creator slots. Works alongside Free or Full. |
| Full | $15/mo | 3 servers, every supported platform, 30 creators total per server across all platforms, role syncing, post backfill, and embed customization. |

Existing NotiFansly subscribers keep their current price for as long as their subscription stays active. Card payments stay with Whop. Crypto payments are not offered for new plans.

## Getting started

1. Open [orbiobot.xyz](https://orbiobot.xyz).
2. Sign in with Discord, or create an email and password account.
3. Invite the bot and claim your server with Manage Server permission.
4. Add Fansly, OnlyFans, or Fanfix creators and choose where alerts should go.
5. Creators can connect a Fansly Management Session from Settings to enable server-side role syncing.

## Moving from NotiFansly

Orbiobot imports the existing NotiFansly setup, including monitored creators, notification formats, embed colors, role mappings, and subscription state. Users sign in with the Discord account they used before, then re-claim their servers in the new dashboard so the bot becomes active again.

A few servers cannot be matched to an owner automatically and stay unclaimed until the right person claims them. This is intentional so the bot does not resume in a server without permission.

Public launch is planned for December 13, 2026. Until then, keep NotiFansly running and wait for the final cutover before relying on Orbiobot for live notifications.

## Repository layout

- `dashboard/` is the Go web app, dashboard, account system, billing integration, and admin tools.
- `orbio-bot/` is the Discord bot, poller, role syncing, and follow reconciler.
- `deploy/` contains Compose, secret, and deployment examples for running both services with an external Postgres database.
- Default deployment ports are loopback only: dashboard `8090`, bot `8091`, and reconciler `8092`.

For hosted use, go to [orbiobot.xyz](https://orbiobot.xyz). For self-hosting notes, see `deploy/README.md`.

## Documentation and support

- [Platform guides](https://orbiobot.xyz/docs)
- [Frequently asked questions](https://orbiobot.xyz/faq)
- [Fansly Discord notifications](https://orbiobot.xyz/services/fansly)
- [OnlyFans Discord notifications](https://orbiobot.xyz/services/onlyfans)
- [Fanfix Discord notifications](https://orbiobot.xyz/services/fanfix)
- [Support tickets](https://orbiobot.xyz/dashboard/support)
- Email: contact@orbiobot.xyz

## Disclaimer

Orbiobot is not affiliated with, endorsed by, or operated by Fansly, OnlyFans, Fanfix, Patreon, Discord, or Whop. All trademarks belong to their respective owners. Orbiobot monitors public or authorized information and does not bypass paywalls, access controls, or authentication protections.
