---
layout: default
title: ListaNatin Privacy Policy
description: What ListaNatin collects, why, who else can see it, and your rights.
permalink: /lista-natin/privacy/
updated: "December 27, 2026"
---

## 1. Who We Are, and What This Covers

This Privacy Policy explains what information ListaNatin collects when you use the Service, why we collect it, who else can see it, and what choices you have about it. It's a companion to our App Terms, and it uses the same capitalized words in the same way — a User, a Session Admin, a Session Participant, a Contribution, a Payout Record. If a word here isn't defined, the App Terms' definitions apply.

The Service is provided by Earth Jan Baquir Marzan, registered at 1146 Tramo St., Brgy. Pulang Lupa Uno, Las Piñas City, Metro Manila, 1742. You can reach us at earth.baquir.marzan@gmail.com with any question about this policy or about your own information.

As a reminder from the App Terms: the Service records paluwagan arrangements. It does not hold, receive, transmit, escrow, or guarantee funds, and it has no payment integration of any kind. Because money never touches the Service, we never ask you for a card number, a bank account, or any other payment credential.

## 2. What We Collect — and What We Don't

We collect only what the Service needs to run a paluwagan, to reach you, and to keep the app working and improve it. Here's the actual list.

**What we collect:**

- **Your name.** Your User record carries a name, and it stays the same once it's there, so the other members of your paluwagans can trust who they're dealing with.
- **A profile photo.** Your User record also carries a link to a profile photo, shown next to your name in the app.
- **Your mobile number, and whether it's been verified** — only if you choose to add one. Verification happens by SMS code, sent through Firebase's phone-verification system. Once a number is verified, we keep it and its verified status in a separate, locked-down record — no one can read or write it directly, not even you from inside the app; only three of our own server functions can touch it: one to verify a new number, one that lets another member of your paluwagan look up how to reach you (Section 4 explains exactly when that's allowed), and one to clear it if you delete your account. We also keep a separate server-side list of claimed numbers, holding the number, the id of the User who claimed it, and when it was created and last changed — that's how the same verified number can't end up attached to two different Users at once. Your User record stores the id of that claim. Google's Firebase Authentication also keeps a sign-in record holding that number.
- **A push-notification token and your notification preference** — so we can send you alerts about due dates, approvals, and payouts, and so you can turn that off whenever you like.
- **Your choice about usage records and the step log** — whether you turned them off. We keep it on our servers and on your phone, so they stay off.
- **The notifications we've sent you.** Each one is stored against your User's id with its title, its message, what kind of notification it is, which Session it belongs to, and whether you've read it — that's how the app can show you a list you've already seen and mark it read.
- **Your paluwagan activity** — the Sessions you belong to or run, your role in each one, your Contributions (a hulog), your Payout Records (sahod), notes you or others write on a Contribution or on an approval or rejection, invites you send or receive, and a permanent activity log of what happened in each Session.
- **A proof photo, if you attach one.** It is optional, and only your paluwagan's Session Admin and Session Participants are shown it in the app. It is uploaded only when you send your Contribution. The app first removes its location and other hidden details, but names, account numbers, and anything else you can see in it stay. If you send a rejected Contribution again without a new photo, the earlier one stays on it. We never send a proof photo or its link to PostHog or GlitchTip, and we never write either into our logs.
- **A problem report, if you send us one.** Tapping "Report a problem" writes a record directly into our own database — the category you picked, whatever you typed in the note field, your app version, and, if you attached one, a photo. Versions of the app from December 27, 2026 on remove location and other hidden details from a problem report or safety report photo before uploading it. We may also collect basic device information: platform, operating system version, and device model. The report is tied to your User's id, so it isn't anonymous to us, though Section 6 explains what happens to that link if you later delete your account. A problem report itself holds no record of what you did. When you send one, the app also tries to send its step log separately, unless you have turned the step log off. The step log is described below. We can match the two by your User's id (the id of your account) and the time.
- **A report or a block, if you're involved in one.** If another member reports something you posted or reports you directly, we keep a record of it — who filed it, what category it falls under, and, for a report about specific content, a copy of that content as it stood when it was reported. A photo attached to a report is stored the same way a problem-report photo is. If you block another member, or another member blocks you, we keep a record of that too. Section 4 explains who can see any of this — and it isn't the person being reported or blocked.
- **How the app is used.** While you are signed in, we record certain things that happen in the app, from a fixed list. This is on unless you turn it off in Profile.
  - **Screens:** every screen you open, by its name; which steps you reach when you first set up the app or create a paluwagan; and how you leave the first setup. Not which paluwagan or which person a screen showed.
  - **Signing in and your account:** whether you signed in with Google, Facebook or, where it is offered, email, and whether the account is new; that you asked to log out; that you opened the delete-account window, and whether an active paluwagan held you back; that you asked for a mobile verification code, and that your number was verified.
  - **Paluwagans:** one created, started, cancelled, closed or reopened; an invite sent, opened, answered or taken back, and the rules of an invite viewed; a hulog form opened; whether a proof photo uploaded or failed when you sent a hulog; a hulog filed, and whether it had a proof photo; a hulog approved or rejected; a draw watched or skipped.
  - **Notifications:** that you opened one, what kind it was, and whether you tapped it inside the app or on your phone; that you marked all as read; that you turned notifications on or off.
  - **Safety and help:** that you sent a problem report, and whether it had a photo; that you reported a person or content; that you blocked or unblocked someone. These records never say whom, what you wrote or why.
  - **Refusals:** when something you tried was turned down for a known reason, which action it was and a fixed code for the reason.

  Each record holds only the name of the event, a few fixed choices (for example monthly or bi-monthly, or whether an admin fee was set), a code that stands for you, a code that stands for the paluwagan where the record is about one, the time, a random number that identifies that one record, and a note that it came from the released version of the app. It never holds your name, mobile number, email, payment details, amounts, proofs, links, invite codes, or anything you typed. The codes are not anonymous: we can work out which account or paluwagan a code belongs to, so we treat these records as your personal information.

  Our own server functions also record that a sahod was recorded in a paluwagan. That record holds the paluwagan's code, but is not stored under any person's code.
- **Error reports, when something in the app fails.** Released builds of the app run an error-reporting tool called GlitchTip, to help us find and fix bugs. When something fails, the app sends what kind of error it was, where in our code it happened, and the time. It also sends the app version, your Android version, a note that it is the released version, a short code naming what failed (when we have one), and basic technical details about the report itself. It can also carry a random number for that run of the app, the same one that is on the step log. If you are signed in, the report carries your User's id, so we can count how many people had the same problem. That means the report can be traced to you. It never sends the text of an error message, names, mobile numbers, or links. Common cases, such as an expired invite or a wrong code, are not treated as failures, though the step log described next can record them. It does not measure the app's speed or record your screen. Error reports have no off switch.

  GlitchTip sees your phone's IP address whenever the app sends it something, whether an error report or a step log. It shortens the address before keeping it with an error report.

  Versions of the app released before December 27, 2026 send crash reports to a different tool, Sentry, until you update. They hold where in the code the crash happened, basic information about your phone and its operating system, a notice each time the app opens or is put aside, and your User's id. Your mobile number, names, notes and photos are stripped out first.
- **A step log, to help us when something goes wrong.** Released builds of the app keep a short list of their recent steps on your phone and send it to GlitchTip. This is on unless you turn it off in Profile. Each step is a fixed code:
  - the screens you open;
  - what you do, such as signing in (and with which sign-in service), filing a hulog, sending a report or blocking someone, and whether it worked, was turned down or failed, with a fixed code for why;
  - what the app decided by itself, such as blocking a button or ignoring a notification you tapped;
  - that something in the app failed.

  We send it when you do something, when something fails, is turned down or cannot be shown, or when you send a problem report. What is sent can include screens you only looked at earlier. Opening the app, looking around and leaving does not send it. But if you do something, or something goes wrong, before the app closes, the screens you looked at can be sent too.

  With the steps go the times, your app version, a note that it is the released version, a random number for that run of the app, and your User's id if you are signed in. That means the log can be traced to you. It includes steps from before you sign in. Those steps do not carry your id, but if you sign in before the app closes, the random number lets us tell they were yours. After you turn the step log off, your phone remembers your choice, even before you sign in. On a new phone, or after you reinstall the app or clear its data, steps can be sent until you have signed in and the app has read your choice.

  The log never holds your name, mobile number, email, payment details, amounts, proofs, links, invite codes, which paluwagan you were in, whom you reported or blocked, the text of an error, or anything you typed.

**What we don't collect:**

- **No email address in our own database.** ListaNatin's own records never store your email address. If you sign in with Google, or signed in with Facebook before it was turned off and granted it the email permission, that address may exist inside Firebase Authentication's own managed record of your sign-in — a system operated by Google, separate from our database — but our app never reads or writes it as a stored field.
- **We never ask for card numbers, bank details, or payment credentials**, though a proof photo you attach can still show some, such as an account number on a receipt.
- **No advertising events, and no tracking across other apps or websites.** We do keep a limited record of how the app itself is used, described above. One related detail, disclosed rather than buried: the iOS build configuration contains SKAdNetwork entries — Apple's ad-attribution framework — added automatically by the Facebook login SDK's setup. The app itself sends no ad events, and we use Facebook for nothing but sign-in, which is currently turned off.
- **No location, and no device model or operating system version stored on our servers, outside of a problem report, a photo sent with a safety report from an older version of the app, or the error reports described above.** GlitchTip receives your Android version with an error report, not your device model. Your app version is also read on your own device to show on your Profile screen.

## 3. Why We Collect It

We keep a name and a profile photo on your User so the Service can show, correctly and consistently, who's who in every paluwagan you're part of — the same identity across every Session, so nobody can be confused for someone else.

We keep your mobile number, if you add one, so you have a verified way to be reached and recognized, separate from your sign-in provider. The separate list of claimed numbers exists so the same verified number can't end up attached to two different Users at once — a check that has to happen on the server rather than on any one device.

We keep your push-notification token, and honor your notification preference, so we can tell you when a Contribution is due, when one of yours is approved or rejected, or when a Payout Record is created — and so you can stop those alerts at any time. We keep the notifications themselves so you can open the app later and read what you missed.

We keep your Contributions, Payout Records, notes, invites, and activity log because recording that information accurately is the entire purpose of the Service. Without it, there's no shared record to eliminate the Messenger back-and-forth a paluwagan usually runs on.

If you send us a problem report, we keep it — the category, your note, your app version, basic device information, and any photo you attached — so we can actually look into and fix what you're telling us about. We keep a record of any report or block involving you, filed by you or about you, because a paluwagan only works if members can flag bad behavior and protect themselves from it, and because our ability to offer both is a condition of publishing this app at all. Section 4 explains who can see these records; it's a narrow list, and never the person being reported or blocked.

We keep the usage records described in Section 2 to see where people get stuck, which screens and features are used, and whether the app is working for the groups that rely on it. We use error reports and the step log to work out what happened when something does not work for you, and to fix it.

We do not use any of these for advertising.

## 4. Who Else Can See It

**Other members of your paluwagan.** Within a Session, the Session Admin and the Session Participants of that same Session can see what the Service shows about each other — names, profile photos, Contributions and their proof photos, Payout Records, and any notes attached to them. This is by design: a paluwagan only works as a shared record if the people in it can see the same thing. Put plainly: what you enter in a paluwagan is visible to the other members of that paluwagan — with one deliberate exception, your mobile number. That's visible only in one direction, checked by our own servers each time you or another member asks: a Session Admin can look up an active Session Participant's number, and a Session Participant can look up their own Session's Admin's number, but never another participant's, and never yours at all if you've blocked (or been blocked by) the person asking. To see any of it in the app, you have to sign in. But each photo we store has its own link that never expires, and anyone with a copy can open the photo without signing in. Your device talks to our database over encrypted connections, and all of it sits on Google's managed infrastructure rather than on servers we run ourselves.

**Reports and blocks.** If you report content or another member, or block someone, that record is visible only to us — reviewed directly in our own systems — never to the person you reported or blocked, and never surfaced back to you either. PostHog and GlitchTip, described below, can learn that you made a report, or blocked or unblocked someone, and when; whether a report was about a person or about content; and whether it had a photo. GlitchTip can also learn that an attempt failed. They never learn whom it was about or what you wrote. The App Terms explain what reporting and blocking actually do inside a Session; this is only about who can see the record of it.

**Problem reports.** The same is true of a problem report you send us: it's visible only to us, for troubleshooting. No other member of your paluwagan, and no outside party, ever sees it. PostHog and GlitchTip can learn that you sent one, when, and whether it had a photo. GlitchTip can also learn that an attempt failed, and it may receive the step log described in Section 2.

**The outside services that help us run the Service.** We rely on a small number of external providers, and each of them sees only what its role requires:

- **Google/Firebase** — our database, our authentication system, and our background jobs all run on Firebase, a Google product. This is where your name, photo, paluwagan data, notifications, and push token are actually stored, where your phone number is sent to deliver an SMS verification code, and — locked down separately, as Section 2 explains — where your mobile number itself lives. Some of those background jobs run on a schedule — sending due reminders and late alerts, recording payout releases, and closing grace periods. Others run on demand, triggered by something you or another member does: verifying a mobile number, looking up a member's contact, deleting an account, submitting a Contribution, resolving an approval or rejection, and marking notifications as read, among others.
- **Expo's push notification service** (exp.host) — receives your push token and the content of a notification (its title, message, and related data) whenever we send you one, so it can be delivered to your device.
- **Google** — receives your sign-in request if you sign in with Google, and returns your name, email address and profile photo to Firebase Authentication. We use Google sign-in for login only.
- **Facebook (Meta)** — receives your login request if you sign in with Facebook, and returns your basic profile information to Firebase Authentication as part of that sign-in. Facebook sign-in is currently turned off in the app. We use Facebook for login only — no analytics or advertising events are sent to or from Facebook by the Service.
- **GlitchTip** — the tool that receives the error reports and the step log described in Section 2, in released builds only. It receives exactly what Section 2 describes: reports of failures in the app and the app's step log, tagged with your User's id if you are signed in, with no names, mobile numbers, or message text. It also sees your phone's IP address, as Section 2 explains.
- **PostHog** — stores the usage records described in Section 2, on servers in the European Union, and processes them only for us. The app does not connect to PostHog: our own server functions send the records, so PostHog does not receive your IP address or device details from us.
- **Sentry** — the crash-reporting tool that versions of the app released before December 27, 2026 still use until you update, as Section 2 explains.

We don't sell your information to anyone, and we don't share it with any advertiser or data broker. No outside service other than those listed here receives your data.

## 5. Where It's Stored, and How It's Protected

Your information is stored in Cloud Firestore and Firebase Authentication, both Google Cloud services, and is handled by background jobs that also run on Google's Cloud Functions. ListaNatin doesn't run its own servers for any of this. Because Google operates that infrastructure across many regions, your information may be stored or processed on servers outside the Philippines.

The usage records, error reports and step logs described in Section 2 are kept elsewhere. PostHog stores the usage records on servers in Germany, and PostHog and the providers it relies on may also process them in other countries. GlitchTip stores the error reports and step logs, and may do so outside the Philippines. All of them are sent over encrypted connections.

We use Firebase Storage — a separate Google Cloud service — to hold the proof photos you send, and the photos you attach to a problem report or a safety report.

On protection, we'd rather be modest and accurate than impressive. Connections between your device and Google's services are encrypted in transit. Your mobile number is locked down at the database level and reachable only through our own server functions — no client, including your own, can read or write it directly. Verified mobile numbers are recorded by a server function rather than written directly from a phone, so the "verified" mark means what it says. We hold no security certification and won't claim one. If you think something has gone wrong with your information, write to us and we'll look into it.

## 6. How Long We Keep It, and What Deletion Actually Does

Most of what the Service records is meant to last. Your Contributions and each Session's activity log are permanent, append-only records — once written, nobody, including you, can edit or delete them (though you can send a rejected Contribution again), because other members' own records depend on that history staying complete. Consistent with that, we never hard-delete a User: your identity doesn't disappear from the paluwagans you've been part of just because you stop using the app. Section 7 explains the legal basis for keeping that shared history and how it fits with your right to erasure.

Some things stay even after your User is deleted, and for different reasons than your paluwagan history. If you've sent us a problem report, the report itself stays in our records for troubleshooting, but we remove the entry that says who sent it. We could still work out that it was yours. A photo you attached stays stored under your User's id, and until the step logs described below expire, we could match the report by its time. Your stored notifications also stay — they're just delivery records, not part of anyone's financial history, but nothing about deletion clears them today. The record of your sign-in that Google keeps for the app in Firebase Authentication, separate from our database, stays too, and it can hold your email address, name and photo. If you verified a mobile number, Google keeps a separate sign-in record that holds it. If you verified more than one number over time, there is one for each. Those records stay too. And if a report or a block involving you exists — one you filed, one filed about you, or a block between you and another member — that record stays too, because a reporter's ability to stay anonymous, and a block's ability to keep working, both depend on the record surviving even after one side's account is gone.

You can ask us to deactivate or delete your ListaNatin User, as long as you don't have an Active Obligation outstanding — for example, a cycle that's due with no approved Contribution from you yet. This protects the other members of your paluwagan, whose records depend on yours being complete. You can do this from inside the app, from your Profile screen, or from the web request page at https://tanoru-hq.github.io/lista-natin/delete-account/ — both go through the same process, described here.

Deleting your User clears a specific list, spread across two places. On your own User record: your profile photo, your push-notification token, your notification preference, and any sign-in providers linked to it. On the separate, locked-down record described in Section 2: your mobile number and whether it was verified. Your claim on that verified number is also released — the entry in the separate claimed-numbers list is deleted outright, which frees the number to be verified again by someone else, or by you on a new User. Your name and your history — your Contributions and their proof photos, Payout Records, and activity log entries — are kept, because erasing them would leave gaps in other people's records that don't belong only to you. Sometimes a proof photo ends up on no Contribution, because you replaced it or your Contribution was never recorded. No one else in your paluwagan is shown it, and we delete it from our storage within 60 days, whether or not you delete your User. The one exception is a photo named in a safety report, which we keep with that report. Deleting your User doesn't block you from signing back in; you'll be recognized as the same User if you do.

We also delete the usage records stored under your code, within 30 days of your User being deleted. Records about a paluwagan that are not stored under any person's code, such as that a sahod was recorded, are not deleted then. PostHog removes every usage record after about one year, and removing it can take up to about two more months. If you delete your User, then sign in again and use the app, new records are kept under the same code as before. If you had turned usage records and the step log off, we remember that, so they stay off.

Error reports and step logs are different. They stay in GlitchTip for up to about 90 days, and can stay in its backups for up to about 35 days after that. Deleting your User does not remove them sooner, so they can still be there after the 30 days above have passed. Crash reports that an older version of the app sent to Sentry are also not removed when you delete your User; they stay until Sentry removes them.

## 7. Your Choices and Rights

Inside the app, you can turn push notifications off at any time, turn usage records and the step log off in Profile, add or change your mobile number, and review the Terms and Conditions your Session Admin wrote for any paluwagan you belong to. You can also request deletion of your User, subject to the Active Obligation limit described in Section 6.

Philippine law expects us to say plainly on what basis we handle your information. Four bases apply. First, running the arrangement you joined: we can't record a paluwagan for you without recording who you are, what you contributed, and what you're due. Second, your own consent, for the parts that are yours to choose — adding and verifying a mobile number, and turning push notifications on. Third, the legitimate interests of the other members of your paluwagans, whose own financial records name you and depend on yours. Fourth, our own legitimate interest (a real need that we weigh against your privacy) in keeping the app working, fixing what fails, and improving it, which covers the usage records, the step log and the error reports described in Section 2.

You can object to usage records and the step log at any time by turning them off in Profile. That stops new ones. If you use the app on another phone, it stops there once your choice is saved to your account and you open the app there while signed in. If you also want your past usage records deleted, write to us at earth.baquir.marzan@gmail.com and we'll delete them within 30 days. Error reports have no switch, and we cannot stop them for you alone while you use the app. If you object to them, write to us at the same address.

Because ListaNatin operates in the Philippines, your information is also protected under the Data Privacy Act of 2012 (Republic Act No. 10173). That law gives you the right to know what information we hold about you, to have it corrected if it's wrong, to object to certain uses of it, to have it erased or blocked in appropriate cases, to be compensated for damages caused by a violation of the Act, to receive a copy of your information in a portable format, and to file a complaint with the National Privacy Commission if you believe your rights have been violated. To exercise any of these, write to us at earth.baquir.marzan@gmail.com.

The right to erasure deserves a straight answer rather than a comfortable one, because it sits against the permanence described in Section 6. Where the law requires us to erase or block your information, we will, with one limit you should know about: error reports and step logs in GlitchTip are not removed one person at a time. They expire instead, as Section 6 describes. But a paluwagan record is not yours alone: every Contribution you made is also part of the record of the Session Admin who approved it and of the Session Participants whose payout order depends on it. Removing your entries would corrupt financial history that belongs to other people as much as to you. So we keep shared paluwagan history on the basis of those members' legitimate interests and the integrity of a shared ledger, and when you delete your User, we clear the details that Section 6 lists as cleared. Section 6 also says what stays. If you think that balance is wrong in your case, write to us and say so.

## 8. Children

You must be at least 18 years old to use the Service. We don't knowingly collect information from anyone younger than that. If we learn that we have, we'll delete that User in the way Section 6 describes.

## 9. Changes to This Policy

We may update this Privacy Policy from time to time — to reflect a change to the Service, to comply with the law, or to describe something more clearly. The version published at this address is always the current one. If a change is significant, we'll make reasonable efforts to let you know inside the app.

Last updated: December 27, 2026.

## 10. Contact

If you have a question about this Privacy Policy, or about the information we hold about you, write to Earth Jan Baquir Marzan at earth.baquir.marzan@gmail.com, or by mail at 1146 Tramo St., Brgy. Pulang Lupa Uno, Las Piñas City, Metro Manila, 1742.
