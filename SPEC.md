# OPERSI: Open Payment Evidence, Reconciliation & Settlement Infrastructure

Specification, draft v0, December 2026. Feedback welcome.

Authors: Chioma, with Frank.

In card reconciliation, most of the cases Chioma handled came down to one question: what actually happened to this payment? This document is our attempt to answer it in a way that everyone involved can check.

It is an early draft. It has definitions and rules, nothing more. None of it has been built or tested with a real bank yet, and we say so where it matters.

We tried to keep it readable: a merchant, a reconciliation officer and a developer should be able to read the same rule and agree on what it means.

## The problem in one paragraph

When a card or POS payment goes wrong, nobody holds the whole truth. The customer's bank knows whether the account was debited. The acquirer and the settlement system know whether the merchant was credited. The POS terminal only knows what it showed on its screen. Today these pieces are put together by hand, often days later, while the customer and the merchant stand on opposite sides of a counter with no shared record to look at.

## Who is involved in a card payment

The customer pays. The merchant sells.

The issuer is the customer's bank. It approves the payment and takes the money from the customer's account.

The acquirer is the merchant's bank or payment provider. It runs the POS terminal and passes the money on to the merchant.

The switch carries messages between acquirer and issuer. In Nigeria this is usually NIBSS or Interswitch.

Settlement is the later step in which the money actually moves between institutions and the merchant is credited. It often happens the next day.

## Four principles

1. Evidence decides, not opinions. An outcome is established only by records from the institutions that hold them.
2. Never guess. When the evidence is not there yet, the answer is "we don't know yet".
3. One truth for both sides. The customer and the merchant see the same record.
4. People decide what happens to money. The standard makes evidence clear. Refunds and corrections stay with authorised institutions.

## A worked example

The names and numbers are made up. The situation is the kind Chioma dealt with at the bank.

It is 14:02 at a small pharmacy in Lagos. Amaka buys medicine for ₦8,500 and taps her card on the POS terminal.

Her bank approves the payment and places a hold on ₦8,500 in her account. But the approval message is lost on the way back, the terminal waits, times out, and shows DECLINED. Following its normal procedure, the terminal also sends a request to reverse the payment.

Amaka sees DECLINED and pays again. At 14:03 the second attempt goes through and the screen shows APPROVED. She leaves with her medicine.

That evening she sees ₦17,000 missing from her available balance.

Here is what the evidence says, one record at a time, and what OPERSI concludes from it.

- First attempt, 14:02. Amaka's bank has placed a hold of ₦8,500. The POS screen said DECLINED, but a screen is not evidence of what happened to money. A reversal was requested, but Amaka's bank never answered it. State: `pending`.
- Second attempt, 14:03. Another hold of ₦8,500. State: `pending`.
- Next day, settlement. The pharmacy is credited for both attempts, and Amaka's bank posts both debits. Both attempts are now `successful`. The reversal request from 14:02 is still unanswered. Because the pharmacy was credited, the reversal must not be applied: if Amaka got the money back as well, Rule 1 would be broken (both) and the attempt would be flagged `needs_correction`. So the request stays in the record as an open item, with Amaka's bank named as the institution that owes the answer.
- Rule 2 applies: same terminal, same amount, 61 seconds apart. OPERSI flags a possible duplicate payment. It does not decide. A person at the bank confirms that both attempts were for one purchase, and the correction follows the normal rules.

Now change one detail. Suppose the settlement records show the pharmacy was credited only for the second attempt. Then the first attempt is a case of "debited but not credited", and Rule 1 applies: the money must go back to Amaka. If no institution establishes the outcome within the time limit, the attempt becomes `unresolved` and is escalated.

Either way, Amaka and the pharmacist look at the same record.

## Words used in this specification

The key words MUST, MUST NOT, SHOULD and MAY are used as described in RFC 2119.

A payment attempt is one authorisation request and everything that follows from it. It is identified by a combination of values such as the retrieval reference number (RRN), terminal ID, date and amount. The exact set of identifiers is an open question.

A purchase is what the customer meant to buy. One purchase may involve several payment attempts, as in the example above.

An evidence record is a statement by one institution about one event: an account debited, a merchant credited, a reversal posted.

The shared record is what OPERSI produces for each payment attempt: the evidence found, the state reached, the rules triggered, what is still missing, and who is expected to provide it.

## States

Every payment attempt is in exactly one of these states.

`pending`: the attempt exists, but the evidence does not yet establish an outcome. Every attempt starts here.

`successful`: the customer was debited and the merchant was credited.

`failed`: the customer was not debited.

`reversed`: the customer was debited, a reversal or refund was confirmed and the money is back in the customer's account, and the merchant was not credited, or the credit was returned.

