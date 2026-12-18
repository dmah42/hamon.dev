---
title: "who are you"
date: 2026-12-18
draft: false
categories: ["privacy"]
tags:
  [
    "pgp",
    "web of trust",
    "zero knowledge",
    "signal",
    "keybase",
    "ai"
  ]
---

The latest xkcd, [Internet Friends](https://xkcd.com/3338/), ends with Cueball back on his old forum, hiding from an internet full of chatbots. One of his old friends, [standing in for Phil Zimmermann](https://www.explainxkcd.com/wiki/index.php/3338:_Internet_Friends), has a plan: a web of trust, where you only get in if someone you already trust vouches for you[^1]. It works, and Cueball gets his friends back.

I've been thinking a lot about what feeds and follow graphs have done to how we talk to each other online, enough that I [started a campaign about it](https://unfollow.org.uk), so this one stuck with me. Could you actually build it? And would it keep the AI agents out?

Simplistically, and possibly naively: you can build most of it, and no, you can't keep the agents out entirely. You can make it expensive to let one in, though, and make sure someone has to answer for it when it happens. The long version is a tour through what a signature actually tells you, why PGP's web of trust never took off, what Keybase got right, whether a Signal chat counts as meeting in person, and whether zero-knowledge proofs can stop everyone's social graph ending up on a keyserver. It's a long one. Put the kettle on.

## What a signature says

When I sign your key, I'm making a fairly narrow claim: at some point, I checked that this key belongs to you. At a key-signing party, "checked" means looking at your passport and reading fingerprints aloud to each other, which is exactly as thrilling as it sounds.

It doesn't say who holds the private key next week, and it definitely doesn't say who wrote whatever the key signs. Anyone can pipe the output of an LLM through `gpg --clearsign`, and the signature will verify perfectly well.

So the comic is really asking two questions:

- **Proof of personhood**: is there a real, distinct human behind this key? This is the [Sybil problem](https://en.wikipedia.org/wiki/Sybil_attack), and social vouching is one of the better tools we have for it.
- **Proof of authorship**: did a human write this? Cryptography can only tell you which key signed it, which brings you straight back to trusting whoever holds the key.

A web of trust helps a lot with the first and not much with the second. That still leaves something worth having: a network where getting an identity costs a real person's reputation, where problems can be traced back through the vouches, and where handing things off to an agent is at least visible.

People are going to give agents access to their keys, and some will have good reasons: accessibility, translation, not drowning in email. OpenPGP already has the pieces to make that visible. An agent could have its own signing subkey, bound to the person's primary key, with a [notation](https://www.rfc-editor.org/rfc/rfc9580#section-5.2.3.24) on the binding signature saying it's an agent[^2]. Nothing enforces it, but if a community expects agents to have their own labelled subkeys, an agent posting from someone's primary key is a clear breach of that expectation, and there's a person to have a quiet word with.

## Why the web of trust never took off

The web of trust has been around for over thirty years, and it stayed small. Neal McBurnett's [1996 analysis](https://bcn.boulder.co.us/~neal/pgpstat) found 3,100 keys in the strong set, the largest group of keys that can all reach each other through signatures. By 2013 it was [about 53,000](https://diswww.mit.edu/bloom-picayune/crypto/148413). There are, I think, four reasons for that, and they all matter for anyone trying again.

**It's hard to use.** "Why Johnny Can't Encrypt" came out in 1999, and Johnny still mostly can't. GnuPG asks you to understand two different things: *validity*, whether a key belongs to the person it names, and *ownertrust*, how far you trust that person to check other people's keys. By default, a key is valid if it's signed by one fully trusted key or three marginally trusted ones, along a path of at most five hops[^3]. It's a tidy little model. I suspect everyone who has set an ownertrust value on purpose would fit in a fairly small pub, and I'd be in it.

**The infrastructure never forgets.** The SKS keyserver network was designed so that keyservers never delete anything, which made it hard to censor. OpenPGP also puts no limit on the number of signatures a certificate can carry. In June 2019, someone put those two facts together and [flooded the certificates](https://gist.github.com/rjhansen/67ab921ffb4084c865b3618d6955275f) of Robert J. Hansen and Daniel Kahn Gillmor with junk signatures; Hansen's ended up with just under 150,000. Importing a flooded certificate left GnuPG effectively unusable, and since the keyservers couldn't delete anything, the junk stayed.

**The graph is public.** Every signature on a keyserver is a timestamped record that two people met and one vouched for the other. Put enough of them together and you have a permanent, public social graph of security-minded developers, journalists and activists. Nobody set out to build that, but it's what the design added up to.

[keys.openpgp.org](https://keys.openpgp.org/about/faq) dealt with both the flooding and the privacy problem by not publishing third-party certifications by default. That makes sense for a keyserver, and it means the web needs to live somewhere else.

**It worked best small and curated.** Debian is where the model held up best, with what researchers have called a [curated web of trust](https://link.springer.com/chapter/10.1007/978-3-319-57735-7_12): signatures get you considered, and the keyring maintainers decide whether you're in. Hold that thought.

## What Keybase got right

[Keybase](https://book.keybase.io/docs/server) is the most serious attempt I know of to make all this usable, and a lot of it is worth borrowing. Chris Coyne and Max Krohn, who had previously built OkCupid together, started from the observation that people were never going to manage keys the way PGP wanted them to, so they changed what people had to think about.

**Devices.** On Keybase you think about your laptop and your phone. Each device generates its own key pair, and the private half [stays on that device](https://book.keybase.io/docs/teams/puk). A new device is signed in by an existing one. When a device is lost, another one signs a revocation and rotates your per-user key, re-encrypting it for the devices you still have. Paper keys cover the day you lose everything. It's PGP subkeys made friendly, without one long-lived secret sitting behind a password you've reused somewhere.

**Social proofs.** Instead of a passport check, you sign a statement like "I'm `joe` on Keybase and `MrJoe` on GitHub" and post it on GitHub, where anyone can check it. Identity builds on accounts people already have, which is how a lot of us actually know each other online. If I know you from your Mastodon posts, a proof linking your key to that account means more to me than a photo of your driving licence.

**Sigchains and a Merkle tree.** Each account has a public, append-only chain of signed statements: keys added, devices revoked, proofs posted, people followed. All the chains roll up into one Merkle tree, and Keybase published its root to a public blockchain so the server [couldn't show different users different histories](https://css.csail.mit.edu/6.858/2019/lec/keybase-krohn.pdf) without someone noticing. That's key transparency, several years before Signal shipped it.

**Following as vouching.** Following someone meant your client checked their proofs and signed a statement saying so: a web of trust signature for "these proofs checked out at this point".

In 2019, Keybase and the Stellar Development Foundation started giving away cryptocurrency to verified users. You can probably guess what happened next. Old Hacker News and GitHub accounts had been a decent signal of a real person right up until they were worth money, and the giveaway was [ended early](https://decrypt.co/14672/keybase-ends-stellar-airdrop-thanks-hordes-crappy-fake-accounts) because fake accounts were arriving faster than anyone could filter them. In May 2020 [Zoom bought Keybase](https://en.wikipedia.org/wiki/Keybase), and development has slowed a lot since.

What I take from it:

1. Per-device keys and transparency logs handle most of the usability and server-trust problems, and we can reuse them.
2. Social proofs are a good input to trust, but not enough on their own to show someone is a person. They're only as Sybil-resistant as the platform they point at.
3. Once an identity is worth something, people will fake identities. A system that wants to keep agents out needs the cost of getting in to stay higher than the value of being inside.

## Is a Signal chat good enough?

Mostly, yes, with one exception that turns out to matter a lot here.

An in-person key exchange gives you three things at once:

1. **An authentic channel.** Nobody can tamper with a fingerprint you read to me across a table.
2. **A legal identity.** I can check your passport against the name on the key.
3. **A person.** I can see you're there, and that you're who I think you are.

For internet friends, the second one hardly matters. I don't need your legal name; I need to know this key belongs to the person I've been arguing with on a forum for fifteen years. PGP's focus on government ID never quite fit that.

Signal does the first one well. Once I've verified your safety number, anything you send me in that chat, including a PGP fingerprint, is authenticated to the same standard. Until recently, verifying a safety number meant scanning a QR code in person or comparing numbers some other way, which is a key-signing party again. In August Signal added [automatic key verification](https://signal.org/blog/automatic-key-verification/), using key transparency: an append-only log of which keys belong to which accounts, with [Cloudflare and Trail of Bits](https://blog.trailofbits.com/2026/08/11/how-trail-of-bits-helps-verify-the-integrity-of-your-signal-chats/) auditing it so Signal can't quietly give me a different key for you than everyone else sees. That's trusting Signal and two auditors rather than my own eyes, which is a reasonable trade for most people.

The third one is where it gets harder. A Signal chat tells you the messages came from the account, but not who, or what, is typing. An agent that has spent six months being charming in your group chats can send a fingerprint over a fully verified channel. Voice and video calls don't settle it either, now that real-time voice and face cloning is cheap. What protected a key-signing party from a patient AI persona was the room itself.

So the rule I'd use is that **the channel can be remote, but the relationship can't be new**. A Signal exchange is good enough when you already know the person is real some other way: you've met them, you've known them for years, or a mutual friend has met you both. Signal handles getting the fingerprint across; deciding whether to vouch is still up to you.

OpenPGP has been able to record that difference since the nineties, though hardly anyone does. Certifications come in [four types](https://www.rfc-editor.org/rfc/rfc9580#section-5.2.1): generic (`0x10`), persona (`0x11`, no verification), casual (`0x12`, some verification) and positive (`0x13`, thorough verification). A simple convention would be casual for a fingerprint swapped over a verified Signal chat with someone you already know, and positive for in person, with a notation saying which. Trust calculations could then weight them differently. I don't know of any software that does this yet, but the packet format has been ready and waiting for about thirty years.

The other change I'd make is to keep the resulting signature off public keyservers. Send it back to the key's owner over the same chat and let them decide where it goes. keys.openpgp.org already has a version of this, [attested certifications](https://keys.openpgp.org/about/faq), where the key holder approves which third-party signatures get published. That keeps the flooding problem solved without losing the web, and it's halfway to fixing the privacy problem properly.

## Zero knowledge on top of PGP

Ideally, when I turn up at your forum, I'd be able to say:

> My key can be reached from a key you trust through at most three certifications, each at least casual, and none of them revoked. Here's a pseudonym for this forum. I'm not going to tell you my key or who vouched for me.

That gives Sybil resistance without publishing anyone's social graph. It's also not a new idea: Backes, Lorenz, Maffei and Pecina described [anonymous webs of trust](https://www.freehaven.net/anonbib/papers/pets2010/p8-backes.pdf) at PETS in 2010, proving certificate chains in zero knowledge with Camenisch-Lysyanskaya signatures. What's changed is that general-purpose SNARK tooling is now something mere mortals like me can pick up and use. So how feasible is it?

### Real PGP signatures in a circuit

It's possible, but expensive. SNARKs work over a particular prime field and Ed25519 uses a different one, so every field operation has to be emulated with big-integer arithmetic. Electron Labs' circom implementation needs [about 2.56 million constraints](https://ethresear.ch/t/verify-ed25519-signatures-cheaply-on-eth-using-zk-snarks/13139) to verify one Ed25519 signature. OpenPGP also hashes the signed data with SHA-2, which circuits really don't enjoy: in Sui's zkLogin, which verifies an RSA-signed JWT, SHA-2 accounts for [around 750,000 constraints](https://arxiv.org/pdf/2401.11735). Older RSA keys add big-integer modular exponentiation on top.

A three-hop path needs three of those, so something like eight million constraints. I'd expect that to take minutes to prove on a decent machine, with a lot of memory. That's fine once, but too slow to do for every message.

### Prove once, then use something cheaper

The way around that is to split it into two stages:

1. **Enrolment**, which is expensive but rare. You prove once that you hold a key within $k$ hops of the community's root keys through valid PGP certifications, without revealing the key or the path. In the same proof you commit to a new secret for this community, and the community adds that commitment to a group: a Merkle tree of commitments, as in [Semaphore](https://pse.dev/blog/rate-limiting-nullifier-rln).
2. **Participation**, which is cheap. Each post comes with a proof that you know the secret behind one of the tree's leaves, using a SNARK-friendly hash like Poseidon. Those circuits are [around ten thousand constraints](https://arxiv.org/pdf/2505.12144), small enough to prove on a phone.

Path length varies, which a fixed circuit doesn't like. You can pad to a maximum depth, or use a folding scheme like Nova to add one hop at a time.

### Rate limiting

This is the part I'm most excited about. We can't stop someone giving their credential to an agent, but we can make sure that credential only ever produces about one person's worth of output.

[Rate-Limiting Nullifiers](https://rate-limiting-nullifier.github.io/rln-docs/what_is_rln.html) (RLN) do this with Shamir secret sharing. Your identity secret $a_0$ is the intercept of a line whose slope comes from the secret and the current epoch. Each message reveals one point on that line, with $x$ taken from the message:

$$y = a_0 + H(a_0, \text{epoch}) \cdot H(m)$$

One point per epoch reveals nothing. Two points from the same epoch let anyone work out $a_0$, which exposes your secret and gets you removed from the group[^4]. Set the limit to something a person would do, like a few posts an hour, and an agent using your credential is held to your pace. Ten agents on one credential lose it.

This is the most realistic version of keeping agents out that I can come up with. They can't be excluded, but each one can be tied to a vouched-for person and limited to roughly what that person could write themselves.

### Revocation and accountability

Hiding the path raises two new problems.

**Revocation.** If I don't reveal which certifications I used, you can't check whether any have been revoked. One option is a public sparse Merkle tree of revoked certification hashes, with each hop in the proof showing it isn't in the tree. A simpler one is to make membership expire: everyone re-enrols each month against the current revocations, and stale leaves drop out.

**Accountability.** Part of what makes a web of trust work is that responsibility runs back along the chain, and zero knowledge hides the chain. Verifiable encryption can restore some of it: at enrolment, you encrypt the identity of the person who vouched for you to a threshold key held by the community's moderators, and prove in the same SNARK that the ciphertext is correct. Three of five moderators could open it if someone turns out to be running a bot farm; nobody else can. That's a governance decision as much as a technical one, and each community would have to make it for itself, ideally in its published rules as well as in the circuit.

## Putting it together

Almost everything this needs exists today. Here's how it would look from one person's point of view:

1. **Keys.** A primary OpenPGP key kept offline, with a signing subkey per device, as Keybase did. An agent gets its own subkey, with a notation saying so.
2. **Vouching.** People certify each other in person (`0x13`) or over a verified Signal chat with someone they already know (`0x12`), with a notation recording which. The signature goes back to the key's owner, not to a public keyserver, so everyone keeps their own certifications.
3. **Community roots.** Each community publishes a few root keys, usually its founders or moderators, and its rules: maximum path length, minimum certification type, rate limit, and how many moderators it takes to open an escrowed voucher. Debian's curated web of trust, at the size of a forum.
4. **Enrolment.** You prove you're reachable from a root under those rules, commit to a new community secret, and include your voucher's identity encrypted to the moderators' threshold key. Membership lasts a month, then you re-enrol against current revocations.
5. **Posting.** Each post carries an RLN proof. Your pseudonym stays the same within the community and can't be linked to other communities or to your key.
6. **When something goes wrong.** Going over the rate limit removes you automatically, because your secret is now public. Abuse under the rate limit goes to the moderators, who can open the escrow and talk to your voucher. Your voucher can revoke their certification, and you won't be able to re-enrol next month.
7. **Keeping it honest.** The community's member-tree and revocation roots go into an append-only transparency log, so it can't show different members different trees. It's the same pattern Keybase used for sigchains and Signal now uses for keys.

The one piece I can't find is the enrolment circuit in step 4: something that parses real OpenPGP signature packets and walks a certification path. The parts exist (Ed25519 and SHA-2 circuits, RSA circuits from zk-email, folding schemes for variable length), but I haven't found anyone who has put them together for OpenPGP. If you know of something, please tell me before I go and write it myself.

## What it still can't do

Even if all of that worked, some things would be left:

- **Authorship.** A vouched-for person can still post whatever their model wrote. RLN limits how much, which helps, but the content itself is still up to them.
- **Selling vouches.** Once membership in a good community is worth something, some people will vouch for strangers for money. Escrowed accountability makes that risky for the seller, and that's probably as far as it goes.
- **Patient personas.** All of this depends on people judging other people, and an agent that has been kind to someone for a year will eventually get vouched for. The "relationship can't be new" rule only helps if people stick to it.
- **Newcomers.** A web of trust works well if your friends are already in it. If you're new to a country, a field or the internet, you start outside every graph. A community using this needs a way in for people without connections, and has to accept the risk that comes with that.

I don't think any of these sink the idea. They do tell you where it fits: small communities of people who mostly know each other, or know someone who does, with rules they've chosen together. That's also the part of the old internet I'd most like back.

I'm tempted to build the enrolment circuit, mostly to find out how long the proofs really take. If I do, I'll write it up here. In the meantime, if you want to swap keys, you know where to find me.

Hello, internet friends.

[^1]: PGP came out in 1991, and the web of trust turned up in the PGP 2.0 manual a year later. Some ideas take a while

[^2]: something like `agent@example.org=true`. User-defined notation names have to include a domain you control, which is as good an excuse as any to buy another domain

[^3]: `--completes-needed 1`, `--marginals-needed 3` and `--max-cert-depth 5`, if you were wondering

[^4]: in the RLN spec the slope is a Poseidon hash of the secret and an external nullifier derived from the epoch and the app, and the nullifier you publish is a hash of the slope, so two messages in one epoch share a nullifier and are easy to spot
