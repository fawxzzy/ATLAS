<!-- Source: Claude Doc 'Bills app design doc' https://claude.ai/artifact/4jEeN7mtkhmhJGk3Aaxdip rev 38, signed off 2026-12-29. Copied verbatim 2026-12-29 as the Fawxzzy Finance app spec. Phase 1 = everything except bank CSV import and email reading. -->

# Bills app design doc

Dec 29, 2026 · @Fawxzzy

## Purpose

The app answers one question first: what is due before my next paycheck, and what is left after it. Everything else (calendar, summaries, editing) supports that answer.

It is built on how a paycheck-to-paycheck budget already works on paper:

- **Per bill:** name, due day of the month, monthly amount, balance left, and what pays it (a checking account, a card, savings).
- **Paydays:** every other Friday from a fixed anchor date.
- **Main number:** “Bills due by next pay”, the sum of every bill due from today through the next payday, even when that window crosses a month end.
- **Monthly block:** take-home for a 2-paycheck month, minus bills, minus a savings target, then what is left per month and per week, before food and gas.

What a spreadsheet can’t do, and the app must:

- Track whether each bill was actually paid.
- Handle bills that are not monthly (weekly, yearly, one-time).
- Handle 3-paycheck months without dropping the extra check.
- Keep confirmed numbers apart from predicted or estimated ones.
- Show each pay cycle with the paycheck at the top and what is left at the bottom.

## Core concepts

The app is built on four things, and every screen is a view of them.

| Thing | What it is | Example |
| --- | --- | --- |
| Bill | Money going out on a schedule | Car payment, $460 on the 8th |
| Paycheck | Money coming in on a schedule | Every other Friday |
| Occurrence | One dated instance of a bill or paycheck | Car payment due Jan 8, 2027 |
| Cycle | The stretch from one payday to the next | Jan 8 to Jan 22 |

Bills and paychecks are the templates you edit. Occurrences are generated from them, and each occurrence can be marked paid or received, skipped, or changed (a different amount this time) without changing the template. A cycle groups the occurrences that land inside it, which is what the home screen shows.

### Worked example

A sample cycle as the home screen would show it (made-up numbers):

| Line | Date | Amount |
| --- | --- | --- |
| Paycheck (main job) | Fri, Jan 15 | $2,000.00 |
| Rent | Jan 17 | $900.00 |
| Car payment | Jan 20 | $350.00 |
| Phone | ~Jan 22 | $60.00 |
| Streaming (card) | Jan 25 | $15.00 |
| Set-aside: groceries to savings | Jan 15 | $200.00 |
| Left over (planned) |  | $475.00 |

The app holds no one’s real data in its code or test data. A person’s own bills and accounts only ever go into their own account.

## Bills

A bill is added in a step-by-step form, one field per step, then shown on one review screen where any field can be edited before saving.

| Field | Required | Notes |
| --- | --- | --- |
| Name | Yes | Free text |
| Amount | Yes | Fixed, or an estimate for variable bills |
| Repeats | Yes | Daily, weekly, every 2 weeks, twice a month, monthly, every N months, yearly, one-time |
| Due rule | Yes | A day of the month (the 8th), a weekday (every other Friday), or a date |
| Paid from | No | One of your accounts (see Accounts) |
| Icon and color | No | Picked from a set; used on the calendar and list |
| Bill type | Yes | See below |
| Start and end dates | No | End date is what makes a fixed-term bill end |
| Balance left | Payoff only | Goes down as payments are marked paid |
| Balance as of | Payoff only | The date that balance was true, so an old number is labeled old |
| Interest rate | No | Payoff only; used to show an estimated payoff date |
| Auto mark paid | No | Off by default. On means it marks itself paid once its date passes, so you don’t have to |
| Category | No | Housing, car, loans, subscriptions, utilities, other |
| Notes | No | Free text |

### Bill types

- **Fixed:** same amount on the same schedule forever (Spotify).
- **Fixed term:** same amount until an end date (insurance policy, a 12-month plan).
- **Variable:** amount changes each time; you enter the real amount when you mark it paid (power bill).
- **Payoff:** a balance you pay down; the app shows what is left and when it ends at this rate (car loan, student loans).
- **One-time:** a single date (a registration fee).