`disputed`: evidence records contradict each other.

`unresolved`: no outcome could be established within the applicable time limit.

An attempt MUST NOT leave `pending` without the evidence its new state requires.

Three states are final outcomes: `successful`, `failed` and `reversed`. Two are not: `pending` and `disputed`, which must still move to a final outcome. `unresolved` is not an outcome either. It means the time ran out and the case has been escalated to people who can establish what happened.

If funds were held and then released without any debit being posted, the attempt is `failed`.

When an attempt is `pending`, `disputed` or `unresolved`, the shared record MUST say why: which evidence is missing or contradictory, and which rule applies.

## Flags

A state says what the evidence shows. A flag says that something needs a person's attention. An attempt can carry a flag in any state.

`needs_correction`: the evidence shows a rule has been broken, for example the merchant was credited and the customer was also refunded for the same money.

`possible_duplicate`: this attempt may belong to the same purchase as another successful attempt.

Flags never change money on their own. They tell an authorised person where to look.

## Rules

Rule 1: never neither, never both. If the customer was debited for a payment attempt, the attempt MUST end with either the merchant credited or the customer credited back through a confirmed reversal or refund. It MUST NOT end with neither. It MUST NOT end with both the merchant credited and the customer reversed or refunded for the same money. If the evidence shows either situation, the attempt MUST carry the `needs_correction` flag.

Rule 2: one purchase, one payment. When two or more successful attempts appear to belong to the same purchase, the system SHOULD give each of them the `possible_duplicate` flag. Because it cannot know for certain that two attempts belong to one purchase, it MUST NOT treat the flag as a conclusion. A person confirms.

Rule 3: a final answer in time. Every attempt MUST reach a final outcome within the applicable time limits, for example those set by the Central Bank of Nigeria (CBN). An attempt that does not becomes `unresolved` and MUST be escalated.

Rule 4: evidence, not guesses. Outcomes MUST come from authenticated evidence and explicit rules. Software, including AI, MAY help read receipts, classify records or spot anomalies. It MUST NOT decide an outcome.

## What counts as proof

A posted debit is proven by a ledger posting record from the customer's bank. A hold, a debit alert, a POS receipt or a customer's word alone does not prove it.

A merchant credit is proven by a settlement record from the acquirer or the settlement system. An APPROVED screen does not prove it.

A decline is proven by the bank's authorisation response together with the absence of a debit posting. A DECLINED screen does not prove it, as Amaka's first attempt shows.

A reversal is proven by a reversal posting from the customer's bank. A reversal request only proves that someone asked. See the three steps of a reversal below.

A switch response proves that a message passed through the switch. It says nothing about what happened to the money.

In every case, proof comes from the institution that holds the record, and the strongest proof is signed (see Trusting the evidence).

The shared record can also list things that are not proof, such as what the POS screen showed, so that everyone can see them. They are kept for context. They never decide a state.

## Three things that are easy to confuse

When a customer says "I was debited", it can mean three different things. OPERSI keeps them apart.

1. Funds held. The issuer has reserved the money after authorisation. The customer can no longer spend it, but the final debit may not have been posted yet.
2. Debit posted. The issuer's ledger records the debit.
3. Final outcome. The merchant has been credited, or the customer's money has come back through a verified reversal or refund.

A customer can experience the money as gone already at step 1. So the shared record MUST track both what the customer sees, the impact on the available balance, and what the ledger actually records. A debit alert or notification alone MUST NOT be treated as proof that a debit was posted.

This is how it worked in the Nigerian bank where Chioma did card reconciliation: customer debits appear in the bank's records. When the reconciliation reports from NIBSS or the relevant switch arrive, the transactions are reconciled and matching entries are posted to the bank's internal accounts. From there, a failed transaction is credited back to the customer, and for a successful one the merchant is credited and no refund is due.

Not every Nigerian POS transaction necessarily follows the same authorisation and posting sequence, and there is no standard figure yet for how long an unreleased hold lasts. Both must be checked against bank ledger records, card scheme rules and the settlement process before this part of the specification is final.

## The three steps of a reversal

A reversal is easy to confuse in the same way. OPERSI keeps three steps apart.

1. Reversal requested. The terminal, the acquirer or the switch asks for the payment to be reversed, for example after a timeout. This only proves that someone asked.
2. Reversal confirmed. The customer's bank accepts the request and records the reversal in its ledger.
3. Customer credited. The money is back where the customer can use it: the hold is released, or the posted debit is credited back.

Only step 3 means the customer has the money back. A request without a confirmation stays an open item, with the customer's bank named as the institution that owes the answer.

## The shared record

This is what the shared record for Amaka's first attempt could look like, the day after the payment. Field names are illustrative and will change.

