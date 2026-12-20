# Spend

**Spend** shows what your AI subscriptions and API accounts cost in a month, in your install's
currency, by provider and by account, and how much of each plan's allowance was used. Admins and
viewers see the same figures, and both can export them.

## Choose what to see

- **Month**: the page opens on the current month (UTC). Use the arrows to move a month back or
  forward.
- **Spread** or **When paid**:
  - **Spread** counts each plan fee across the period it pays for: a 240 GBP annual plan counts
    20 GBP every month. Prepaid credits are not counted when bought; what you use of them shows as
    usage.
  - **When paid** counts each plan fee, and each purchase of prepaid credits, on the day it was paid.
- **Account**: all accounts, or one. Clicking an account in the table shows just that account; the address
  `#/spend/<account id>` opens the page on one account.

Everything for the month loads together, so the total, the rows and the figures always agree.

## The total

The total is the sum of every plan fee, proration charge and usage charge in the month (and in
**When paid**, prepaid credits bought). Each figure is converted and rounded on its own, half to
even, to two decimals; the totals per provider and per account are sums of those figures, so they
always add up to the total.

An account whose provider reports only a balance, such as Spiral, has no usage charges of its own:
what its balance falls by counts as its usage, on the day the fall was seen. A rise is a top-up and
counts nothing, and a balance in credits rather than money is not counted.

Prepaid credits that expired unused during the month are listed under the total as value lost. They
are not added to it.

## Other currencies

A figure in another currency is converted at the European Central Bank's reference rate for its
day: a usage charge at the day it was used, a plan fee at the day it falls on (in **Spread**, each
month's part at that month's date), a credit purchase at its purchase day. Weekends and bank holidays
use the last rate published before them. UsagePossible fetches the ECB's rates once a day and keeps
them, so a past month never changes when new rates arrive.

When a figure has no rate yet (a currency the ECB does not publish, or before the first fetch), it
is shown with **no rate** and left out of the totals, and the page says so. An admin can fetch the
rates at once with **Fetch exchange rates now**.

## By account

Each account with spend in the month shows its plan fees, usage, total, its utilisation and what was
paid for but not used:

- **Utilisation** is the share of the plan's allowance used in the month, for its main limit window
  (the weekly one when there is one, then monthly, then the 5-hour window), for example "50% of
  weekly". For each reset of the window its highest reading counts, and the month's figure is the
  average of those. When an account reports more than one window, each window's share is listed
  underneath.
- **Paid but unused** is the month's plan fees times the share not used: a 100 GBP plan used for
  25 percent shows 75 GBP. It appears only for accounts with plan fees and limit readings.

## Over time

Spend for the 12 months ending with the month shown, or for each day of that month. With all accounts
shown you can narrow it to one provider. Usage is drawn per unit the provider reports (tokens,
requests, messages...), one chart per unit; units are never added together. Each chart can show its
figures as a table.

## One account

With one account chosen the page also shows:

- **Limit windows**: each window's readings over the month as percent of its limit, in your own time
  zone, with the limit (100 percent) and a dashed line at 80 percent, the default warning. The limits
  from the plan's policy are listed beneath, with the date a policy change took effect.
- **Cost per unit**: the month's spend divided by what was used, in each unit the provider reports.
- **This plan term**: how much of the allowance was used over the current plan term so far (for an
  annual plan with a weekly allowance, across every week since it started), and how much of the fee
  paid so far went unused.

## The figures

**Figures the total is made of** lists every line: date, account, kind (plan fee, proration, prepaid
credits, usage), the original amount and currency, the rate used and the converted amount.

## Export

**Export CSV** (on the desktop, **Save CSV**, which saves to your Downloads folder) downloads exactly
the month, view and account shown, as `usagepossible-spend-<yyyy-MM>.csv`: one row per figure (date,
account, provider, kind, original amount, original currency, rate, amount in your currency) and a
total row, then the accounts as the page lists them (plan fees, usage, total, utilisation, paid but
unused) and each provider's subtotal. A figure with no rate has empty rate and amount cells. Any cell that starts like a
spreadsheet formula (`=`, `+`, `-`, `@`) is written with a leading apostrophe, so a spreadsheet shows
it as text and never runs it.
