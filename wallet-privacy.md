# Wallet Stand-in: privacy

Last updated: 29 December 2026

Wallet Stand-in is the companion to Voter POC, a research demonstration of online voting by Ferenc Vágujhelyi. It is not a real identity wallet.

## In short

**Please use a made-up name.** The app sends the name you type to the demonstration service. Nobody checks it, and the demonstration works just as well with an invented one.

The app does not ask for your email address, phone number or location. It has no accounts, no advertising, no analytics and no tracking.

## What stays on your device

Your identities, including their private keys, are kept in the device's Keychain, on this device only. "Forget everything" erases them.

If you save an identity as a file, that file contains the private key. Copies you have saved or shared yourself are not erased by the app.

## What the app sends

The app talks to the demonstration service at diw.hu. It sends:

- when you make an identity, or report it to a new poll: the name you typed, the identifier made from your key, and the public half of the key
- when you approve a request: your identifier, a hidden ("blinded") voting key, and your signature
- when you ask whether a token was issued: your identifier and your signature

It never sends your private key, and it does not know how you vote.

As with any internet connection, the service receives your IP address in order to answer. The demonstration software is not set up to keep a log of visitors.

## What the service keeps

The service keeps the name, the identifier and the public key, and records which identifiers asked for a token. The operator of the demonstration can see this, and so can a person appointed to supervise it. The service publishes only coded entries that do not show names or identifiers.

These records are used only to run the demonstration. They are not sold or used for advertising. They are kept until the operator deletes them.

## Questions and deletion

To ask a question, or to have records about you deleted, open an issue: [Issues](https://github.com/SkipperA/online_voting_POC_support/issues). Issues are public, so do not include personal details. Say only that you want to be contacted.

## Changes

If this page changes, the new version appears here with a new date.
