---
layout: app
title: Privacy policy
app_name: Walkie
app_base: /walkie
accent: "#B4232C"
icon: /assets/walkie-icon.svg
permalink: /walkie/privacy/
show_terms: true
terms_path: /walkie/terms/
---

# Privacy policy

**Walkie**

**Effective date: December 3, 2026**

Walkie is an iPhone app for voice clips and text with a small circle of people. This policy says what the app collects, why, who handles it, how long it is kept, and how to delete an account.

Questions go to [nckoffeeking@gmail.com](mailto:nckoffeeking@gmail.com).

## What is encrypted

Texts, voice clips, and group names are end-to-end encrypted. Walkie uses Messaging Layer Security (MLS), the standard in RFC 9420, through the OpenMLS library. The server stores that data encrypted. It does not have the keys, so it cannot read the text, the voice, or the group name.

A voice clip is encrypted on your phone with a key used for that clip only. The key sits inside the encrypted message. The file on the server is the encrypted clip.

The server can still see who is in a conversation, who sent a message, when it was sent, whether it was text or voice, the size of a voice file, read status, and push tokens. Hiding that information is not part of this version.

The person who runs the Supabase project can see that delivery metadata. They cannot read the message text or the voice from the database dashboard.

## On your phone

- Encryption keys and the state of each conversation, in the iPhone Keychain. They stay on this phone. They are not synced to iCloud.
- Your contacts, if you allow access. The app reads email addresses on the phone, hashes them, and then drops the raw addresses. Phone numbers are not used.
- A cache of people who matched, their display names, conversation titles, and recent decrypted messages, so the app can open offline.
- A decrypted voice file only while it is playing. The app deletes that file when playback ends.

## What is sent and stored

The backend is Supabase. It hosts sign-in, the database, file storage, and the functions that ask Apple to deliver notifications. The data is stored in the United States (us-east-1).

For your account, Walkie stores:

- The login email from Sign in with Apple or from the email code. Sign in with Apple may give Walkie a private relay address that is unique to this app. That address is the login. Friends do not have it in their contacts.
- If you let friends find you, a hash of one email address. After you verify that email, the saved record is the hash, not the address. You can see your own address in settings. Other people cannot.
- Your display name and your account id.
- A row for each phone: a device id, the public encryption key, and push tokens.
- Key packages, which other phones use when they add your phone to an encrypted conversation.

For conversations, Walkie stores:

- Who is a member, their role, and when they joined or left.
- Encrypted texts, and the encrypted messages used when a phone is added or removed.
- Encrypted voice files and the size of each file.
- When each message was sent, a read cursor for each member, and the encryption epoch.
- Blocks, and the list of people you chose to contact.

Sign in with Apple and the email code are different accounts when the addresses differ. This version does not merge them.

## What is not collected

- Phone numbers. There is no phone number column, and Walkie does not use SMS.
- Your contact list. Raw contacts do not leave the phone. Hashes of people who are not Walkie members are not stored.
- Plaintext messages, group titles, or a search index of them.
- The keys for voice clips, or a preview of a clip made by the server.
- Ads or tracking. Nothing is sold. Nothing is used for advertising. Walkie is not used to track you across other companies' apps and websites.

## How friends find you

Friends find each other by email, not by phone number.

If you allow Contacts, the app reads email addresses on your phone and ignores phone numbers. It hashes each email on the phone and sends the hashes. The server returns the display name and account id of members who verified that email. It does not save the list of hashes. The app keeps the matches and discards the rest. It does not upload names from the contact card.

If you say no to Contacts, Walkie still works. You can share the email friends should use, and they can add it on their phone.

The hash is SHA-256 of the email, after trimming space and lowercasing it. It is not a secret. Someone who can use matching could test an email address they already thought of. The hash exists so the contact list is not uploaded.

This version uses one discoverable email. Changing it replaces the hash. You can turn discovery off, which deletes the hash. You can still use Walkie, and you can still find other people.

Sign in with Apple does not publish the private relay address for matching. You can add an email your friends have. When you do, the server stores that address and an 8 digit code long enough to email the code. The message is sent from walkie@strideleague.me through Resend, an email delivery provider. The code expires in 10 minutes. A wrong code can be tried 5 times. After that, or after the code expires, you ask for a new one.

The server clears the address and the code when the message is sent or the send fails. If a request is still waiting, it clears them once the row is over an hour old. That cleanup is scheduled every 5 minutes. The row is deleted after 25 hours. Until the row is deleted, it can still hold the hash of the address, which is how the limits below are counted. After you enter the right code, the saved discoverable email is only that hash.

You can request 5 codes an hour from your account. One email address can be requested 3 times an hour and 10 times a day. Across the app, at most 200 of these requests are accepted an hour.

## Who can message you

At launch, messaging uses mutual consent. Someone you are not connected with can send a request. Nothing from that person comes through until you accept.

A block in either direction stops matching, new conversations, and adds to a group. If you do not want someone to reach you, block them.

## Microphone

Walkie uses the microphone only while you are talking, to record voice clips for the people you choose.

## Notifications

At launch, notifications go through Apple Push Notification service. They do not include the text of a message, and they do not include the voice recording.

A voice notification does not include an alert title or the recording. It does include the sender's display name, the sender's account id, the conversation id, and the message id.

A text notification does not include the message or the sender's name. It sends the conversation id, the message id, and a sequence number.

Apple sees that notification data the way it sees any app's notifications. Apple is not a member of the encrypted conversation.

## How long data is kept

Text is kept so people who were in the conversation when it was sent can still read it. A new phone does not get keys for older messages, and the server does not give that phone the old rows.

At launch, a voice clip is deleted from the server 3 days after sending. The message stays, and it shows "Voice clip expired". The encrypted message that held the clip key can remain. That key does not open a deleted file, and the file does not open without the key.

## Deleting your account

You can ask for the account to be deleted by email. The steps are on the [delete account page]({{ '/walkie/delete-account/' | relative_url }}).

Deleting an account removes the login, the profile, the discoverable email record, the device rows, and the push tokens. Your membership rows are removed. Message rows you sent stay so the conversation keeps its order, but the server clears the encrypted content and no longer records you as the sender. A voice file you sent is deleted from the server. Deletion does not remove a copy that is already on someone else's phone.

Signing out does not delete the account.

## Children

Walkie is for a known circle of friends and family. It is not made as a children's app, and it does not have a child account. It does not ask for a date of birth. The [terms of use]({{ '/walkie/terms/' | relative_url }}) say the same thing. If you believe a child's information is on an account, email [nckoffeeking@gmail.com](mailto:nckoffeeking@gmail.com).

## Your choices

- Say no to Contacts. Walkie still works.
- Turn discovery off, so friends cannot match your email.
- Turn notifications off in iOS Settings.
- Block someone.
- Sign out.
- Ask for the account to be deleted.

You can email [nckoffeeking@gmail.com](mailto:nckoffeeking@gmail.com) to ask what the account holds, or to ask for a correction.

## Changes

If this policy changes, the new version will be posted at this same address with a new effective date.

The [terms of use]({{ '/walkie/terms/' | relative_url }}) are a separate document.

## Contact

[nckoffeeking@gmail.com](mailto:nckoffeeking@gmail.com)
