---
title: Lullabuy Privacy Policy
---

# Privacy policy – Lullabuy

Last updated: 20.12.2026

## The short version

- What you enter in Lullabuy stays **on your phone**. The one exception is an item you choose to share for votes: its name and card (an image showing the name, why you want it, your cheaper alternative and the time left, plus the price and photo if you leave them on) go to our vote server so friends can vote, and are deleted there when you decide, or after 30 days at the latest.
- There is **no account**, **no advertising**, **no analytics**, **no crash reporting** and **no tracking**.
- The app uses two online services: our **vote server**, only when you share a vote link, and **RevenueCat**, which handles in-app purchases (Lullabuy Pro).
- If device backups are on (iCloud, Google backup), your phone may include the app's data in **your own backups**. We have no access to them.
- You can **export** or **delete** all your data at any time in _Settings → Your data_.

## 1. Who is responsible

The controller for the processing described here is:

Xiaoran Yu
Kreuzstrasse 40
8008 Zurich
Switzerland
Email: wc26.supportdesk@gmail.com

Write to this address for any question about your data or to exercise your rights. We have not appointed a data protection officer because we are not required to (Art. 37 GDPR): we do not monitor people on a large scale or process special categories of data.

## 2. Data that stays on your phone

Lullabuy works offline. What you enter is saved in a database inside the app, on your phone only:

- **Items you are waiting on**: name, price and currency, why you want it, a cheaper alternative, category, a link if you add one, the waiting period and its dates, and your final decision (bought, skipped, waited longer) with an optional note.
- **Your answers**: gut-check votes, reflection answers, and the "do you regret it?" check.
- **Friends' votes**: their approve/disapprove vote, and the name and reason they chose to give, if any. Friends vote through a vote link; their votes are copied from the vote server to your phone (see section 4). Votes noted in earlier versions of the app stay on your phone.
- **Photos you choose** for an item. The app copies the photo into its own folder; it does not read the rest of your photo library.
- **Settings**: language, currency, theme, waiting-period thresholds, reminders, app lock, an optional hourly income (to show prices as hours of work), and a saved copy of your Pro status so Pro works offline.
- **Vote links you created**: the link and its secret key (see section 4).
- **Reminders** are scheduled by your phone's own notification system. They are not sent through any server.

Apart from vote links (section 4), **we never receive this data.** We cannot read it, recover it, or delete it for you, because it never leaves your phone through us.

Other ways data can leave your phone, always started by you:

- **Sharing.** When you share an image or text (for example, a card asking friends for their opinion, a monthly summary, or an export file), your phone's share sheet sends it to the app or person you pick. What happens next is governed by that app's terms.
- **Links.** If you open an item's saved link, your browser loads that web page.
- **Sharing into the app.** When you share a link or text from another app into Lullabuy, the app only reads the text you shared. It never loads the web page.
- **Device backups.** If backups are turned on in your phone (iCloud on iPhone, Google backup on Android), your phone may include the app's data in them. These backups are stored in your Apple or Google account, under their terms, and we have no access to them.
- **App lock.** If you turn on the app lock, Face ID, Touch ID or fingerprint checks are done by your phone's operating system. The app only learns whether unlocking succeeded; it never receives biometric data.

## 3. RevenueCat (in-app purchases)

Lullabuy Pro is sold through the App Store and Google Play. To check and restore purchases, the app uses **RevenueCat, Inc.** (USA), a service that verifies store receipts.

**When.** The app contacts RevenueCat when it starts, when you come back to it, and when you buy or restore Pro. This happens for every user, including people who never buy anything, so that a purchase made on another device or a renewal is recognised.

**What RevenueCat receives:**

- a **random anonymous ID** created on your phone when the app first connects (it is not linked to your name, email or Apple/Google account on our side);
- **purchase receipts and transaction information** from the App Store or Google Play (products bought, prices, dates, renewals, cancellations and refunds);
- **device and app information** needed to process the request: operating system and version, app version, language and store country, and your IP address, which every internet connection uses.

On iPhone, RevenueCat also receives the identifier for vendors (IDFV), a random ID that iOS gives each app maker for your device and that changes if you remove all of our apps. The app does not ask RevenueCat to collect advertising identifiers or other device identifiers, and does not send your name, your email, or anything you entered in the app.

**Legal basis.** Art. 6(1)(b) GDPR: this processing is necessary to sell you Pro and provide it (performance of a contract). Where you have not bought anything, the status check is based on our legitimate interest (Art. 6(1)(f) GDPR) in recognising purchases you have made, for example on another device.

**Transfer outside the EU.** RevenueCat processes this data on our behalf under its data processing addendum and stores it on Amazon Web Services servers in the United States. The transfer relies on the EU Standard Contractual Clauses (European Commission decision 2021/914), which are part of that addendum. RevenueCat's privacy policy: <https://www.revenuecat.com/privacy>.

**Payments** are handled entirely by Apple or Google. They receive your payment details as independent controllers under their own privacy policies; we never see them.

## 4. Vote links (optional)

When you tap _Share vote link_ on an item, the app creates a voting page for it on our vote server, which **Cloudflare, Inc.** (USA) runs for us. Nothing is sent before you tap it, and you can always share the card as an image instead.