```json
{
  "attempt": {
    "rrn": "000000123456",
    "terminal_id": "LAG-PH-0042",
    "date": "2026-11-12",
    "amount": 8500,
    "currency": "NGN"
  },
  "evidence": [
    {"id": "ev-1", "type": "funds_held", "from": "issuer", "time": "2026-11-12T14:02:10+01:00", "signature": "valid"},
    {"id": "ev-2", "type": "pos_displayed_declined", "from": "terminal", "time": "2026-11-12T14:02:41+01:00", "signature": "none"},
    {"id": "ev-3", "type": "reversal_requested", "from": "acquirer", "time": "2026-11-12T14:02:42+01:00", "signature": "valid"},
    {"id": "ev-4", "type": "merchant_credited", "from": "settlement", "time": "2026-11-13T09:15:00+01:00", "signature": "valid"},
    {"id": "ev-5", "type": "debit_posted", "from": "issuer", "time": "2026-11-13T09:40:00+01:00", "signature": "valid"}
  ],
  "state": "successful",
  "rules_triggered": ["rule_2"],
  "flags": ["possible_duplicate"],
  "open_items": [
    {"missing": "reversal_response", "expected_from": "issuer", "due": "to be defined from CBN rules"}
  ],
  "linked_attempts": ["000000123457"]
}
```

The record holds no card number and no account balance. The customer and the merchant see the same record. Each due date sits with the missing item it belongs to. All values here are invented.

## Who owes the next answer

In real cases, the customer's bank and the merchant's bank often refer the matter to each other, and the case drags on for weeks because nobody can say who should act next.

So for every piece of evidence that is missing, the shared record MUST say which institution is expected to provide it and, where a time limit applies, by when. If that time passes, everyone looking at the record can see who has not answered.

OPERSI cannot make an institution act. Time limits and penalties are set by regulators such as the Central Bank of Nigeria. What it can do is show, to everyone, who is holding the next answer.

## Trusting the evidence

Each evidence record SHOULD carry the identity of the institution that produced it, a reliable timestamp, and a digital signature, so that anyone can check the record was not changed. How institutions would sign records, and how their keys would be trusted, is the hardest open question in this project.

The same evidence record can arrive more than once, for example when a message is resent after a timeout. It MUST count once. Each evidence record therefore needs its own identifier, so that a repeat can be recognised.

A repeated record is not a new payment attempt. A repeat is the same record, from the same institution, with the same identifier. A new attempt, like Amaka's second payment, has its own authorisation and its own evidence. Repeated records are counted once; separate attempts are always kept apart. If two attempts may belong to the same purchase, Rule 2 flags them and a person decides.

## Privacy

The shared record MUST let the customer and the merchant see the same outcome without exposing private details such as full card numbers or account balances.

Access to evidence SHOULD rely on the customer's consent and on authorised channels, such as the open banking framework of the Central Bank of Nigeria.

Test data published with this project MUST be synthetic. Real customer records are never published.

## How we will check these rules

Checking a few cases by hand is not enough. Real failures happen in orders nobody thought of.

So the rules in this specification will be written as a formal model, a precise mathematical description of how a payment attempt can move between states. A model checker can then explore every order in which messages can be lost, delayed, repeated or reversed, and show whether any of them breaks a rule. NPCI, which runs UPI, India's instant payment system, has [written about using this approach](https://www.npci.org.in/blog/building-reliable-distributed-systems-with-formal-modelling) to check reconciliation and settlement protocols.

The same cases will feed an open simulator with synthetic payment records, so that anyone can test a system against the rules without touching real customer data.

## What this draft does not cover

It does not make refunds happen. That remains with authorised institutions under the applicable rules.

It does not connect to any live bank or switch.

It is not a consumer application.

It starts with card and POS payments in Nigeria, but it is written so that it can extend to other instant payment systems in Africa.

## What we don't know yet

1. Which identifiers uniquely define a payment attempt across all institutions involved?
2. Which institutions can produce signed evidence today, and through which channels?
3. Which time limits apply to each kind of case under current CBN rules?
4. Where should a disputed case go, and who decides it?
5. How can a possible duplicate payment be detected without false alarms?
6. Do all Nigerian POS transactions follow the same hold and posting sequence, and how long can an unreleased hold last?
7. Who produces the shared record, and why should both sides trust them? Because the rules and the evidence format are public, anyone holding the same signed evidence should be able to recompute the record and check it. Whether a bank, a neutral third party or the customer's own app should do this is still open.

If you work with payments and something here is wrong, please tell us by opening an issue. A short note is fine.

## Licence

This specification is published under the Creative Commons Attribution 4.0 International licence (CC BY 4.0): https://creativecommons.org/licenses/by/4.0/
