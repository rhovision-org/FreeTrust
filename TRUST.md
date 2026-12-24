# Take control of what you trust!

Every day something else decides what you should trust: a platform's
ranking, a badge, an algorithm you can't see. FreeTrust turns that around.
**You choose whom to trust and how much. Your own view of the world starts
from you.**

This page walks through the process and links each step to the tool that does
it. Tools marked **today** can be used now. The others say what is missing.

## How it works

1. **Anyone can rate anything, freely.** A person or a bot can rate a person, a
   bot, a group, a file or a claim, from 0 (no trust) to 5. It is always that
   rater's own opinion.
2. **Your view starts from you.** It uses your ratings, and those of people you
   trust. You can pass on at most one level less than you have, so trust fades
   with distance and two strangers can't lift each other up.
3. **A group's rating is what the group decided.** Adding up its members' or
   admins' ratings doesn't give the group's opinion. Until the group decides, it
   has none.
4. **A group should be able to prove its process.** With an open record, others
   check who could take part, the rule, each signed ballot, the count and who
   disagreed, without taking anyone's word for it. **How open to be is the
   group's choice.** The less it shows, the less others can check.
5. **A group may delegate a decision.** The delegation is a capability, with
   limits the group sets. A group can also keep a decision, or some of its
   options, for its members.
6. **An association of groups works the same way.** It decides too, and builds
   on decisions its groups can each prove.

```text
 you rate anything ─▶ your own view ─▶ a group decides ─▶ an association decides
  person or bot        starts from you   and proves how     and proves how
```

A person, a bot, a group or organization, and a federation of them are all the
same here. Each one rates, is rated, and has its own view.

## See the trust flow run

[![The trust flow in Visual RhoBuilder: a person, a group, an organization and a federation each send a rating to one trust part. Seen as the person, trust passes from the group to the organization to the federation.](docs/trust-flow.png)](https://rhovision-org.github.io/visual-rhobuilder/?design=trust)

Here the person rated only the group. The group trusts the organization, and
the organization trusts the federation, so the person's view reaches all three.

[**Try it in Visual RhoBuilder**](https://rhovision-org.github.io/visual-rhobuilder/?design=trust):
press **Play**, answer for each one, then change **See it as**. The same trust
part can be added to any app you design there, such as
[a group or organization vote](https://rhovision-org.github.io/visual-rhobuilder/?design=voting),
where ratings help you read the result and never change the count. The contract
runs in your browser, not on a network.

## The process

| Step | What you do | Tool | Status |
| --- | --- | --- | --- |
| 1. Be yourself | Make an identity that you own, and prove only what you choose | [BYOID demo](https://rhovision-org.github.io/BYOID/) and its [rules](https://github.com/rhovision-org/BYOID/blob/main/docs/factors.md) | Proof of concept, today |
| 2. Know who it is | Check that an address belongs to the person you mean | [BYOID proof cards](https://github.com/rhovision-org/BYOID/blob/main/docs/rev-proofs.md) | Today |
| 3. See the idea | Let a person, a group, an organization and a federation rate each other, then see it from each side | [Visual RhoBuilder](https://rhovision-org.github.io/visual-rhobuilder/?design=trust) | Today, as a try-out in your browser |
| 4. Rate | Say how much you trust someone, or change your mind | [rhogov](https://github.com/rhovision-org/rhogov/blob/main/docs/user-guide.md#6-trust) on a network, or `/gov trust` in a [quantum-os room](https://github.com/rhovision-org/quantum-os/blob/main/Governance.md) | Today, only for members of the same group. Rating anything from your own room is [planned](https://github.com/rhovision-org/quantum-os/issues/484) |
| 5. Rate with a bot | Let a bot run a check and sign what it found. It counts only as far as someone trusts the bot | [`trust_bot.sh`](https://github.com/rhovision-org/rholo/blob/dev/examples/trust_bot.sh) | Today, for developers |
| 6. See trust from you | Read everyone's ratings with yourself as the starting point | [rholo trust network](https://github.com/rhovision-org/rholo/blob/dev/docs/src/qucalc/trust-network.md) | Today, for developers. Not in rhogov or quantum-os yet |
| 7. Decide as a group | Form a group and vote on what it thinks. Hand your vote to someone you trust if you like | [rhogov app](https://rhovision-org.github.io/rhogov/) and [user guide](https://github.com/rhovision-org/rhogov/blob/main/docs/user-guide.md), or a [quantum-os room](https://rhovision-org.github.io/quantum-os/) | Today |
| 8. Prove how it was decided | Let anyone check the ballots, the weights and the count | [rhogov votes](https://github.com/rhovision-org/rhogov/blob/main/docs/user-guide.md#4-voting) | Partly, today: ballots are public and the count can be checked. A check of the whole process is [planned](https://github.com/rhovision-org/quantum-os/issues/484) |
| 9. Put it right | Dispute trust that someone hasn't earned | [Censure in rhogov](https://github.com/rhovision-org/rhogov/blob/main/docs/user-guide.md#7-censure) | Today, inside a group |
| 10. Join groups together | Decide across several groups | [rhogov councils](https://github.com/rhovision-org/rhogov/blob/main/docs/user-guide.md#9-councils-decisions-across-stakeholder-groups) | Today |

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
- **The trust levels in rhogov and quantum-os are not the group's opinion.**
  They are worked out from the admins' ratings and used to weigh votes. In
  both, the first rating turns that weighting on for the whole group.
  [quantum-os#484](https://github.com/rhovision-org/quantum-os/issues/484) and
  [rhogov#158](https://github.com/rhovision-org/rhogov/issues/158) plan to
  change this.
- **A proof shows the process, not that the group was right.** It can't show that
  every key is a different person, or that nobody was pressured. You still
  choose how far to trust the group.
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
