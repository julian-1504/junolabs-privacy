---
layout: default
title: Privacy policy
---

# Privacy policy for Dictomat

Last updated: 1 January 2027 · [Deutsche Fassung](datenschutz.html)

## Who is responsible

Julian Alt

E-mail: junolabs@julian-alt.de

Write to this address with any question about privacy.

## In short

Without a service of your own, your recordings are recognised on your device, and Dictomat
transmits nothing. If **you** enter services in the app, Dictomat sends your recordings and texts
directly to these services, and nowhere else. There is no server of the publisher, no account, no advertising and no
tracking of how you use the app. The publisher receives neither your recordings nor your texts
nor your API keys.

## Recognition on the device

As long as you have not entered a transcription service, Dictomat hands the recording to the
speech recognition that Android provides for use on the device. The same happens when your service
cannot be reached. This recognition is part of your Android system and comes from Google or the
manufacturer, depending on the device. Dictomat uses only the variant that works on the device. If
a language pack is missing, Android loads it when you tap "Load" in Dictomat.

## What goes to your services

Services of your own are optional. One service can turn speech into text, a second one can clean
up the text and carry out commands. You enter the address, model and API key yourself. The app sends, encrypted
(HTTPS):

- **To the transcription service:** the audio recording, the language you chose and, as a
  spelling aid, the words from your vocabulary, the additional words of a style and, for longer
  dictations, the end of the text recognised before.
- **To the cleanup service**, if you have set it up and not turned cleanup off: the recognised
  text, your words and the rules of the style.
- **For a voice command on selected text:** also the text you selected and your instruction.
- **When you repeat an entry from the history:** the same data as the first time.
- **When you test the connection:** a short test request.

The service also receives the API key you entered for it and, as with every internet connection,
your IP address. The content of your snippets stays on the device.

What a service does with this data, how long it keeps it and in which country it processes it is
decided by that service. Please read its privacy policy before you enter it. The publisher of
Dictomat has no influence on this and no access to it.

## Microphone

Dictomat records only while you dictate: from the start with the bubble, or the edit button next
to it, until the recording ends. The app asks for the microphone permission for this.

## Accessibility (AccessibilityService)

To show the bubble in other apps and insert text there, Dictomat uses Android's accessibility
interface. The app explains this before you turn it on and becomes active only after you have
agreed. Through this interface it

- detects whether a text field is active, what kind it is, which app it belongs to and where the
  keyboard is,
- detects which app is in the foreground, if you have blocked apps,
- reads, during a dictation, up to 20 characters before and after the cursor and any selected
  text, so that spaces, capitals and punctuation are right. The characters next to the cursor stay
  on the device; your cleanup service only learns whether the text continues a sentence,
- reads selected text when you tap "Remember word", so that you can correct the word and add it to
  your vocabulary,
- inserts the finished text and, if you say so and the style allows it, sends the message.

Selected text is transmitted only when you have it changed by a voice command. Dictomat stays off
in password, PIN and phone fields. The app does not collect any other screen content.

If a text cannot be inserted, Dictomat copies it to the clipboard and marks it as sensitive there.

## What is stored on your device

In the app's private storage, which other apps cannot read:

- **History:** recognised and inserted text, time, duration and the app you dictated into. The
  texts of voice commands are part of it.
- **Recordings for another try:** if a dictation could not be recognised, or only on the device
  because your service could not be reached, its recording stays in the history. It is deleted
  after another try has succeeded.
- **Statistics:** only numbers per dictation, such as words and duration, never text.
- **Vocabulary:** words, replacements, snippets, styles, voice commands and blocked apps
- **Settings**, including the addresses of your services and your typing speed
- **API keys**, encrypted with a key from the Android Keystore

So that you can choose styles and blocks for single apps, Dictomat reads the names of the
installed apps. This list is not transmitted.

Dictomat is excluded from Android's backup and device transfer.

From version 0.3.0 you can write a backup to a file yourself. It contains the settings with the addresses of your
services and the vocabulary, and only if you choose so the texts of the history and the statistics.
API keys and recordings are never included. The file is not encrypted. You decide where it is
stored; if you choose a cloud storage, it is held by that provider. You have to delete it there
yourself, also after uninstalling the app.

## How long data is kept

- **History and the recordings in it:** 14 days unless you change it. You can change the period,
  turn the history off, and delete single entries or everything.
- **Statistics:** until you delete them in the app.
- **Everything else:** until you change or remove it in the app.

If you uninstall the app or clear its data in Android's settings, everything on the device is
removed. Data held by your services is deleted there.

## What the app does not do

- No advertising and no advertising SDKs
- No analytics, no crash reporting, no usage statistics for the publisher
- No advertising ID and no device fingerprinting
- No sale of data

## Your rights

Under the GDPR you have the right of access, rectification, erasure, restriction, data
portability and objection. The publisher holds no dictations and no usage data about you; you
can see and delete what is on the device yourself, as described above. For data held by your
services, please contact them. If you still have a question, write to junolabs@julian-alt.de. You
also have the right to complain to a data protection supervisory authority.

## Age

Dictomat is meant for adults aged 18 and older.

## Changes

If this policy changes, the date at the top changes too. If a new version of the app changes
anything stated here, this policy is updated before that version is released.