## Paychecks

Paychecks use the same add flow and review screen as bills, and you can have more than one (a second job, a side gig).

| Field | Required | Notes |
| --- | --- | --- |
| Name | Yes | Main job, side work |
| Amount | Yes | Take-home; can be an estimate |
| Repeats | Yes | Weekly, every 2 weeks, twice a month, monthly, irregular, contract, one-time |
| Anchor date | Yes | One real payday the schedule counts from |
| Deposits to | No | Same account list as bills |
| Start and end dates | No | A contract that ends |
| Icon and color | No |  |
| Holiday rule | No | When payday falls on a weekend or bank holiday: the business day before (default) or after, set per paycheck |

A paycheck occurrence can be marked received with the real amount, so the cycle shows what actually came in, not the estimate. An irregular paycheck has no schedule; you add each one when it lands.

## Set-asides

A set-aside is a fixed amount moved out of each paycheck into one of your own accounts, like $200 each payday for groceries and gas. It is a transfer, not spending: it lowers what is left in the cycle but is never counted as a bill or a loss.

| Field | Required | Notes |
| --- | --- | --- |
| Name | Yes | Food and gas |
| Amount | Yes | Per paycheck |
| Moves to | Yes | One of your accounts |
| From paycheck | No | Which paycheck it comes out of, if you have more than one |
| On or off | No | Off keeps it saved but out of the math |
| Icon and color | No |  |

The cycle screen shows set-asides as their own group between bills and what is left.

## Everyday spending

Spending that isn’t a bill (groceries, gas, eating out) is handled two ways, both optional:

- **Daily allowance:** an amount per day you expect to spend, like $30. The cycle takes it out of left over for every day in the cycle, so left over shows what’s free after normal spending.
- **Quick log:** a fast entry at the end of a day or week: one total, or a few amounts with a category. No receipts or bank link needed.

With both on, the cycle shows the allowance against what you logged, so you can see if you’re over or under. Logged spending is never counted as a bill.

## Accounts

Every bill, paycheck and set-aside points at an account from your own list. An account is a nickname, a type and optional last few digits, never the full number.

| Type | What it means in the math | Example |
| --- | --- | --- |
| Checking | Cash; bills paid from it come out of the cycle | Main checking |
| Savings or money market | A place set-asides land; moving money in is not spending | Groceries fund, Savings |
| Credit card | A bill charged here counts once, on its own date; the card payment itself is not counted again | Visa |
| Loan | The account a Payoff bill pays down | Car loan |
| Cash | Paid by hand |  |

Name accounts however you like: a nickname, the bank’s name, last digits, or nothing more than “Savings”.

### Balances

Each account can hold its real balance, typed in by you and updated whenever you want, with the date you last updated it. From there the app projects each account forward: plus what the paycheck split sends in, minus the bills paid from it. The snapshot then shows, per account, what should be there after this cycle’s bills.

### Paycheck split

A paycheck can be split across accounts on payday, the way you already move money by hand. Each part is a fixed amount or “whatever is left”:

- $200 to the groceries account
- enough to cover this cycle’s bills stays in checking
- whatever is left goes to savings

Set-asides are the fixed parts of this split. The split is optional: with none set, the whole paycheck lands in its deposit account. On the cycle screen each bill also shows the account it is paid from, so you can see which account needs the money on that date.

## Screens

1. **Cycle (home):** the current pay cycle, read top to bottom. Paycheck at the top, then each bill due in the cycle in date order, then what is left at the bottom. Swipe a bill to mark it paid; paid bills move to a Cleared group with the amount actually paid. Arrows step to the previous or next cycle.
2. **Calendar:** a month grid. Each day shows dots in the bill’s color, paydays marked differently, paid bills dimmed. Tap a day to see its bills and mark them.
3. **Summary:** totals for a chosen period (day, week, cycle, month, year): money in, bills out, paid so far, still due, and left over. Can be split by category or by what pays it.
4. **Bills list:** every bill and paycheck, with search, filter (type, category, paid from, active or ended) and sort (due date, amount, name). Add, edit, pause and delete from here.
5. **Add or edit:** the step-by-step form and its review screen.
6. **Settings:** account list for Paid from, categories, savings target, theme, and data export.

