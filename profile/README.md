<p align="center">
  <img alt="quick systems banner" src="https://raw.githubusercontent.com/quick-systems/.github/main/img/banner.png">
</p>

<h1 align="center">quick systems</h1>

<p align="center">
  <strong>Payment tooling for communities.</strong>
</p>

<p align="center">
  We build the boring half of selling online, so a Discord server, a Minecraft
  network or a plain website can take money without anyone writing a checkout
  flow from scratch.
</p>

<p align="center">
  <a href="https://kotelek.dev">kotelek.dev</a> &nbsp;&bull;&nbsp;
  <a href="https://discord.gg/HJJtYx3jJT">Discord</a>
</p>

---

## The products

<table>
<tr>
<td width="50%" valign="top">

### [quickpay](https://quickpay.kotelek.dev)

The payment layer for **Discord servers and websites**.

Members buy roles and digital goods with `/buy`, or a visitor clicks an
embedded checkout button on any page. Delivery is automatic: the bot grants the
role and DMs the buyer, and your own backend gets a signed webhook. Tips with
fundraising goals, role subscriptions, discount codes, product pages and, on Pro
and Network, affiliates are built in, each with a guided setup. The bot, the
buyer pages and the dashboard speak 19 languages.

</td>
<td width="50%" valign="top">

### [quickshop](https://quickshop.kotelek.dev)

A ready made **storefront for Minecraft servers**.

Create a shop, add items, share the link. A player buys a rank on the web and
the plugin runs the command in game a few seconds later. 23 themes, 19
languages, 13 currencies, custom domains, team invites by email or Discord
username, catalog import from Tebex and CraftingStore, and it handles proxy
networks.

</td>
</tr>
</table>

## How the money works

Every payment is created on the **seller's own Stripe account** using Connect
direct charges. Stripe takes its processing fee, we take a small application
fee (none on Network), and Stripe pays the remainder straight to the seller's
bank on its normal schedule.

We never hold a balance. There is no payout queue to wait on, no float, and no
custody risk. You are the merchant of record for your own sales.

## Plans

Start free. Lower fees as you grow. One plan covers both products.

| | Free | Pro | Network |
|---|---|---|---|
| Fee per sale | 5% | 1.5% | 0% |
| Price | Free | $12 a month | $29 a month |
| quickshop shops | 1 | 5 | Unlimited |
| quickpay Discord servers | 1 | 3 | Unlimited |
| quickpay websites | 1 | 5 | Unlimited |
| Team members | None | 3 | 15 |
| Sales charts | 30 days | 90 days | 365 days |
| Pro themes and a custom domain | | Yes | Yes |
| Priority support | | | Yes |

## Source code

The source of everything we build is public. Both products, the plugin, the bot
and the themes all live here in full. quickshop and minecraft-plugin are under
PolyForm Noncommercial: use the code for anything except making money. Every
server may run the plugin with quickshop, also one that earns money. quickpay and
quickpay-bot are proprietary, all rights reserved.

| Repo | What it is |
|---|---|
| [**quickshop**](https://github.com/quick-systems/quickshop) | The quickshop web app: storefronts, dashboard, and the delivery API the plugin talks to. |
| [**minecraft-plugin**](https://github.com/quick-systems/minecraft-plugin) | The in game half of quickshop. Polls the delivery API and runs the purchase commands on your server, proxy networks included. |
| [**quickshop-themes**](https://github.com/quick-systems/quickshop-themes) | Community themes for storefronts. A theme is a `theme.json` of design tokens plus optional, strictly checked CSS. See [SPEC.md](https://github.com/quick-systems/quickshop-themes/blob/main/SPEC.md), then open a PR. |
| [**quickpay**](https://github.com/quick-systems/quickpay) | The quickpay web app: Stripe Connect onboarding, hosted checkout, seller dashboard and outgoing webhooks. |
| [**quickpay-bot**](https://github.com/quick-systems/quickpay-bot) | The Discord half of quickpay. discord.js v14 with Components V2, handling `/buy`, role grants and buyer DMs. |
| [**quickpay-trailer**](https://github.com/quick-systems/quickpay-trailer) | The quickpay relaunch trailer, cut to the beat in Remotion from the product's own components. |
| [**quickshop-trailer**](https://github.com/quick-systems/quickshop-trailer) | The quickshop launch ads, ten films made in Remotion with the real storefront, dashboard and checkout components. |

## Contributing a theme

The lowest friction way to ship something here:

```
themes/
  your-theme-id/
    theme.json    # meta (name, author, version) and design tokens
    style.css     # may be empty; scope everything under .qs-store
```

Open a pull request against
[quickshop-themes](https://github.com/quick-systems/quickshop-themes), or build
the theme in quickshop's theme editor and submit it from there, which opens the
pull request for you. Merged themes sync into the app and become selectable on
every shop.

## Support

Questions, bugs and setup help all go to the
[Discord](https://discord.gg/HJJtYx3jJT). It is the fastest route to a human.

<p align="center">
  <sub>Built in Poland by <a href="https://kotelek.dev">xKotelek</a></sub>
</p>
