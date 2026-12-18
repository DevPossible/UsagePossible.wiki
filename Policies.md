# Policies

A policy says how a provider plan's usage is limited: a five-hour rolling window, a weekly limit that
resets, credits that regenerate. UsagePossible measures each account's usage against the policy in
effect that day. Everyone can open **Policies**; only admins record them.

## Where policies come from

- **The catalogue**: every version of UsagePossible ships the policies of the plans it knows, each
  with its source (Claude Pro and Max, ChatGPT Plus and Pro, MiniMax Token Plan, synthetic.new,
  OpenRouter). An upgrade adds what changed as a new version.
- **This install**: a policy an admin records is marked **This install** and wins over the catalogue
  for that plan from its date. Upgrades never change it. When the catalogue's version of a plan you
  overrode changes, the audit log says so and your override stays in effect.

## Record a policy

Choose the provider, type the plan as the provider names it, the date it applies from and its source:
a web address or a note such as "Checked the plan page by hand". Then add its limit windows:

| Kind | Meaning |
| --- | --- |
| Rolling | Usage in the last so many minutes counts (300 for five hours). |
| Fixed reset | Usage counts until the window resets every so many minutes (10080 for a week; 0 when the provider says when). |
| Regenerating | A share of the limit comes back every so many minutes (synthetic.new: 2% every 202 minutes). |

A window may have a limit and a unit; without a limit the provider reports usage as a percentage.
Recording a new version never changes an earlier one, so earlier days keep the limit that applied then.

## Credits at period end

When a plan grants monthly credits (an agent proposal can record them, with a rollover cap), each
billing period is recorded once it ends: the credits it had (its own plus what the last period
carried over), what the account's collections counted as used, what carried into the next period (up
to the cap) and what expired. The page lists them under **Credits at period end**.

## Review

A policy not checked for 30 days is flagged **Review** (change the interval in **Settings**). The
page says how many plans are due.
