# Providers

A provider is an AI service you use: Claude, ChatGPT, OpenRouter, a server of your own. Admins set
providers up on **Setup › Providers**; nothing is set up on its own. A login or an API key at a
provider is an [account](Accounts).

## Add a provider

Select **Add provider**, choose its kind and give it a name. An **OpenAI-compatible**,
**Anthropic-compatible** or **Ollama** endpoint also takes its address, such as
`https://llm.example.com/v1`. Add as many endpoints as you have. Any other kind is added once: it
leaves the list when it is set up, and each login or key at it is another account on it. A provider
can be removed once it has no accounts.

On each provider's row, **Add account** opens the Accounts page with that provider already chosen.
**Edit** changes its name, an endpoint's address or a CLI's program. When an endpoint moves to another
host, its accounts' keys are sent there from then on; while its balance is read, stop reading it first.

A provider read by a mapping or a CLI tool, such as one the [agent](Assistant) built, also has
**Download its mapping and CLI instructions**. It gives a Markdown file with the hosts the provider's
keys may be sent to, each mapping in words and as its JSON (with any script as JavaScript) and the
accounts that use it, and each CLI tool's install recipe. The desktop saves it in your Downloads
folder. It never holds a key. Providers read by a connector built into UsagePossible have nothing to
download.

Some providers report no usage (the endpoints, DeepSeek, Mistral, Gemini). Their accounts are entered by
hand, and can still run the [agent](Assistant).

## Keep keys narrow

A saved key can do whatever the provider lets it do, and a key that can call models can spend money.
UsagePossible encrypts every key, sends it only to its own provider over HTTPS, and never shows it, logs
it or gives it to the agent ([Credentials](Accounts#credentials)). A narrow key still limits the harm
if one ever leaks:

- **Make a key for UsagePossible** at each provider, rather than reusing one from other tools, so its
  use shows on its own and it can be revoked alone.
- **Admin keys are powerful.** The Anthropic and OpenAI usage and cost reports accept only an
  organization's admin key, which can also manage the organization itself. Create it for this purpose,
  keep it to UsagePossible, and revoke it at the provider when you stop using UsagePossible.
- **Prefer limited keys** where the provider offers them, such as a Cursor Team Admin key for a team's
  usage, or an OpenRouter key with a credit limit.
- **Limit spending at the provider** for every key that can call models, above all the one the agent
  runs on ([What the agent costs](Assistant#what-the-agent-costs)): an OpenRouter key's credit limit, an
  Anthropic workspace's spend limit, an OpenAI project's budget.
- **Rotate keys** from time to time, and at once when someone who had them leaves: make a new key at the
  provider, give it to the account with **Replace credential** on its **Setup**, then delete the old key
  at the provider.

On a server, keep the encryption key outside the data folder too ([Installing](Installing#the-encryption-key)).

## Detected on this computer

On the desktop app, or a server run directly on a computer, this tab lists the AI tools installed there,
such as Claude Code, Codex, Grok and the MiniMax CLI. The container image has no such tab.

- **Import** sets up the tool's provider.
- Tick the sign-in shown to also add an account for whoever the tool is signed in as. UsagePossible then
  reads usage with that sign-in, running the tool as you would. If someone else signs in to the tool, the
  account is paused rather than counting their usage as yours.
- **Scan again** after you add or remove a tool. Restart UsagePossible if a new one does not show.

Looking for tools only finds the programs and reads the signed-in name. Collecting an imported account
runs the tool, which may refresh or discard its own saved sign-in, as it does when you run it.

## Endpoints of your own

When you add an OpenAI-compatible, Anthropic-compatible or Ollama endpoint, **Test connection**
checks the address, with a key if it needs one. The key typed there is used for the try and not
saved.

**Balance.** There is no standard way to ask a provider what is left, so you can set one up, when
adding the endpoint or later with **Balance** on its row:

- **Detect balance** asks the addresses providers commonly use, on the endpoint's own host only,
  and lists the figures it finds. Pick the one that matches what the provider shows you. No AI
  model is involved.
- **Advanced** lets you give the address and the field yourself, with a unit and a multiplier (for
  amounts in cents). As a last resort, a **pattern** (a regular expression) picks the number out of
  the reply's text.

**Balance** on a row that already reads one opens with its address and field under **Advanced**,
ready to change; **Stop reading it** turns it off.

The balance is then collected for the accounts there that hold a key, shown on the [Dashboard](Home#the-dashboard) and
kept with the account's metrics.

Spiral is also a built-in provider: its balance is read without any setup.
