# Accounts

An account is one sign-in or API key you want to track at a [provider](Providers): an OpenRouter key, a
Claude Max plan, a Cursor seat. A provider can have any number of accounts. Open **Setup › Accounts** to
see them all (viewers find **Accounts** after **Metrics**). Everyone sees the same list; only admins add, change or remove accounts, and only admins see
why a collection failed. Select an account's name to see its [spend and usage](Spend); an admin opens its
setup with **Setup**, and the setup page links back to its spend.

## How an account is collected

| Collected by | What it means |
| --- | --- |
| Built-in connector | UsagePossible calls the provider's API with your key on a schedule. Anthropic API, OpenAI API, OpenRouter, MiniMax, synthetic.new and Cursor (team plans) have one. |
| Mapping | A mapping you approved reads a provider's API that has no built-in connector. |
| CLI | A provider's own command-line tool reports the usage of a consumer plan. |
| File import | You import the provider's usage export. |
| By hand | You enter the plan and its price; nothing is collected. |

Mapping accounts are added from **Proposals** once the mapping is set up. Where both an API and a CLI can
read the same usage, use the API.

## Add an account

[Set up the provider](Providers) first, then:

1. Select **Add account**, choose the provider and name the account.
2. Choose how it is collected:
   - **An API key**: paste it and choose how often to collect, at least every 5 minutes, or more when
     the provider asks for it (the Anthropic API allows once an hour). Clear **Collect usage from this
     account** to keep it without collecting.
   - **Signing in with its CLI**: select **Sign in** and follow the page it opens. This sign-in is
     separate from the one the computer already uses.
   - **By hand** or **File import**: an optional API key lets the agent use the account's models.
3. Optionally enter the plan: its name, price, currency, how it is billed and when the term starts.
   A plan name alone saves a free monthly plan in US dollars starting today.
4. Optionally say the account should be in use, and after how many hours without usage to alert
   (6 unless you say otherwise).

A collected key is checked with one read-only call before anything is saved. If the provider refuses it,
nothing is saved and you see the provider's own message, for example `Anthropic API rejected the
credential: HTTP 401 from api.anthropic.com: invalid x-api-key`.

To add the sign-in a tool on this computer already has, use [Detected on this computer](Providers).

## Credentials

A key is encrypted before it is stored, with a key kept outside the database. It is never shown again:
the account's setup shows only its last four characters (`••••••••abcd`). It never appears in logs, in
the audit log or in anything given to an agent. To change it, open the account's **Setup** and use
**Replace credential**; the new key is checked first, and the old one is kept if the new one is refused.

## Included API credits

Some subscriptions include monthly API credits in a linked organization, for your own apps and
agents: Claude Max, Ultra and Team in a Claude Console organization, and ChatGPT Pro and Business in
an OpenAI Platform organization. On a Claude (Pro/Max) or ChatGPT (Plus/Pro) account's **Setup**,
**Included API credits** tracks them on the same account, because they end when the plan does.

The key must be able to read the organization's costs:

- **Claude:** in the Claude Console, convert the linked organization to a team: **Settings ›
  Organization › Convert to team**. It's free, and required: an individual organization can't show
  its costs to any key. Then create an **Admin API key**, or an **API key scoped to the organization**
  (not to one workspace), as an admin of that organization.
- **ChatGPT:** in the OpenAI Platform, select the organization the plan is linked to and create an
  **Admin key** under **Settings › Organization › Admin keys**, as an owner. It starts with
  `sk-admin-`. A project key (`sk-proj-`) can't read the organization's costs.

Then, on the account's Setup:

1. Enter the key and the monthly credit. It is suggested from the plan's name: Claude $200 for Ultra
   and $100 for Max; ChatGPT $500, $200 or $100 for a plan named with that amount. Team and Business
   credits are pooled at $20 or $100 a seat, up to $500.
2. If this cycle's grant is different, as a prorated first grant is, enter it as **This cycle's
   credit**. Compare it with the provider's Billing page (Claude: Promotional credits; OpenAI: Credit
   grants). The monthly credit applies again from the next renewal.
3. Optionally enter your purchased credit balance as the Billing page shows it today.
4. Select **Test**. It reads the organization's cost since the plan renewed and says what is left, for
   example `The key works. $10.09 used since Dec 6; about $189.91 of $200.00 left until Jan 6.` Then
   select **Save**.

Neither provider publishes the promotional or the purchased balance to a key, so both are estimates worked
out from the organization's daily cost:

| Metric | What it is |
| --- | --- |
| `api_credits.used_percent` | How much of the monthly credit is used. It shows on the account's card like a limit window, resets when the plan renews, and can raise a nearing-limit alert. |
| `api_credits.promotional_remaining` | The monthly credit less the cost since the plan renewed. |
| `api_credits.cost` | Each day's API cost, whoever paid it. |
| `api_credits.paid_used` | What each day drew from purchased credits once the monthly credit ran out. |
| `api_credits.paid_remaining` | When you gave a purchased balance: that balance, plus credits you add under **Prepaid credits** on this account, less what was drawn from it since. Give it again after an auto-reload. |

The cycle runs monthly from the day the plan's current term started, counted by UTC day, so a day
can fall on the wrong side of the renewal. Costs are read after the account's own collection, at
most hourly, and include all usage in the organization. The key is kept like any other credential.

None of these is spend. The monthly credit was paid for by the plan fee, and purchased credits count
as spend when you record them under **Prepaid credits**, so counting their use as well would count
them twice. Record each purchase, auto-reloads included, to keep both spend and the purchased balance
right.

## Edit, pause, collect now and remove

- **Edit** (on the list or the account's setup) renames an account and corrects its latest plan in
  place: its name, price, currency, billing and the day its term started. Use it to fix a plan entered
  wrongly; spend is worked out again as if it had always been right. When the plan really changed on
  a day, use **Change the plan** on the setup page instead, so spend before that day keeps the old
  plan. An account with no plan can be given its first one here.
- **Pause** stops collecting an account and stops its alerts. **Resume** collects it at once.
- **Do not collect** leaves an account out of collection and its alerts. It stays listed and in reports,
  and can still run the agent. **Collect** takes it back in.
- **Use for agent** opens [the agent's setup](Assistant) with the account chosen. It is offered for
  accounts whose models the agent can call. The account that serves the agent shows the agent icon
  in blue instead, and it does nothing when clicked. To move the agent to another account, use **Use for agent** on
  that account and save its model; its icon then turns blue.
- **Collect now** collects a scheduled account straight away without moving its schedule. A paused
  account is not collected.
- **Remove** always deletes the saved key and ends the account's plan on that day. Then choose:
  - **Keep its history**: past spend and reports still include it, named "(removed)". It stays on
    the list as **Removed** and cannot be resumed; add the account again to collect it.
  - **Delete it**: its usage, collections, plans and prepaid credits are deleted.

  Budgets set for the account are left in place.

## Free edition

The free edition collects 2 accounts on a schedule; a license lifts the limit. Adding a third, or
starting to collect one again, says so. Accounts entered by hand or imported from a file are never
limited, and removing or pausing one frees its place. See [Free and Licensed](Free-and-Licensed).
