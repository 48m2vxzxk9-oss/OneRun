# OneRun
OneRun Running App
(https://github.com/user-attachments/files/27560020/PRIVACY_POLICY.md)
# OneRUN Privacy Policy

**Effective date:** 8 May 2026
**Contact:** jeeri.r.reddy@gmail.com

This is the privacy policy for OneRUN, a running app for iPhone and Apple Watch. We've tried to write this in plain language. If anything is unclear, email us — we'll explain.

---

## Quick summary

If you don't want to read the whole thing:

- **We collect:** your account info (from Sign in with Apple), your runs (route, pace, distance, time), heart rate (if you wear an Apple Watch), the things you tell our AI coach, and basic device info.
- **We use it:** to track your runs, generate AI-coached classes, sync your data across your devices, run our subscription, and fix bugs.
- **We share it:** with the small number of service providers that make the app work (Google Firebase, Anthropic, ElevenLabs, Apple). We don't sell it. We don't show ads. We don't share run data with anyone else.
- **You can:** see your data, export it, or delete your account at any time from inside the app.

The rest of this document explains the details.

---

## 1. Who we are

OneRUN is built and operated by Jeeri Reddy ("we," "us," "our"). For privacy questions or requests, email jeeri.r.reddy@gmail.com.

We are the data controller for the personal information OneRUN collects about you. That means we decide what is collected and how it's used.

---

## 2. What we collect

### 2.1 Account information
When you sign up with Sign in with Apple, we receive:

- A unique Apple-issued user ID
- Your name (the first time only — Apple decides whether to share it)
- Your email address (Apple may give you a relay address that hides your real one — that's fine, we use whatever Apple provides)

We do not see, store, or have access to your Apple ID password.

### 2.2 Run activity data
For each run you record, we store:

- GPS coordinates and the route you ran
- Distance, pace, elapsed time, splits
- Cadence (steps per minute), elevation
- The class or workout you chose
- The completion timestamp

If you allow it, we also receive:

- **Heart rate** from a paired Apple Watch (via HealthKit)
- **Calories burned** (computed by Apple Health from your weight + activity)

### 2.3 AI Run Builder voice input
When you tap the AI badge and speak ("an easy three miles"), here's exactly what happens:

1. Your speech is transcribed **on your device** by Apple's on-device Speech framework. The raw audio never leaves your phone.
2. The resulting text (e.g. "an easy three miles") is sent to Anthropic's Claude API to generate a class plan.
3. The class plan + a coach profile is sent to ElevenLabs to render the spoken audio.

We never store the audio recording itself. Anthropic and ElevenLabs are bound by their own privacy terms (linked in §4).

### 2.4 Profile and preferences
- Your selected runner intent (new to running / building progress / training for a race)
- Your preferred distance unit (miles or kilometres)
- Your selected coach (Lucy, Ellen, or Sarah)
- Your music source preferences (if you connect Apple Music)
- App settings like "lock with Face ID"

### 2.5 Subscription data
Subscriptions are managed by Apple's App Store. We see whether you have an active subscription. **We never see your credit card, billing address, or payment method** — Apple handles all of that.

### 2.6 Device and diagnostic data
- iPhone model, iOS version, Watch model + OS (when paired)
- App version
- Anonymized crash reports, including the stack trace and what the app was doing at the time of the crash
- Performance metrics (e.g. how long a class took to generate)

We use these to fix bugs and decide what to optimize. They don't include the contents of your runs or your conversations with the AI.

---

## 3. What we do NOT collect

We want to be explicit about this:

- **We do not sell your data.** Ever. Not anonymized, not aggregated, not at all.
- **We do not show ads.** The app is supported by your subscription.
- **We do not access your contacts, photos, or files** unless you explicitly share something (like a finish-line photo).
- **We do not record audio in the background.** The microphone is only active when you're actively using the AI Run Builder, and only on-device.
- **We do not track you across other apps or websites.** No advertising IDs, no SDK fingerprinting.

---

## 4. Who we share it with

OneRUN runs on top of a small number of service providers ("processors"). Each one only receives the minimum information they need to do their job.

| Service | What we send | Why |
|---|---|---|
| **Google Firebase** (Auth, Firestore, Cloud Storage) | Your account info, runs, settings, and rendered audio classes (cached) | To store your data and sync it across your devices |
| **Anthropic** (Claude API) | The text of your AI Run Builder request, plus your selected coach + intent | To generate your custom class plan |
| **ElevenLabs** | The script Claude generated, plus a coach voice ID | To render the spoken audio |
| **Apple** (Sign in with Apple, HealthKit, App Store, iCloud) | Account info; HealthKit reads/writes; subscription transactions | Required to use the app on Apple devices |

Each provider is contractually required to use your data only for the service we use them for. They are not allowed to sell it or use it for advertising.

If you want to see how each provider handles privacy:
- [Anthropic privacy policy](https://www.anthropic.com/legal/privacy)
- [Firebase / Google Cloud privacy](https://firebase.google.com/support/privacy)
- [ElevenLabs privacy policy](https://elevenlabs.io/privacy)
- [Apple privacy](https://www.apple.com/legal/privacy/)

---

## 5. Special treatment for sensitive data

### 5.1 Health data
Heart rate, calories, and any data we read from or write to Apple HealthKit is treated under Apple's HealthKit framework. Per Apple's rules and our own policy:

- We do not use HealthKit data for advertising or marketing
- We do not share HealthKit data with third parties for any reason other than providing the service to you
- We do not sell HealthKit data
- HealthKit data is stored on your device (Apple-managed) and synced via Apple's iCloud, not ours

### 5.2 Voice and audio
As described in §2.3, your raw voice never leaves your phone. Only the transcribed text is sent to Anthropic, and only when you initiate the AI Run Builder. We do not retain a copy.

Anthropic does not use your text to train AI models when accessed via their API (per their commercial terms).

### 5.3 Location data
GPS data is collected only during a run that you started. The app does not collect location in the background when you're not running. We use location only to compute your route, pace, and distance — we don't use it for any other purpose.

---

## 6. How long we keep it

| Data | Retention |
|---|---|
| Active account | As long as your account exists |
| Run history | As long as your account exists, or until you delete individual runs |
| Cached AI-generated audio | Indefinitely, in our shared library cache (anonymized — no link back to you), so other users with the same class spec can replay without re-rendering |
| Account after deletion | Permanently deleted immediately — no grace period, no recovery |
| Anonymized analytics + crash data | Up to 13 months |

The shared library cache deserves more detail: when you generate a class, we anonymize the rendered audio and put it in a shared cache so other users requesting the same class spec (e.g., "Lucy, Tempo, 25 min, Easy intent") can play it without us paying to re-render. The cache contains no information about who originally generated each variant.

---

## 7. Your rights

You can do the following at any time, from the Settings screen in the app:

- **See what we have on you.** Settings → Account → "Export my data" emails you a JSON file with all your runs, profile info, and account data.
- **Delete a run.** Tap any run in your history → "Delete." Removes it from your device and our cloud.
- **Delete your account.** Settings → Account → "Delete account." This permanently wipes your runs, profile, and account from our servers immediately. There is no recovery — once you confirm, it's gone.
- **Stop using HealthKit.** Settings → Health → revoke OneRUN's permissions. We immediately stop reading/writing.
- **Cancel your subscription.** Settings → Apple ID → Subscriptions → OneRUN → Cancel.

If you're in the EU, UK, or California, you also have rights under GDPR / UK GDPR / CCPA respectively, including the right to:

- Access your personal data
- Correct inaccurate data
- Delete your data ("right to be forgotten")
- Restrict or object to certain processing
- Receive your data in a portable format
- Lodge a complaint with your data protection authority

To exercise any of these rights, use the in-app Settings options above, or email jeeri.r.reddy@gmail.com. We will respond within 30 days.

---

## 8. Security

- All data in transit is encrypted using TLS 1.2 or higher
- Authentication is handled by Apple (Sign in with Apple) and Firebase Auth, not by us directly
- We never see, store, or transmit your Apple ID password
- Cloud data (runs, audio) is stored in Google Cloud regions in the United States with Google-managed encryption at rest
- The app supports Face ID / Touch ID lock so even people who pick up your phone can't see your runs

No system is perfectly secure. If we discover a data breach affecting your account, we will notify you by email within 72 hours of confirming the breach, as required by GDPR.

---

## 9. Children

OneRUN is not intended for use by anyone under 13 (or 16 in the EU, per GDPR). We do not knowingly collect personal data from children under those ages. If you believe a child has signed up, email jeeri.r.reddy@gmail.com and we will delete the account.

---

## 10. International data transfers

Our service providers (Google, Anthropic, ElevenLabs, Apple) are based in the United States. By using OneRUN, you consent to your data being transferred to and processed in the US.

For users in the EU, UK, and Switzerland, data transfers to the US are governed by Standard Contractual Clauses (SCCs) with each of our processors, in line with GDPR Chapter V.

---

## 11. Changes to this policy

We may update this policy as the app evolves. When we make material changes, we will:

1. Update the "Effective date" at the top
2. Send you an in-app notice on next launch
3. For significant changes, email you at the address Apple provides

If you keep using OneRUN after a change, you accept the updated policy. If you don't accept it, you can delete your account.

---

## 12. Contact us

For any privacy question, request, or concern:

**Email:** jeeri.r.reddy@gmail.com
**Subject line tip:** put "Privacy" in the subject so we route it correctly.

We aim to respond within 5 business days for general questions and within 30 days for formal data-rights requests.

---

*This policy was last updated on 8 May 2026.*
