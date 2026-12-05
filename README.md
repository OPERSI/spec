# OPERSI

**Open Payment Evidence, Reconciliation & Settlement Infrastructure**

An open standard for one question: what actually happened to this payment? So that nobody has to go from one institution to another for days to find out where their money went.

Draft v0 · December 2026 · Chioma, with Frank

---

## Why this exists

I worked in banking, in card reconciliation. Part of my job was investigating payments that went wrong.

A customer goes to a pharmacy to buy medication and pays at the POS terminal. Their account is debited, but the terminal shows a failed transaction because of a network issue. The merchant says they haven't received the money. The customer insists they have been debited.

When the customer comes to the bank, we ask for the POS receipt and the transaction identifiers, such as the RRN, and trace the payment across the switches and payment platforms. Sometimes, even after tracing it, it is hard to establish exactly what happened. The records may be inconsistent, incomplete or delayed. Meanwhile the customer can't use their money, the merchant hasn't been paid, and everyone is waiting.

I have seen people come into the banking hall almost crying because they could not get a clear answer about their own money.

The opposite happens too. The POS shows DECLINED, the customer pays again with another method, and days later the bank finds that the merchant was credited for the first payment after all. Customer and merchant end up arguing, and neither of them has a record they can both trust.

People deserve transparency, evidence and a clear path to resolution.

— Chioma

## What OPERSI is

OPERSI is a set of rules for working out, from real evidence, what happened to a card or POS payment. It covers:

- which states a payment can be in, including "unresolved" when the evidence just isn't there;
- what the verified final outcome must respect: if the customer was debited, in the end either the merchant gets paid or the customer gets the money back. Never neither, never both;
- what counts as proof. A POS screen or a debit alert doesn't. A signed record from the institution that holds the money does;
- what the customer and the merchant both get to see: one shared record, with no card numbers and no balances;
- who owes the next answer: when evidence is missing, which institution is expected to provide it, and by when.

OPERSI does not move or settle money. Settlement is in the name because settlement records are part of the evidence. Refunds and corrections stay with the banks and the people authorised to make them. Software, AI included, can help look into a case, but it never decides the outcome.

## What exists today

- [The specification, draft v0](SPEC.md): states, rules, proof, the shared record, and the questions we can't answer yet.

That is all, for now. There is no software, and nothing has been tested with a real bank.

## What we want to build next

Over the next twelve months:

1. A better version of the standard, after talking to people who handle failed payments every day.
2. A way for banks, switches and settlement systems to sign the records they produce, with the customer's consent and through authorised channels such as the Central Bank of Nigeria's open banking framework.
3. A formal model of the rules, to check they hold whatever order things fail in. NPCI, which runs India's UPI, has [written about this approach](https://www.npci.org.in/blog/building-reliable-distributed-systems-with-formal-modelling) for payment systems.
4. An open simulator and a reference checker that use made-up payment records. Anyone can test a system against the rules, or recompute a payment's state from the same evidence, without touching real customer data.

## Who we are

Chioma spent six years in Nigerian banking: three in card reconciliation, three in customer service. She has seen these cases from the bank's side and from the customer's side. She now works in DevOps.

Frank is a software developer. Day to day he works with Crystal, Ruby on Rails and Linux, and he builds infrastructure software.

We are friends, and this started as a conversation between us about why a failed payment should take days to explain.

## Beyond Nigeria

We start in Nigeria because that is where we know the problem. But it isn't only a Nigerian problem: wherever the evidence is split across several institutions, the same thing happens. We want OPERSI to work in other African payment systems too.

## Get involved

If you've dealt with failed payments, from either side of the counter, and something here looks wrong or missing, please open an issue. Even a short one. We'd much rather hear it now.

## Licence

The specification and this README are published under the [Creative Commons Attribution 4.0 International licence (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
