# GTM Hub – setup guide

## Files (all at the top level, no sub-folder)
- config.js            ← the ONLY file you normally edit
- index.html, sw.js, manifest.webmanifest, _headers, icons/ ← don't change
- _headers works on BOTH Netlify and Cloudflare Pages (no-cache for the app files)

## Netlify (main: gtm-hub-teachmint.netlify.app)
1. app.netlify.com → your project → Deploys.
2. Unzip gtm-hub-upload.zip and drag the unzipped FOLDER into the drop box.
3. Wait for "Published", open the app, press Ctrl + Shift + R.

## Cloudflare Pages (backup: gtm-hub-teachmint.pages.dev)
1. dash.cloudflare.com → Workers & Pages → gtm-hub-teachmint → Create deployment.
2. Upload gtm-hub-upload.zip as a FILE (do not unzip). index.html must show at the top level.
3. Deploy, open the app, press Ctrl + Shift + R.

## Check the update is live
Open <your address>/sw.js — line 2 must show the newest version (gtm-hub-v52 or later).

## Both addresses must be allowed (one time, already done)
- Code.gs → ALLOWED_ORIGINS lists the Netlify and the pages.dev address.
- Ruhi (Ollama on your PC): OLLAMA_ORIGINS lists both addresses.

## Install as an app
- Laptop (Chrome/Edge): click "Install app".
- Android (Chrome): tap "Install app".
- iPhone (Safari): Share → Add to Home Screen.

## What changed (v41): new Home page
- Removed from Home: Today at a glance (KPIs), Tables, Dashboard cards, and the Ask Ruhi card with its chips. Every module and dashboard is still in the sidebar and in Search (Ctrl K). On phones, the Tables and Dashboards tabs now open Search.
- Greeting: one compact row with a time-of-day icon, the date and time; Install app and Ask Ruhi stay on the right.
- Notices: compact rows with a Got it button. Acknowledged notices fold under "Show acknowledged". With sign-in on, notices come from the bridge actions `notices` and `ack` (not added to Code.gs yet), so Home shows "No notices right now" until then.
- Marketing collaterals: from `config.collateral`, each with Open and Share on WhatsApp, plus a card for the whole Drive folder.
- Home no longer calls `home_kpis`, so it opens without waiting for data.

## What changed (v42)
- Home: a "Competitor analysis" button next to Ask Ruhi, with the same spinning ring and a podium icon (the flag waves on hover). It shows only for people who can open the Competitor analysis dashboard (Id `compete` in the Dashboards tab) and opens it inside GTM Hub.

## What changed (v43): Home and sidebar redesign, phase 1
- Greeting: drawn time-of-day icon (sun, sun with cloud, sunset, moon) and the first two words of the name from the Users tab.
- Top right: Competitor analysis, Ask Ruhi (sparkle icon), profile and Log out (power icon). Install app moved into the profile menu.
- Log out ends GTM Hub on this device and shows the sign-in screen; the Google account stays signed in.
- Sidebar: outline icons in each item's colour; the open item fills with the Ruhi gradient. Ask Ruhi and the user card are no longer in the sidebar.
- Home is always the landing page (the last dashboard is no longer reopened).
- Notices sit in a window with tabs; marketing collaterals are a compact list on the right.
- Dashboards with "New tab" ticked in the Admin Sheet (column "New tab") open in a new browser tab. Needs the one-line Code.gs change in bootstrap_.

## What changed (v44): Home feed, phase 2
- The Home window has three tabs: Notices, Product Updates and Announcements. The tab badge shows notices to acknowledge or posts not seen yet.
- Product Updates and Announcements come from the Feed tab in the Admin Sheet (Feed.gs). Each post has Like, Comment and Query.
- A query is Open until an Admin replies, then Answered. Admins can hide comments.
- With sign-in off, posts come from config.feed and likes and comments stay on the page (demo only).

## What changed (v45): alerts for new posts
- "Turn on alerts" in the Home window asks the browser for notification permission.
- While GTM Hub is open, it checks every 3 minutes for new Notices, Product Updates and Announcements.
- On screen: a small message. In another tab or minimised: a system notification; clicking it opens that tab on Home.
- Nothing arrives when GTM Hub is fully closed (that needs push, a later phase). iPhone: only when installed to the Home Screen.

## What changed (v46)
- Outline icons for Product Pricing (price tag) and Demand Vs Supply (balance scale).

## What changed (v47): phone bottom bar and Menu dialer
- Phones only (below 900px wide). Laptop and tablet are unchanged.
- Dark bar with 5 line icons: Home, Search, Ruhi (raised, same icon), Chats, Menu. The open icon turns solid and gets a dot that cycles cobalt, aqua and lilac.
- Tap animations: Home shakes, Search tilts, Ruhi pops, Chats dots hop, Menu squares rotate.
- Chats: icon only for now; in-app messages come in a later phase.
- Menu: a round dialer opens from the bottom-right corner with every module and dashboard (modules first). Tap an option, or drag along the arc to spin. Hold Menu (or swipe up from it), slide to an option and let go.
- The bar and the dialer sit above the iPhone home line and the Android navigation bar.

## What changed (v48): light bottom bar and smoother dialer
- Bar and dialer now use the light theme (white glass), matching the rest of GTM Hub.
- Dialer face: light rings, a soft coloured centre with the option name, and tick marks that turn as you spin.
- Tick sound and a light buzz (Android) for each step while spinning or sliding.
- A quick tap on Menu opens the dialer at once (it was closing straight away before). Hold to slide now starts after 0.18 s.
- Smoother movement: options move with transforms, glide a little after you let go and settle on the nearest step.

## What changed (v49): smoother dialer, new bar order
- Bar: Home, Search, Competitor analysis (raised, podium icon), Ask Ruhi (sparkle), Menu. Chats is removed for now.
- Competitor analysis opens only for people who can open the dashboard with Id `compete`; for others it shows faded.
- Dialer centre: a Menu button (tap it to close) with the name of the option under your thumb above it.
- Smoother dialer: the whole ring turns as one layer, at most one update per screen frame, no blur; a flick keeps spinning and slows down, then settles on the nearest option.

## What changed (v50): endless dialer and phone Back button
- Dialer is an endless loop: after the last option the first comes again. Spin is freer (a flick turns longer, then settles on an option).
- Dialer options: modules, dashboards, Notices, Product Updates, Announcements (open Home on that tab), and the brochures from config.collateral (open in a new tab).
- Phone Back button: closes the dialer first; in a module or dashboard it returns to Home; on Home it asks "Exit GTM Hub?" (Stay / Exit). Two quick Backs in a module = Home, then the exit question.
- Exit: the app closes where the phone allows it; otherwise it asks you to press Back once more, which closes it.
- Opening one dashboard from another replaces it in the history, so Back always returns to Home.

## What changed (v51)
- Home window tabs follow the Access tab column "Home tabs" (ADMIN sees all). Works once Access v2 is on for the person.

## What changed (v52)
- Feed posts show a picture (GIF too) and a video from the Feed tab columns Image and Video: Google Drive, YouTube or a direct file link.