On the Cycle screen, confirmed amounts (marked paid or received) and expected amounts (from the template) are always labeled apart.

## Marking paid

Phase 1 is manual: swipe or tap to mark a bill paid, with the amount and date filled in from the template and editable. Nothing is ever assumed paid. Only a bill with Auto mark paid turned on marks itself paid once its date passes, tagged “auto” so you can tell it apart.

Later phases add matching, all done by the app’s own rules with no AI and no paid services:

- **Bank statement upload:** import the CSV your bank lets you download; the app matches rows to bills by name, amount and date, and you confirm each match.
- **Email reading:** a later option that reads payment confirmation emails, if it can be done for free and inside the app.

### How sure each number is

Every occurrence carries a status, and the cycle screen shows it, so a planned number is never mistaken for a confirmed one.

| Status | Means | Shown as |
| --- | --- | --- |
| Expected | Comes from the template; date not reached | Normal |
| Estimated date | The date is a guess (“around the 5th”) | A ~ before the date |
| Unconfirmed | The date has passed and nobody marked it | Amber, counted as still owed |
| Auto-marked | Auto mark paid is on and the date passed | In Cleared with an auto tag |
| Paid | You marked it, or a bank file match you approved | Moves to Cleared |
| Skipped | Not happening this time | Struck through, not counted |

A paycheck has the same set: Expected, Unconfirmed (payday passed, not marked received), Received with the real amount.

## Rules the math follows

- **Cycle left-over:** paycheck, minus every bill due before the next payday, minus set-asides. This is a plan, not the cash in your account.
- **Late bills:** an Unconfirmed bill from an earlier cycle rolls into the current one as overdue until it is marked.
- **Credit cards:** each bill charged to a card counts once, on its own date. The card’s own payment is not counted again.
- **Transfers:** moving money between your own accounts (set-asides, savings) is never spending.
- **Holidays:** a payday on a bank holiday follows the paycheck’s holiday rule, and the cycle shows the shifted date.
- **Month view:** the sum of every cycle that starts in that month, so a 3-paycheck month shows its extra check instead of hiding it.
- **Yearly bills:** counted only in the cycle they land in (a $49 yearly gym fee), never spread across months unless you turn on “save for it”.
- **Paused bills:** kept with a reason (“cancelled”, “someone else pays”) and left out of every total.

## Platform and build

- **App type:** installable web app, like Fitness and Mazer, signed in through account.fawxzzy.com. Data is per account, never per device.
- **Home:** a new repo and project in ATLAS, run through Playbook, with an app page on FawxzzyWeb and its own Vercel site.
- **Data:** a new data section in the shared database for bills, paychecks and occurrences, private to each account.
- **Testing:** a test mode Claude can drive on any device: jump to any date, load sample bills, step through cycles, and run a scripted playthrough, gated off for real users.
- **Reuse:** shared account, theme and layout pieces come from the existing apps, not copied code.
- **Cost:** free tiers only; nothing that needs a paid service.
- **Privacy:** no account numbers stored; real finance files never go in a public repo.

## Decisions and open questions

Decided Dec 29, 2026:

- **Bill fields:** the full list above.
- **Paycheck types:** the list above.
- **Bill types:** Fixed, Fixed term, Variable, Payoff, One-time.
- **Auto marking paid:** bank CSV upload first, email reading later.
- **Late bills:** roll into the current cycle as overdue.
- **Card-paid bills:** each bill counts on its own date; the card payment is not counted again.
- **Savings:** a set-aside line per cycle.
- **Food and gas:** an optional set-aside.
- **Reminders:** phone alerts a set number of days before a bill is due.
- **Holiday paydays:** the business day before by default, changeable per paycheck.
- **Unconfirmed bills:** never assumed paid; an optional Auto mark paid per bill.
- **Debts:** Payoff bills keep the interest rate and the balance’s as-of date, and show a payoff date.
- **Accounts:** optional balances, bills tied to accounts, and an optional paycheck split.
- **Everyday spending:** an optional daily allowance plus a quick end-of-day or end-of-week log.
- **Name:** Fawxzzy Finance, written the same way as Fawxzzy Fitness on fawxzzy.com.

Still open:

- [ ] None right now.
