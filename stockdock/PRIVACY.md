# Privacy Policy — StockDock

**Last updated: December 9, 2026**

## Overview

StockDock ("the App") is developed by Simone Ruggiero and is available for iPhone and Mac. This Privacy Policy explains how your information is handled when you use the App.

## Data Collection

**StockDock does not collect, store, or share any personal data.** There is no account and no sign-in. The App sends us nothing about you or your portfolio. The only request it makes to our website is described under "Updates and Year in Review (Mac)".

Your watchlist, portfolios, holdings, price alerts, snapshots and settings are stored **on your device**, in the App's own storage. On iPhone, deleting the App removes them. On Mac they are kept in `~/Library/Application Support/StockDock/data.json`: to delete everything, quit the App, delete it from `/Applications` and remove `~/Library/Application Support/StockDock`.

## Optional iCloud Sync

You can turn on **Sync with iCloud** (off by default) to keep the iPhone and Mac versions in sync. When it is on, your watchlist, portfolios, holdings and settings (including the Discord/Slack webhook URL, if you set one) are stored in **your own private iCloud database** through Apple's CloudKit, under your Apple Account. We cannot see or access this data: it is governed by [Apple's privacy policy](https://www.apple.com/legal/privacy/). Price alerts and snapshots stay on each device.

Turning sync off stops it on that device and keeps your data there. To delete the copy in iCloud, open Settings on your iPhone → your name → iCloud → Manage Storage (or System Settings → Apple Account → iCloud → Manage on Mac) and delete the StockDock data.

## Market Data

To show quotes, live prices, charts, search results and currency exchange rates, the App requests market data directly from **Yahoo Finance** (`query1.finance.yahoo.com`, `query2.finance.yahoo.com`, `streamer.finance.yahoo.com`). Each request contains the ticker symbols or currency codes you are looking at and, as with any web request, your IP address. It contains no identifier of you or of your portfolio: Yahoo cannot see how many shares you hold or what the positions are worth. See the [Yahoo Privacy Policy](https://legal.yahoo.com/us/en/yahoo/privacy/index.html).

If you enable the news tab, headlines are fetched from the same Yahoo Finance search endpoint.

On Mac, if you turn on overnight and weekend prices (off by default), the App also requests prices from the public **Hyperliquid** API (`api.hyperliquid.xyz`). As with any web request, Hyperliquid sees your IP address and which markets are requested. It does not receive how many shares you hold or what your positions are worth.

## Updates and Year in Review (Mac)

The Mac version checks for updates by downloading its public update feed from GitHub (`raw.githubusercontent.com`). At launch and about every 15 minutes it also asks our website (`stockdockapp.com`, hosted by Cloudflare) whether to show the year in review. As with any web request, Cloudflare sees your IP address and technical request data, such as the app name and version. The App adds no identifier and sends no information about your portfolio. The year in review itself is created on your Mac and leaves it only if you copy, save or share it.

## Notifications

Price and portfolio alerts are evaluated on your device and delivered as **local notifications**. We do not send push notifications from any server.

### Optional Discord / Slack mirroring
You can optionally enter a Discord or Slack webhook URL to mirror your alerts to a channel of your choice. If you do, the App posts the alert text (symbol, price, threshold) directly from your device to the URL you provided. The webhook URL is stored on your device (and in your private iCloud, if you turn on iCloud Sync); we never see it, and the feature is off unless you turn it on.

## What the App Does NOT Do

- No analytics, crash-reporting or usage-tracking SDKs
- No advertising identifiers (no IDFA) and no cross-app tracking
- No account, and your portfolios are never sent to our servers (the optional iCloud Sync uses your own iCloud)
- No selling or sharing of data with third parties

## In-App Purchases

StockDock is free and contains no in-app purchases or subscriptions.

## Not Investment Advice

StockDock displays market data for information only. It is not investment advice, and quotes may be delayed or inaccurate.

## Children's Privacy

The App does not knowingly collect data from children under 13.

## Changes

We may update this Privacy Policy from time to time. Changes will be reflected in the "Last updated" date above.

## Contact

**simone.ruggiero97@gmail.com**

Data controller: Simone Ruggiero, Naples, Italy.
