# Timberlog Privacy Policy

**Last updated: 3 November 2026**

Timberlog ("the app") is a timber volume calculator developed by Bojan Zalar.
The app is designed to work **without a user account** and keeps your data
**on your device**. This policy explains what data the app accesses, how it is
used, and what (if anything) leaves your device.

## 1. Data stored only on your device

The following data is created by you and stored **locally on your device
only**. It is never transmitted to the developer, and it is not transmitted to
any third party by the app itself, except for the parcel lookup described in
section 2:

- timber measurement lists, prices, weights, reports and work statistics;
- photo measurements (photos of timber piles and the measured diameters);
- EUDR records: harvesting permits, harvested volumes, parcel locations and
  geometry (GeoJSON), operator details you enter (name, address, VAT/tax
  number, EORI number), prepared annual declarations and received EUDR
  reference numbers.

This data is included in backup files **only when you create them yourself**
(menu → Save/Load) or when you use the **automatic backup** of the EUDR
section. The automatic backup writes a backup file (lists, settings and EUDR
records; no photos) into storage **that belongs to you and that you control**:
on Android a folder you choose once (for example Google Drive, Dropbox or a
memory card), on iPhone the app's own folder in your iCloud Drive (visible in
the Files app as iCloud Drive › Timberlog). The file is stored in your account
with that storage provider under that provider's privacy policy; the developer
does not receive a copy and has no access to it. Uninstalling the app deletes
all locally stored data, except files you have exported or backed up yourself
and automatic backups kept in your own storage.

## 2. Location (GPS)

The app can optionally record a **single location point** for a parcel when
you add a harvesting permit in the EUDR section. Location is read **only when
you tap "Use my location" or "Parcel at my location"**, after an in-app
explanation and the standard Android permission dialog.

- The coordinates are saved **only inside that permit, on your device**.
- Apart from the parcel lookup described below, the app **never sends your
  location** to the developer or to third parties.
- Location is not read in the background and not read at any other time.
- You can instead type coordinates manually or import a GeoJSON file; denying
  the location permission does not limit any other feature.

**Parcel lookup (France, Poland).** When you tap "Fetch parcel" or "Parcel at
my location" in the EUDR section, the app sends only the cadastral reference
you entered or, for "Parcel at my location", your current location point once,
over HTTPS, directly from your device to the public cadastre service (IGN API
Carto in France, GUGiK ULDK in Poland) to retrieve the parcel outline. The
developer does not receive this data. These services process the request
under their own terms. Nothing is sent unless you tap the button.

## 3. Camera

The camera is used for scanning barcodes/QR codes (for example the QR code on
a harvesting permit) and for the photo measurement feature. Photos are stored
locally on your device as described in section 1.

## 4. Microphone

The microphone is used only for optional voice input of measurements. Voice
input is processed by your device's speech recognition service (typically
provided by Google), which is subject to that provider's privacy policy. The
app itself does not store audio recordings.

## 5. Bluetooth

Bluetooth permissions are used only to discover and connect to label/receipt
printers you choose to print to.

## 6. Sharing and exports you initiate

When you export or share data (reports, Excel files, EUDR declarations,
GeoJSON files, backups — via e-mail, messaging apps, printing or cloud
services), the data is handed over to the app **you select**, and its handling
is governed by that service's privacy policy. The developer does not receive a
copy.

## 7. Analytics and crash reporting

The app uses **Google Firebase Analytics** and **Firebase Crashlytics** to
understand which features are used and to fix crashes. This includes anonymous
usage events (for example "report created"), device model, operating system
version, app version and coarse country. Analytics events **do not contain**
your measurements, prices, EUDR data, photos or location coordinates.
See Google's privacy policy: https://policies.google.com/privacy

**Optional questions.** The app may ask you, once and always with a "Skip" option,
what you do (for example forest owner, logger or sawmill) and, after you buy the
paid licence, what made you choose it. Your answers (the option you pick and, only
if you choose "Other", a short text you type yourself) are sent with the analytics
events above, without your name or e-mail address. Please do not type personal
details into these text fields. Answering is voluntary and does not affect any feature;
you can change your role later in Settings.

**Conversation invitation.** If you tick "Yes, I'll write to you", the app opens
your own e-mail app with a pre-filled message to the developer. The message
contains your app version, the anonymous Firebase app instance ID, your country,
role and answers, so that the developer can match your conversation with your
answers. Nothing is sent unless you send that e-mail yourself; the developer
then receives your e-mail address and uses it only to reply to you.

## 8. Advertising

The free version of the app shows ads served by **Google AdMob**, with
mediation partners such as **Meta Audience Network**. Ad providers may use
your device's advertising ID to show ads (personalised only where you have
consented). In regions where consent is required (e.g. EEA/UK), the app shows
a consent dialog, and you can change your choice at any time via
menu → "Privacy options".

- Google ads policy: https://policies.google.com/technologies/ads
- Meta Audience Network: https://www.facebook.com/privacy/policy

Purchasing the paid licence removes ads. Payments are processed entirely by
**Google Play Billing**; the developer never receives your payment card
details.

## 9. Data retention and deletion

- Data on your device: fully under your control — delete it in the app or by
  uninstalling.
- Analytics data: retained by Google Firebase per its standard retention
  period (currently up to 14 months for user-level data).
- Crash reports: retained by Firebase Crashlytics for troubleshooting.

## 10. Children

The app is a professional/utility tool and is not directed at children.

## 11. Your rights and contact

Depending on your jurisdiction (e.g. GDPR in the EU), you may have rights to
access, correct or delete personal data. Because the app stores your content
only on your device, most of these rights can be exercised directly in the
app. For anything else, contact:

**Bojan Zalar** — bojan.zalar@gmail.com

## 12. Changes to this policy

Material changes will be published on this page with an updated date at the
top. Continued use of the app after changes means you accept the updated
policy.
