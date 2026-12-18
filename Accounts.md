# Accounts

An account is one sign-in or API key you want to track at a [provider](Providers): an OpenRouter key, a
Claude Max plan, a Cursor seat. A provider can have any number of accounts. Open **Admin › Accounts** to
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