**What the app sends:** the item's name, your app language, and the card image as you see it. The card shows the item's name, why you want it, your cheaper alternative if you entered one, and the time left; the price and photo appear only if you leave those switches on. The app does not send the category, the link, your gut checks, other items, or anything that identifies you. The server gives the app a random secret key for the link, which stays on your phone; only that key can read names and explanations or delete the page.

**What friends who open the link enter:** an approve or disapprove vote and, only if they want, a name and an explanation. Anyone who has the link can see the item's name, the card and the number of votes on each side, and apps that show link previews display the card too; names and explanations are shown only to you, in the app. So that a friend can change their vote instead of voting twice, the page stores a random identifier in a cookie in their browser for 31 days. This cookie is needed for the page to work and is not used for tracking; the server keeps only a one-way hash of it.

**Server logs.** Like any website, Cloudflare processes the IP address and browser details of each visit to deliver the page and protect it against abuse. We have not turned on Cloudflare's request logs (Workers Logs or Logpush), the vote server does not store IP addresses, and we use no analytics.

**Where and how long.** Polls, votes and card images are stored in Cloudflare's EU jurisdiction, in the European Union. Everything about a vote link (card, name, votes) is deleted when you decide on the item, when you delete it or use _Delete all my data_, and in any case 30 days after the link was created. If your phone is offline at that moment, the app deletes it as soon as it can.

**Legal basis.** For you: Art. 6(1)(b) GDPR, to provide the feature you asked for. For friends who vote: Art. 6(1)(f) GDPR, the legitimate interest in collecting opinions they choose to give; name and explanation are optional.

**Transfer outside the EU.** Cloudflare may process data in the United States, for example to deliver the page. It acts as our processor under its data processing addendum. Transfers rely on Cloudflare's certification under the EU–US Data Privacy Framework, and on the EU Standard Contractual Clauses in that addendum if the certification no longer applies. Cloudflare's privacy policy: <https://www.cloudflare.com/privacypolicy/>.

Friends who voted can ask us at wc26.supportdesk@gmail.com to delete their vote; please include the link.

## 5. No tracking

Lullabuy has no advertising, no analytics or crash-reporting tools, and no social media plugins. We do not track you across apps or websites, build profiles, or sell data. There is no automated decision-making about you.

## 6. How long data is kept

- **On your phone:** until you delete an item, use _Delete all my data_, or uninstall the app. Uninstalling removes the app's data from your phone; copies in your own device backups follow your backup settings.
- **On the vote server:** until you decide on the item (bought or skipped) or delete it, and at the latest 30 days after the vote link was created.
- **At RevenueCat:** for as long as we use RevenueCat to provide your purchases and restore them. You can ask us to delete it sooner (see section 8). If we stop using RevenueCat, it deletes the data within 60 days, and from its backups generally within a further 90 days.

## 7. Export and delete your data in the app

Open **Settings → Your data**:

- **Export my data** creates one file (JSON) with your items, votes, answers, reflections and settings. Photos and the secret keys of vote links are not included. You choose where it goes through your phone's share sheet (for example Files or email). Pro users can also export their items as a spreadsheet (CSV).
- **Delete all my data** permanently erases every item, vote, answer, photo, reminder and setting on your phone. This cannot be undone, so export first if you want a copy. It also deletes your vote links from the vote server, or as soon as your phone is back online. The app then starts as if newly installed.

_Delete all my data_ does not cancel a subscription or delete purchase records at RevenueCat, Apple or Google. Your Pro purchase can still be restored. To cancel a subscription, use _Settings → Manage subscription_ or your App Store / Google Play account.

## 8. Your rights

Under the GDPR and the Swiss Federal Act on Data Protection (FADP) you have the right to:

- **access** your data (Art. 15) and receive a copy in a portable format (Art. 20);
- have it **corrected** (Art. 16) or **erased** (Art. 17);
- **restrict** processing (Art. 18);
- **object** to processing based on legitimate interests (Art. 21).

For data on your phone, you can do all of this yourself in the app: view and edit items, export, and delete. For data held by RevenueCat, email us at wc26.supportdesk@gmail.com. Because we don't know who you are, please include the order or transaction number from your App Store or Google Play receipt (for Google Play it starts with "GPA."), so we can find the right record. We reply within one month.

## 9. Right to complain

You can complain to the Swiss Federal Data Protection and Information Commissioner (FDPIC), Feldeggweg 1, 3003 Bern, Switzerland, <https://www.edoeb.admin.ch/en>. If you live in the EU, you can also complain to a supervisory authority in the EU country where you live, work, or where you think the infringement took place (Art. 77 GDPR). A list of all EU authorities: <https://www.edpb.europa.eu/about-edpb/about-edpb/members_en>.

## 10. Security

Your data is protected by your phone's own security (screen lock and the operating system's storage encryption). You can add the app lock in Settings. Connections to RevenueCat and to the vote server are encrypted (HTTPS).

## 11. Children

Lullabuy is a general-audience app and does not knowingly collect data from children. In-app purchases are subject to the parental controls of the App Store and Google Play.

## 12. Changes

If we change how the app handles data, we will update this policy and the date at the top. If a change affects what leaves your phone, we will also say so in the app's release notes.


## 12. Changes

If we change how the app handles data, we will update this policy and the date at the top. If a change affects what leaves your phone, we will also say so in the app's release notes.

