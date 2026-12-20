# Collection and Metrics

UsagePossible collects each scheduled account from its provider and keeps what it finds as metrics:
how much of a limit is used, what was spent, what is left and how much was used. Open **Metrics** to
compare accounts or to look at one in detail. For adding accounts and choosing how often they are
collected, see [Accounts](Accounts).

## The schedule

- An account is collected every so many minutes: at least 5, and at least what its provider asks for.
  The Anthropic API and OpenAI API connectors run at most once an hour; OpenRouter, MiniMax and
  synthetic.new every 5 minutes.
- When a collection fails, it is tried again after 1, 2, 4, 8... minutes, never later than the next
  scheduled run. After three failures in a row the account shows as failing, and it recovers by itself
  at the next success.
- When a provider answers "too many requests", every account of that provider waits until the
  provider says it may try again.
- **Collect now** on the Accounts page (admins) collects at once and leaves the schedule where it was.
  A failure is shown with the provider's own message, with any key removed from it.

## Built-in connectors

| Provider | What it collects | Least interval |
| --- | --- | --- |
| Anthropic API (admin key) | usage, cost | 60 minutes |
| OpenAI API (admin key) | usage, cost | 60 minutes |
| OpenRouter | credit balance, usage, cost, limits | 5 minutes |
| MiniMax | limits | 5 minutes |
| synthetic.new | limits | 5 minutes |
| Cursor (team plans, Team Admin API key) | usage, cost beyond what the plan includes | 60 minutes |

A key is only ever sent over HTTPS to its provider's own address, also when the provider redirects.

## Mappings and provider CLIs

- A **mapping** reads a provider that has no built-in connector: it names the address to call and
  where in the answer the plan, limit windows, usage and other figures are. An admin approves it from
  **Proposals**. CSV usage exports can be mapped by their column names as well.
- A **provider CLI** collects consumer plans that have no API, such as Claude Code, Codex and Grok.
  UsagePossible installs the approved version of the tool into its own data folder, runs it with only
  the account's sign-in files, and stops it after 90 seconds. Installed tools are checked for a newer
  version at every start; a newer version is used only once it runs.

## Importing usage

An account collected by file import takes a CSV of daily usage with the columns `date`, `model`,
`unit`, `quantity`, `cost` and `currency` (at most 10 MB). Rows already imported are updated in place,
so the same file can be imported again safely.

## Raw responses

Each provider answer is kept for 90 days so that the figures can be worked out again. An admin
changes how long under **Setup › Settings › General › Keep raw provider responses (days)** (see
[Settings](Settings#general)). Admins can **Re-process raw responses** on an account collected through
a connector, a mapping or a CLI to rebuild its figures from the kept answers after its mapping or
connector changes. Each collection re-processed replaces what it stored before, so doing it twice
changes nothing more. To keep the answers longer than the setting allows, or off this computer,
include them in a backup or download them (see [Backup and Restore](Backup-and-Restore)).

## The Metrics page

- **Compare** shows every account over 7, 30 or 90 days by one measure: limit used (the most used
  window of each account, or only windows with a tag such as `weekly`), money spent, money remaining
  or usage. Hover the chart for the values at a time, or show them as a table.
- Choose an account to see its **latest metrics** and one metric **over time**, split by model.
- The page updates by itself when a collection finishes.
