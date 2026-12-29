# Voter POC and Wallet Stand-in: support

Voter POC is a research demonstration of online voting, and Wallet Stand-in is its companion app. **Neither is election software, and no vote cast with them has any legal effect.**

- [Get help](#get-help)
- [Voting with the app](#voting-with-the-app)
- [If something does not work](#if-something-does-not-work)
- [Manual](#manual)
- [Using Wallet Stand-in](#using-wallet-stand-in)
- [Privacy: Voter POC](privacy.md)
- [Privacy: Wallet Stand-in](wallet-privacy.md)

## Get help

Open an issue in this repository: [Issues](https://github.com/SkipperA/online_voting_POC_support/issues). Say which iPhone or iPad and which iOS version you use, what you pressed, and what the screen said.

Issues are public. Do not post your name, your identifier, a signed document, or a record saved from the app.

## Voting with the app

You need an internet connection and a poll that is open. Polls on the demonstration service are opened and closed by hand, so there may not always be one to join. The top of the **Vote** tab shows whether token requests and the ballot box are open.

1. **Install the companion app, Wallet Stand-in, and make an identity in it.** Use a made-up name. Nothing checks it.
2. **In Voter POC, choose "This demonstration's stand-in wallet" and press "Request a token".** The wallet opens by itself.
3. **Press "Approve" in the wallet.** You come back to Voter POC with a ballot.
4. **Choose an option and press "Cast my ballot".**
5. **Press "Check it is there, as I meant it"** to ask the ballot box what it recorded.
6. **Press "Vote again" if you want to change your vote.** Only your last ballot counts.

The **Results** tab shows the published figures. The **Details** tab shows what each step produced.

You can also choose "My own wallet (DÁP)", sign a document yourself and hand it in on the office's page. That works only when the demonstration service offers it, and the document carries your real name. Read [Privacy](privacy.md) first.

## Using Wallet Stand-in

Wallet Stand-in plays the part of a digital identity wallet. It is not a real one, and nobody checks the name you type.

- **Make an identity:** press "Make an identity" and type a made-up name.
- **Approve a request:** when Voter POC asks for a token, the wallet opens by itself. Press "Approve".
- **Check whether a token was issued:** press "Ask the office".
- **After a new poll starts:** if the app says "The poll has changed", press "Report my identities to this election". Your identifiers stay the same.
- **Erase your identities:** press "Forget everything". The keys exist only on your device, so nobody can restore them unless you saved a file.

## If something does not work

| What you see | What to do |
| --- | --- |
| Token requests: "Not taking requests" | The office is closed for now. Wait, then press "Check again". Nothing has been used up. |
| "The wallet did not open" | Check that Wallet Stand-in is installed. If it is, use "Send the request to the wallet". |
| You approved, but there is no ballot | The office may be holding your request until somebody releases it. Press "Check for my token" again later. |
| "The ballot box did not take it" | If the poll had not opened yet, press "Try another ballot" once it has. Your token is still good. |
| "The poll is over" | Voting has closed. Whatever the box accepted before the close is what counts. |
| "That election is over" | The poll was replaced by a new one. The app starts again and offers you the record of the old run. |

**Before you delete the app or press "Start over…":** your voting key and token are only on this device. If a token has been issued and you erase it, you cannot get another one for that poll.

## Manual

This manual describes the whole demonstration, including the browser pages used by its operators. As a voter with the app, you need only the sections above.

### 1 · The parties

Six trust domains, each on its own origin, because the separation between them *is* the design. If they shared an origin a browser would let them read one another, and the argument that the office cannot link a token to a ballot would rest on the operator's good conduct rather than on anything a visitor can see. The address bar is the evidence.

They group into three families, and the band at the top of every page carries its family's colour. **Voter side** — the voting application and the Digital Identity Wallet, both under the voter's own control. **Authority side** — the Voter Registration Office, which decides who may have a token, and the Electronic Ballot Box, which takes ballots and publishes the result. **Oversight** — the independent checker, which anyone may run, and supervision of the office, which an appointed person reads.

The office and the box are two bodies, not one with two pages. The whole privacy argument is that the office knows who asked and cannot know what they chose, while the box knows what was chosen and cannot know who chose it. A deployment where one person operates both can still demonstrate the protocol, but it cannot demonstrate that. So this deployment gives them separate passwords, and the demonstration is better with two people.

#### Four passwords

The configuration author mints elections. The office opens and shuts itself to token requests and releases held requests. The box opens and closes the poll. The supervisor reads the release register, which names citizens. The supervisor's password is the one meant to travel — somebody in the room has to be able to open the page the oversight argument rests on — which is exactly why it must not also close a poll.

What is behind a password is the operator surface and nothing else. The protocol on the office and the box is open to anybody by construction: a wallet posts a token request, a voting application collects its reply, anyone at all reads the published view. A password there would not be a protection, it would be a different system.

> **The office's own log names citizens, and is behind the office password** (Exposed · `X2`)
> The back office shows which identifier asked for a token, when, and what was decided. That is a participation list, and the *absence* of an entry from one is conclusive evidence that somebody did not take part — which is what an enforcer of a boycott needs. It is shown at all because the argument for publishing commitments rather than identifiers is only legible beside what the office actually holds. No deployment exposes it to anyone but the office.

### 2 · A run, in order

Eight acts. Two of them belong to operators and six to a voter.

#### Before anybody votes

The configuration author mints an election: the question and its options, the number of choices, the declared periods, and three fresh key pairs. Minting publishes `election.json` and its digest, and every client pins both — so a client refuses to go on if the election moves underneath it. Then voters are enrolled, which here means the electoral register learns an identifier. The office *consults* an identity service; it does not build one.

The office is then opened to token requests, and the box is opened to ballots. Both are acts of an operator rather than of a clock. The declared periods are carried inside the pinned configuration and enforced by nobody, so what a reader computes from them is *which arrangement this election used* — whether token issuance closed before voting opened, which draws the two registers over disjoint intervals, or whether they overlapped, which is the relaxation a jurisdiction makes when it will not turn away a late registrant.

#### The voter

**1 · The voting application makes a ballot key pair.** This pair is the voter's handle on their own ballot, and it is made here, on their device, by them. The office never sees its public half in a form it can read.

**2 · It blinds that public half.** The application chooses a random blinding factor `r` and computes `c`, which carries the public key multiplied by `r` raised to the office's public exponent. `c` hides the key *information-theoretically*: for every possible ballot key there is an `r` that would have produced this same `c`. The office is not being asked to refrain from looking. It is being handed something that does not contain the answer.

**3 · The voter carries `c` to their wallet.** In the browser that is a file they save and load; on the phone the voting application calls the wallet, which opens by itself. The two handovers demonstrate different things and both are kept — the file shows that the boundary is enforced by the browser, the call shows the shape a real deployment has, where the wallet is invoked by the relying party.

**4 · The wallet signs and transmits.** It checks `c` against a configuration it fetched itself, shows the voter what is being asked, and signs. What it transmits is the package `[id, c, s]` — the identifier, the blinded ballot key, and the signature over them — and it transmits it *to the office directly*. Nothing comes back through the voting application, which is the point: the application holds the ballot key and the blinding factor, so it must never hold the identifier as well.

**5 · The office decides.** It establishes who is speaking, and only then whether they are eligible and whether they have already had a token. Both ways of failing to establish identity give the same opaque answer, so the token endpoint cannot be used as an electoral-roll lookup by anyone who can spell an identifier. Below that boundary the office may say why: revoked, expired, not eligible, already issued. Its own log records the true reason in every case, and never returns it.

**6 · The office signs what it cannot read.** It applies its token key to `c` and writes the release into a hash-chained log *before* returning anything, so no token can exist outside the public record. What it publishes is a commitment — the hash of the identifier with a random opening — and a count. Never the identifier.

**7 · The voting application collects and unblinds.** It presents `c`, takes the reply, divides out `r`, and is left with the office's signature over the ballot key itself — a key the office has never seen. It verifies that signature before believing it. From here the token authenticates the ballot key to anybody holding the office's public key, and it carries no trace of which blinded ballot key it came from.

**8 · The voter marks a ballot and casts it.** The ballot is signed under the ballot key and submitted with the token. The box checks the token against the office's published key and the signature against the ballot key in the token, and if both hold it records the ballot and returns a signed receipt. The box has no idea who this is.

### 3 · The files a run leaves you

Every one of these is downloadable at the moment it is produced, and they are the exhibit: a stranger holding the public artefacts can recompute the whole result, and a voter holding theirs can prove their own ballot was counted. The names are exact.

**`blinded-key.json`**

Written by the voting application at step 2 and carried to the wallet. It holds the election identifier, the configuration digest and `c` — and nothing else. **It is not the token request.** The request is `[id, c, s]`, which the wallet builds by adding the identifier and its signature, and which the voting application never sees.

**`auth-request.json`**

Written by the wallet: the package it transmitted, so a reader can see exactly what crossed. Keep it beside the blinded key and the two together show the one thing the voting application was not told.

**`release-query.json`**

The signed question *has a token been issued against my identifier?* Signed with the wallet key, because only the citizen may ask it — an unsigned query would turn the release log into a public participation register. It is written by the wallet and asked from the checker, because the check belongs outside the component under audit, and the component under audit is the voting application.

**`ballot-1.json`**

What was submitted: the selection, the token, the ballot key and the signature. The number is the attempt, so a second vote writes `ballot-2.json`.

**`receipt-1.json`**

The box's signed answer: the entry position, the chain head at that moment, and the election it belongs to. Signed under the box's statement key, which is published in the configuration, so anyone can verify it without asking the box anything. This is the file to keep.

**`refusal-1.json`**

Written instead of a receipt when the box declines. The reason is inside the signature, which matters: of the five reasons the box can give, only one ends anything, and a voter needs to be able to show which they were given.

### 4 · Two ways the office learns who you are

The office establishes identity two ways and must not differ by a line in anything afterwards. One request arrives signed by a wallet key the population register holds; the other arrives as a document carrying a qualified electronic signature, where the certificate comes with the signature and the office reads the subject out of it. Both reach the same code below the identity boundary, share one chain, one released set and one register of openings.

That sameness is load-bearing and invisible if broken: two commitments for one citizen are indistinguishable from two citizens, the aggregate audit still balances, and each voter's own check still answers truthfully. No published artefact could catch it. Only the code can.

> **The stand-in wallet is permanent, not a stopgap** (Substituted · `S1`)
> A demonstration cannot ask people in a room to make a legally binding electronic signature over a blinded ballot key they have no way to understand, and upload it to an unaudited site. The qualified signature is non-repudiable and theirs for everything they will ever sign — which is the point of it on the second route and exactly why it cannot be asked of a volunteer. The stand-in exists so the protocol can be shown without anybody signing anything that matters. It is not waiting to be removed.

### 5 · What is published, and when

| When | What is published |
| --- | --- |
| while voting is open | commitments, entry positions, the chain head and running counts — and the release register as commitments, naming nobody |
| on the voter's own lookup | their own ballot record, retrieved with the ballot key, which is a lookup secret until the close |
| at a publication boundary | the running tally, if the election configured a cadence at all. Left unset — the article's default — there is no running tally for anybody, the operator included |
| at the close | every record in clear, accepted and rejected alike, and the final tally |
| never | the release register's commitments are never opened publicly. Their harm is not a running result but a list of who did and did not take part |

#### Three words, not two

A ballot that fails its cryptographic checks is **rejected**, and supersedes nothing. A ballot that passes both is **accepted**, and supersedes the same voter's earlier accepted ballot. Within the accepted, a selection inside the range is **valid** and one outside it is **invalid** — still accepted, still superseding, counted as invalid. Conflating rejected with invalid would let a coercer erase a genuine vote, which is why the three words are kept apart everywhere.

A selection outside the range is a protest ballot, and the tally reports the exact distribution of them rather than one total. The system never interprets what any code means. Requiring voters to agree a code in advance would force organised protest to declare itself before voting opens, which is precisely when a hostile authority is best placed to act on it.

### 6 · What you can check yourself

Three checks, and each must run somewhere the thing it audits does not control. That is why the checker is a separate origin rather than a screen inside the voting application: the selection check audits that application, so it cannot be run by it.

**Was a token issued against me?** Ask with the signed query. An affirmative answer is not believed on its own — recompute the commitment from your identifier and the opening you were given, and look for it at the stated position in the office's published register. A negative answer is signed under the office's statement key. Signing a denial prevents nothing; it makes a denial attributable if it is later contradicted.

**Is my ballot in the box?** The receipt names an entry position and a chain head. Both are checkable against the published ledger by anyone, and the receipt verifies without asking the box anything.

**Does the count add up?** Two numbers: ballots accepted must not exceed tokens released. Both are published while voting is open and neither names anybody. After the close, the whole ledger is downloadable and the result can be recomputed from scratch — by number, not by name. The files carry integers; only the surfaces carry words, so a stranger with the three files can recount the election without this origin telling them what the ballot said.

### 7 · Voting again

A voter may cast again under the same ballot key, as often as they like while the box is open, and only the last accepted ballot counts. This is not a convenience. It is the answer to coercion: a ballot cast while somebody is watching is superseded by a later one cast alone, so a coercer who watched the first cannot know it is the one that counted.

Casting again spends nothing — the token is spent by being *issued*, not by being used — so no second token is needed and none exists. No client is allowed to make the first ballot final, and that is checked in the tests of all three implementations, because a client could otherwise remove the property the whole system is arranged around while every protocol test still passed.

Nor does a refusal make it final. Of the five reasons the box can give for not taking a submission, four leave the voter entitled and the token untouched, and the right thing is to mark again. Only *the box is closed* ends anything.

#### And a reload does not take the ballot away

The same property, one level down. The ballot key *is* the ballot: lose it between the token being issued and the ballot being cast, and that voter's single entitlement is spent on a key nobody holds. The office will not issue a second token, and no part of the protocol can recover one. So a page refresh must not be able to disenfranchise anybody, and it does not — the voting application keeps the run in progress and rebuilds the page from it, step by step, exactly as it stood. Nothing is re-signed and nothing is re-sent; only the display is built again.

You will still be asked whether you want to leave. That prompt and the restore are a pair rather than a contradiction: browsers suppress the prompt when there has been no interaction, ignore it for navigation a script performs, and honour it unevenly on a phone, so it cannot be the only thing standing between a voter and a spent entitlement. It is the warning; the restore is the floor underneath it.

Three things do end a run. **Discard it and start again**, offered in the status line once a ballot has been restored, is the deliberate one — that is the button to press between two demonstrations. Closing the tab is the second: the state is held for the tab's lifetime and no longer, so a key that could cast a ballot is not left on disk after you have finished. And a new election is the third: a restored ballot that names an election nobody is running is dropped rather than shown, because the token it was built with is void from the moment the configuration author minted over it.

### 8 · What is pretended

Every substitution this demonstration makes is written down as a numbered clause, in four kinds: **Substituted**, where a real control is replaced by one that shows the boundary without enforcing it; **Absent**, where something the design needs is simply not here; **Out of scope**, where the question belongs to a body outside the system; and **Exposed**, where something a real deployment would hide is shown on purpose, because it is the only way to see the argument.

The pages and the app cite these clauses, such as `S1` or `A4`, where a reader would otherwise wonder. The ones a demonstration most often has to say aloud: the wallet is a stand-in `S1`; the office consults an identity service it does not build `S2`; whoever can reach the supervision origin is the supervisor `S5`; the declared periods are recorded and not enforced `A4`; the poll's state is in memory until the close `A7`; and every wallet key shipped with the demonstration is published on purpose `X4`.

Keep that list in mind before presenting this to anybody who might mistake it for a product.

