# Take control of what you trust!

Every day something else decides what you should trust: a platform's
ranking, a badge, an algorithm you can't see. FreeTrust turns that around.
**You choose whom to trust and how much. Your own view of the world starts
from you.**

This page walks through the process and links each step to the tool that does
it. Tools marked **today** can be used now. The others say what is missing.

## How it works

Trust starts when **one person or bot rates another**, from 0 (no trust) to 5.
Your own ratings are your personal trust. Personal trust grows into group
trust, and group trust into the trust of an association of groups.

```text
 you rate someone  ─▶  personal trust  ─▶  group trust  ─▶  association trust
  a person or a bot     starts from you     starts from       starts from the
                                            its members       members of its groups
```

The ratings stay the same at every size. Only the starting point grows. One
rule reads them: **you can pass on at most one level less than you have.** So
trust fades with distance, and two strangers can't lift each other up.

## The process

| Step | What you do | Tool | Status |
| --- | --- | --- | --- |
| 1. Be yourself | Make an identity that you own, and prove only what you choose | [BYOID demo](https://rhovision-org.github.io/BYOID/) and its [rules](https://github.com/rhovision-org/BYOID/blob/main/docs/factors.md) | Proof of concept, today |
| 2. Know who it is | Check that an address belongs to the person you mean | [BYOID proof cards](https://github.com/rhovision-org/BYOID/blob/main/docs/rev-proofs.md) | Today |
| 3. See the idea | Choose whom to trust among made-up people, then see it as a group and an association | [Visual RhoBuilder](https://github.com/rhovision-org/visual-rhobuilder/pull/11) | In review |
| 4. Rate a person | Say how much you trust someone, or change your mind | [rhogov](https://github.com/rhovision-org/rhogov/blob/main/docs/user-guide.md#6-trust) on a network, or `/gov trust` in a [quantum-os room](https://github.com/rhovision-org/quantum-os/blob/main/Governance.md) | Today, inside a group |
| 5. Rate with a bot | Let a bot run a check and sign what it found. It counts only as far as someone trusts the bot | [`trust_bot.sh`](https://github.com/rhovision-org/rholo/blob/dev/examples/trust_bot.sh) | Today, for developers |
| 6. See trust from you | Read everyone's ratings with yourself as the starting point | [rholo trust network](https://github.com/rhovision-org/rholo/blob/dev/docs/src/qucalc/trust-network.md) | Today, for developers. Not in rhogov or quantum-os yet |
| 7. Trust as a group | Form a group, weigh its votes by trust, or hand your vote to someone you trust | [rhogov app](https://rhovision-org.github.io/rhogov/) and [user guide](https://github.com/rhovision-org/rhogov/blob/main/docs/user-guide.md), or a [quantum-os room](https://rhovision-org.github.io/quantum-os/) | Today |
| 8. Put it right | Dispute trust that someone hasn't earned | [Censure in rhogov](https://github.com/rhovision-org/rhogov/blob/main/docs/user-guide.md#7-censure) | Today, inside a group |
| 9. Join groups together | Decide across several groups, each with its own trust | [rhogov councils](https://github.com/rhovision-org/rhogov/blob/main/docs/user-guide.md#9-councils-decisions-across-stakeholder-groups) | Today. One trust view across groups is for developers, as in step 6 |

**New here?** Do step 1, then join or start a group in the rhogov app.
**Building something?** Start with the rholo trust network page. It has build
steps, a runnable example and links for each stage.

## What you control

- **Whom you trust, and how much.** Nobody can rate in your name.
- **Changing your mind.** Lower or clear a rating at any time.
- **Where you start.** In your own view, a stranger counts for nothing until
  someone you trust rates them.
- **Which bots count.** A bot has no special standing. You trust it, or you
  don't.
- **Where it runs.** Use your own node, your group's network or a shared one.
  The [rholo page](https://github.com/rhovision-org/rholo/blob/dev/docs/src/qucalc/trust-network.md#who-runs-which-network)
  compares them.

## What to know first

- **Ratings on a network are public**, and the chain keeps old ones. Don't rate
  anyone there if you would not say it openly.
- **In rhogov and quantum-os, a group's trust starts from its admins today.**
  A rating from
  someone nobody has rated carries no weight there. Whether to change that in
  quantum-os is being decided in
  [quantum-os#482](https://github.com/rhovision-org/quantum-os/issues/482).
- **There are two different scores.** BYOID's 0 to 4 is evidence that an
  identity is real. A trust rating of 0 to 5 is one person's or bot's opinion.
- **Trust is not permission or proof.** It doesn't give anyone access, and a
  trusted person can still be wrong.
- **Guard your key.** Moving to a new key and recovering a lost one are planned
  in BYOID ([#2](https://github.com/rhovision-org/BYOID/issues/2),
  [#3](https://github.com/rhovision-org/BYOID/issues/3)). Until then, people
  have to rate your new key again.

## More

- [CAPABILITIES.md](CAPABILITIES.md) tracks each FreeTrust capability,
  including web-of-trust reputation (10).
- [COOPERATIVE.md](COOPERATIVE.md) proposes who should own the platform: the
  people who use it.
- [Levels and trust](https://github.com/rhovision-org/quantum-os/blob/main/docs/levels-and-trust.md)
  explains how a quantum-os room works for everyone, from a child to the people
  leading.
