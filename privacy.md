# Privacy Policy

**Atlas Finance** (the iPhone app and its widgets)
**Effective date:** December 28, 2026
**Replaces:** the policy dated April 11, 2026

## Who we are

Atlas Finance is made by Pomona App Studio LLC. In this policy, "we" and "us" mean Pomona App Studio LLC. The policy covers the Atlas Finance app for iPhone, its home-screen widgets, and the servers the app connects to.

## The short version

- You don't create an account. The app gives your copy of the app a random, anonymous ID. That ID doesn't include your name, email address or Apple ID.
- We record how the app is used: screens opened, buttons tapped, what you type in search boxes, and errors. We use Google Analytics for Firebase and Mixpanel for this. In Mixpanel, these records are tied to your anonymous ID, so we can follow one copy of the app's activity over time. We don't use them for advertising, and we don't track you across other companies' apps or websites.
- When you use Ask Atlas, the text of your question (typed or spoken) goes to Anthropic, whose Claude model writes the answer. Please don't put personal details in your questions.
- The ticker symbols on your Portfolio tab are stored on our servers under your anonymous ID.
- We don't sell your information, and the app has no ads.

## What we collect and why

### Your anonymous ID

The first time you open the app, it signs in to Firebase Authentication (a Google service) without asking you for anything. This creates a random user ID. We use it to store your Portfolio list, to protect our servers from abuse, and in Mixpanel to tell one copy of the app from another.

### Your Portfolio list

When you add or remove a symbol on the Portfolio tab, or pick starter symbols during setup, the app saves your list of ticker symbols on our servers (Google Cloud Firestore) under your anonymous ID. The app doesn't ask for the number of shares you own, what you paid, or any account balance.

To show prices for your symbols, our server asks our market data provider, Finnhub, for quotes. That request contains the symbols only, not your ID.

### Ask Atlas

When you ask a question, the app sends it to our server. The server adds current market data and passes your question to Anthropic's Claude model, and the answer comes back to the app.

