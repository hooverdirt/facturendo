<p align="center">
  <img src="docs/pics/logo/logo-collie.svg" alt="facturendo's logo: a border collie with a bitten bill in her mouth" width="160">
</p>

<h1 align="center">facturendo</h1>

<p align="center"><strong>My dog ate my bills.</strong></p>

## In one line

A self-hosted bill tracker for one household: type a bill in once, see what's due and what's paid, and never dig the paper out again.

## Why it exists

My wife used to do the billing. Then she handed it to me. It turns out I'm terrible at it, and I hate it. 

So I did what any reasonable person would do: I spent far more time writing software to pay the bills than paying the bills would ever take.

facturendo is the result. You enter a bill once, it tells you what's due, and you stop thinking about it until it asks. It's not trying to be the next big finance app. It runs on one household's own computer, and it's open source, in case anyone else got handed the bills too. 

You can add multiple households too - that's up to you. I just want to take care of my own bills.

## What it does
- **Enter a bill once.** Everything off the invoice in one go: payee, amount, due date, invoice number. Recurring bills make their own invoices on schedule.
- **See what's due.** The Overview shows what's overdue, what to pay now (counting the days your bank takes), and what's coming up, with "you pay" and "paid automatically" totals.
- **Pay in a click.** Record a payment from the account it came from; pay several invoices at once; fix or undo a payment if you got it wrong.
- **Paid automatically.** Pre-authorised debits (the car payment) are recorded on their due date by themselves.
- **Your accounts, like the bank shows them.** Chequing, savings, credit cards and loans, with balances, transactions and "match to bank".
- **Card purchases, without double counting.** Paid something with the VISA? Keep it for your records ("Paid with VISA"); the VISA bill stays the one that counts.
- **Payees with everything you need.** Logo, phone (tap to call), website, customer number with Copy, and all their bills on one page.
- **A household, not just a login.** Invite people with a QR code; Owners, Members and Viewers each see what they should. (Yes, she can still check up on me.)
- **Yours.** Runs on your own computer with Docker, or compile it yourself and hack on it; your data stays in your own PostgreSQL database, backed up on every start.

## Principles
1. **Entering bills should be easy.** Type only what changes. If a step makes you think about which option to pick, it's the wrong step.
2. **The computer does the maths.** Totals, due dates and balances come from the server, never from guesswork. Mine included.
3. **Nothing is silently changed.** Payments are never edited in place; a fix is recorded as a fix, so the history stays true.
4. **Your data, your machine.** Self-hosted; reach it from your phone over your own private VPN, not the open internet.
5. **Plain words.** Bills, invoices, payments. No accounting jargon.

## Who it's for
- One household that wants its bills in one place and paid on time.
- Anyone who was handed the bills and would rather not be.
- People who'd rather run it themselves than hand their bills to a company.
- Not for: businesses, accountants, or anyone wanting bank syncing and budgets out of the box.

## Coming
- **Recap**: look back at what you spent, by category (this month first). _Brace yourself._
- **Attachments**: keep the invoice PDF or a photo with the bill. _Your harddisk will be pleased with this_
- **Two-factor sign-in**, then sign-in for a phone app. _I'm saying something smart here, really_
- **Maybe**: read an invoice photo and fill in the bill for you (no cloud required). _OK, I made this up!_
- **An animated GIF of a happy developer tracking his bills through facturendo.** Acceptance criteria: the developer is visibly happy; the bills are visibly tracked; nobody is crying. Status: blocked on finding a happy developer doing billing.

## Still to decide actual slogan
- The tagline under the name (a few options): "Your bills, entered once." · "Bills, without the paperwork." · "The household bill book, self-hosted." · "For whoever got handed the bills.", "Entering bills should be easy!"
