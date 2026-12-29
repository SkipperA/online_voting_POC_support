# Voter POC: privacy

Last updated: 29 December 2026

Voter POC is a research demonstration of online voting by Ferenc Vágujhelyi. It is not election software.

## In short

**The app does not collect personal data.** It does not ask for your name, email address, phone number or location. It has no accounts, no advertising, no analytics and no tracking, and it uses no third-party services for any of these.

## What stays on your device

Your voting key, your token and the state of your run are kept in the device's Keychain, on this device only. The app also writes files you can save or share, such as the record of your run.

"Start over…" erases the app's stored state. Copies you have saved or shared yourself are not erased.

## What the app sends

The app talks to the demonstration service at diw.hu. It sends:

- a hidden ("blinded") voting key, to collect your token
- your ballot: your choice, your voting key, your token and a signature

None of these contains your name or your identifier. After a poll closes, all ballots are published so that anyone can recount them. They are published without names.

As with any internet connection, the service receives your IP address in order to answer. The demonstration software is not set up to keep a log of visitors.

## When the service learns who you are

To give you a token, the office needs to know who is asking. That information does not come from Voter POC. It comes from the way you choose to prove that you may vote:

- **Wallet Stand-in, the companion app.** It sends the name you type, an identifier made from its key, and the public half of that key. Nobody checks the name, so please use a made-up one.
- **Your own wallet (DÁP).** You sign a document and hand it in yourself on the office's web page, which opens in a browser. Voter POC cannot see that document. The signature contains your real name and the identifier in your certificate. The office keeps the signed document with the records of the poll.

The office records which identifiers asked for a token and when. The operator of the demonstration can see this, and so can a person appointed to supervise it. The office publishes only coded entries that do not show names or identifiers. It is designed so that the office cannot connect your request to your ballot.

These records are kept until the operator deletes them. If you do not want a real identity recorded, use Wallet Stand-in with a made-up name.

## Questions and deletion

To ask a question, or to have records about you deleted, open an issue: [Issues](https://github.com/SkipperA/online_voting_POC_support/issues). Issues are public, so do not include personal details. Say only that you want to be contacted. A ballot cannot be deleted on request, because nobody can tell which one is yours.

## Changes

If this page changes, the new version appears here with a new date.