- **What Anthropic receives:** the text of your question and the market data. It doesn't receive your ID, name, email address or device details.
- **What we keep:** nothing. We don't store your questions or the answers on our servers, and we don't write them to our logs. On your iPhone, they stay in the app's memory until the app is closed. They aren't saved to your iPhone's storage.
- **What Anthropic keeps:** Anthropic handles your question under its commercial terms. It doesn't train its models on this content, and it deletes it after a limited period. It may keep a request longer if the request is flagged as breaking its usage policy, or if the law requires it.
- **What we record about it:** that a question was sent, where it came from (typed, spoken, a suggested question, or the button on a stock's page), its length in characters, whether an answer arrived, how long the answer took, and the type of error if it failed. We never record the text of the question.
- **Speaking instead of typing:** the first time you open Ask Atlas, iOS asks you to allow speech recognition, and the first time you tap the microphone, it asks for microphone access. You can say no and still type. Apple's speech recognition turns your speech into text, and it may send the audio to Apple to do so. Apple's privacy policy covers that. We don't receive any audio, only the text, and only when you send the question.

### How the app is used (analytics)

We use Google Analytics for Firebase (Google) and Mixpanel to learn which features people use and what goes wrong. The app sends:

- **Events:** for example, the app was opened or sent to the background, a screen or tab was viewed, a digest section was read (with its edition and its position in the digest), a card, stock or chart range was tapped, a symbol was added or removed, a calendar event was saved, notifications were switched on or off, a setting was changed, a link was followed, or data failed to load (we record only the type of error).
- **Text you type in search boxes:** the first 50 characters of searches in Markets, the heatmaps, the calendar and Add Holding.
- **Links you open:** the name of the news source when you open an article from the app (not the article's address).
- **Details about your use:** app version, how many times you've opened the app, how long each visit lasted, how many symbols you follow, your chosen background, your preferred digest edition, and, during setup, your iPhone's region setting (for example "US").
- **Device details these tools collect automatically:** device model, iOS version, screen size, language, and an approximate location (country, region and city) that Google and Mixpanel work out from your IP address.

In Mixpanel, these records are tied to your anonymous ID and to a random device ID that Mixpanel creates. In Google Analytics, they are tied to an app-instance ID that Google creates. We don't send your anonymous ID to Google Analytics.

The app doesn't use Apple's advertising identifier (IDFA) and doesn't ask to track you.

### Crash reports

If the app crashes, Firebase Crashlytics (Google) sends us a crash report. A report contains the technical details of the crash, your device model, iOS version, app version and a random installation ID. It doesn't contain your anonymous ID.

### Notifications

- **Morning Brief:** if you turn it on (during setup or in Settings), iOS asks for permission. The app then registers with Apple's push notification service and with Firebase Cloud Messaging (Google), and joins a single "daily brief" list. Google receives a push token for your device. Everyone on the list gets the same notification; we don't send notifications that are personal to you.
- **Event reminders:** when you save a calendar event, the reminder is scheduled on your iPhone. Saved events stay on your iPhone.

### Feedback and the survey

If you send feedback (Settings > Send Feedback) or take the survey (Settings > Take Our Survey), we store your answers in Google Cloud Firestore, together with your app version, device model, iOS version and anonymous ID.

- The feedback form has an optional email field. If you fill it in, we use your address only to reply to you.
- The survey asks for ratings, what you would pay per month, and an optional suggestion.

### Keeping our servers secure (App Check)

Each request the app makes to our servers carries a Firebase App Check token. To get one, the app uses Apple's App Attest or DeviceCheck, which confirm that the request comes from a genuine copy of the app on a real Apple device. This doesn't give us any personal information.

### Server logs

Our servers run on Google Cloud. As with most online services, Google Cloud logs each request the app makes. A log entry records the IP address, the time, the app and device type, and the address requested. For some requests, that address includes your anonymous ID, a search term, or the symbols you looked up. We keep these logs for 30 days and use them only to run the service and fix problems.

### Market data

Prices, news, calendars and country data come from other companies, including Finnhub, FRED, CoinGecko, Frankfurter (European Central Bank rates), the World Bank and ForexFactory. The app never contacts these providers itself. When you search for a ticker or open a stock, our server sends the search term or symbol to Finnhub, without anything that identifies you. The other providers receive nothing from or about you.

### Kept only on your iPhone

The following stay on your iPhone and are deleted when you delete the app:

- the names of the holdings on your Portfolio tab
- your saved calendar events
- your settings: background, Morning Brief choice, whether you've finished setup, and how many times you've opened the app
- the data shown in the widgets

### If you signed in on an earlier version

Versions of the app before 1.0.1 (April 2026) let you sign in with Apple, Google or a link sent by email. The current app doesn't. If you signed in back then:

- Firebase Authentication still holds the name and email address the sign-in gave us.
- Versions before 1.6 also sent that name and email address to Mixpanel with your user ID, and attached them to feedback and survey answers. Version 1.6 stopped both.

Email us if you want them removed (see "Deleting your data" below).

### App ratings and links out of the app

On your second launch, the app may show Apple's standard prompt to rate the app; Apple handles it. Links in the app open outside it: news sources, and our sister app, Atlas: Global Intelligence, on the App Store. Those sites have their own privacy policies. We only record that a link was tapped (see "How the app is used" above).

## What we don't collect

- your precise location (the app doesn't use Location Services)
- your contacts, photos or health data
- payment or bank details (the app has no purchases)
- Apple's advertising identifier (IDFA)
- recordings of your voice

## Who we share it with

We share information only with the companies that run parts of the service for us:

| Company | What it receives | Why |
| --- | --- | --- |
| **Google**: Firebase Authentication, Cloud Firestore, Cloud Functions, App Check, Cloud Messaging, Crashlytics, Google Analytics for Firebase, and Google Cloud hosting | Your anonymous ID, Portfolio symbols, feedback and survey answers, push token, crash reports, analytics events, server logs | To run the app's servers, notifications, crash reports and analytics |
| **Mixpanel** | Analytics events with your anonymous ID and Mixpanel's random device ID; an approximate location worked out from your IP address | Analytics |
| **Anthropic** | The text of your Ask Atlas questions | To write the Ask Atlas answers |
| **Apple** | App Attest and DeviceCheck requests; push notifications; your speech, if you use the microphone | Security, notifications, voice input |
| **Finnhub** | Search terms and symbols, sent by our server without anything that identifies you | Market data |

Each company handles the information under its own privacy policy: [Google](https://policies.google.com/privacy) and [Firebase](https://firebase.google.com/support/privacy), [Mixpanel](https://mixpanel.com/legal/privacy-policy/), [Anthropic](https://www.anthropic.com/legal/privacy) and [Apple](https://www.apple.com/legal/privacy/).

We don't sell personal information, and we don't share it for advertising based on your activity in other apps or websites.

We may also disclose information when the law requires it, to protect people's safety or our rights, or to a buyer if the business is sold.

## AI-generated content

The digests, news summaries and other market writing in the app are written by AI from public market data and news: by Anthropic's Claude, and by Google's Gemini for sorting news items and for the private-markets summary. No information about you goes into them, and everyone sees the same content.

## How long we keep it

| Information | How long |
| --- | --- |
| Your anonymous ID and Portfolio symbols | Until you delete them (Settings > Privacy > Delete my data) or ask us to. |
| Feedback and survey answers | Until we delete them. There is no automatic deletion yet. |
| Ask Atlas questions and answers | We don't keep them. Anthropic keeps them for a limited period (see "Ask Atlas"). |
| Google Analytics events | For the retention period set in our Google Analytics account (Google allows 2 to 14 months). |
| Mixpanel events and profiles | Until we delete them, or you ask us to. |
| Crash reports | 90 days |
| Server logs | 30 days |
| Push token | Until you turn off Morning Brief or delete the app. Google also retires tokens that aren't used. |

## Your choices

- **Morning Brief notifications:** switch them on or off in the app (Settings > Morning Brief), or in iOS Settings > Notifications > Atlas Finance.
- **Microphone and speech recognition:** the app asks for both only when you tap the microphone in Ask Atlas. You can change your answers in iOS Settings.
- **Analytics:** turn off Settings > Privacy > "Share anonymous usage analytics" in the app to stop sending usage events to Mixpanel and Google Analytics. Crash reports are not affected. (The iOS setting "Share With App Developers" controls only what Apple shares with us.)
- **Deleting the app:** this removes everything kept only on your iPhone. It doesn't remove what is stored on our servers (see below).

## Deleting your data

You can delete your data in the app: Settings > Privacy > Delete my data. This deletes your anonymous ID and, on our servers, your Portfolio list and any feedback or survey answers stored under it, clears the Portfolio and saved events on your iPhone, and starts a new anonymous ID. Analytics already held by Mixpanel and Google aren't deleted by the button; email us to have them deleted.

You can also email daniel@pomonaappstudio.com with the subject "Delete my data". Because the app doesn't know who you are, tell us something that helps us find your data, such as the email address you used in a feedback message and roughly when you sent it. We will then delete the feedback and survey answers we can find, and any Mixpanel profile they lead us to. If you signed in on an earlier version, we will delete your sign-in. When a sign-in or anonymous ID is deleted, our server automatically erases the Portfolio list and any feedback or survey answers stored under that ID.

Your Portfolio list and analytics are stored under a random ID that we can't connect to an email address. Unless you can give us something that identifies them, we may not be able to find them.

## Your rights

Depending on where you live, you may have the right to:

- ask for a copy of the personal information we hold about you
- correct it
- delete it
- object to or limit how we use it
- withdraw any consent you gave
- complain to your data protection authority

To use any of these rights, email us. We'll reply within one month.

## Security

- All traffic between the app and our servers is encrypted (HTTPS).
- Every request must carry a valid App Check token.
- Firebase stores the app's sign-in tokens in the iOS Keychain.
- The app can't read our database directly. It goes through our servers, and the Portfolio service checks the app's sign-in token.

No system is perfectly secure, but we work to protect the information we hold.

## International transfers

Our servers and database are in the United States (Google Cloud, region us-central1; Cloud Firestore, location nam5). Mixpanel and Anthropic also process data in the United States. If you use the app from another country, your information is transferred to and processed in the United States, where data protection laws may differ from yours. Where the law requires it, we rely on the safeguards in our providers' data processing terms, such as standard contractual clauses.

## Children

Atlas Finance isn't directed at children under 13, and we don't knowingly collect personal information from them. If you think a child has sent us personal information, for example in a feedback message, email us and we'll delete it.

## Changes to this policy

When we change this policy, we'll publish the new version here and update the effective date. If a change is significant, we'll also mention it in the App Store release notes for the update.

## Contact us

If you have questions about this policy or your data, contact:

**Pomona App Studio**
Daniel Berger
daniel@pomonaappstudio.com

You can also use Settings > Send Feedback in the app.
