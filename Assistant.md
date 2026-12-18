# Assistant

The assistant is an AI agent built into UsagePossible. It answers questions about your spend and
usage, sets up accounts the app has no built-in connector for, and reviews accounts that stop or fail.
It changes nothing itself: everything it wants to change becomes a **proposal** that an admin approves
or rejects. Everything else in UsagePossible works without it.

The assistant is in the free edition (see [Free and Licensed](Free-and-Licensed)).

## Choose the account and model

The agent runs on one of your [accounts](Accounts): one with an API key at a provider whose models can be
called (OpenRouter, MiniMax, synthetic.new, DeepSeek, Mistral, Gemini), or one at an endpoint of your own,
which may need no key. Subscription sign-ins such as Claude or ChatGPT plans cannot run it.

Under **Settings › Agent**, or with **Use for agent** on the Accounts page:

1. Choose the account. UsagePossible asks the provider which models it offers.
2. Choose a model. If the provider does not list them, type its name.
3. Tick **I understand the agent's calls are billed to this account** (see [What the agent
   costs](#what-the-agent-costs)).
4. **Save and test** sends one short prompt, then asks the model to call a test tool. If the model answers
   but cannot call tools, you can still ask it questions, but it cannot onboard accounts.

**Turn the agent off** stops it. The account and its key stay.

## What the agent costs

Every call the agent makes uses the chosen account's key. The provider bills it at its own rates, or
counts it against the plan's limits, as it would any other use of that key. UsagePossible cannot cap
what the provider charges, so:

- **Set a spending limit at the provider** for the key the agent uses. Give the agent its own key
  where the provider allows it (see [Providers](Providers#keep-keys-narrow)).
- **Set a token limit** under **Settings › Agent › Spending and reviews**: the most tokens the agent
  may use in its account's billing period, 0 for none. At the limit the agent stops: chats, reviews and
  report interpretations are refused until the period ends or you raise the limit. It is checked before
  each call, so the call that crosses it finishes.
- **Keep automatic reviews off** unless you want them (they are off until you turn them on; see
  [Reviews](#reviews)).

The billing period is the account's current plan term, or the calendar month when it has no paid
plan. The top of the panel shows the tokens used in the open chat and in the billing period, against
the limit, with the cost when the provider reports one (OpenRouter does). The tokens are the provider's
own counts; where it gives none they are estimated, about four characters a token, and shown with ≈.
The endpoint test, reviews and report interpretations count too.

Choose a model that supports tool calls. Models that write their tool calls as text, or that stop
before calling the tools they described, are handled. The conversation is trimmed to fit the model's
context, and a request that is still too long is retried once with a smaller budget.

## The panel

Select **Agent** at the bottom right of any page. The agent knows which page you are on. Ask in plain
words, for example *What did we spend this month?* or *Which account is nearest its limit?*. Every
figure it gives comes from a tool you can expand under its answer.

In a wide window the panel sits beside the page, which narrows to make room; in a narrow one it lies
over the page. Drag its left edge to change its width. The conversation scrolls to each new entry,
unless you have scrolled up to read an earlier one.

- **Stop** ends the turn at once; whatever it had drafted is dropped.
- **New** starts a new chat; **Earlier chats** reopens one of your 8 most recent. Each person sees
  only their own. The **Chats** page lists all of them: **Resume** opens one in the panel, and
  **Delete** removes one after you confirm. A chat the agent is still working in cannot be deleted
  until you stop it.
- **Give a key** (admins) hands the agent a key without putting it in the chat. A key pasted into a
  message is taken out and stored the same way before the model sees the message.

Viewers can ask questions. Only admins can have the agent propose changes, sign in to providers or run
provider tools.

## Onboarding an account

Ask the agent to add an account, for example *Add our Cursor team plan*, or select **Onboard with the
agent** on the Accounts page (or on an empty Dashboard), which opens the panel and asks for you. It:

1. Researches the provider (its own pages, if web fetching is on) and shows what it knows and what is
   still needed.
2. Tests the key or sign-in against the provider before proposing anything.
3. Proposes the provider, a mapping or CLI tool, the account, its plan and policy, and the health
   source, all in one proposal.

When a provider's terms allow it, the agent may ask you to **sign in** instead of pasting a key: a
device code or a browser sign-in. You start it; UsagePossible adds the provider's sign-in hosts only
then, and records it in the audit log. For consumer plans read by the provider's own CLI, the agent can
propose installing the tool and ask you to sign in with it; the sign-in is stored encrypted like a key.

UsagePossible installs these tools only when it runs as the container image. On the desktop app, or a
server run directly on a computer, install the tool yourself first:
[Claude Code](https://code.claude.com/docs/en/setup), [Codex](https://developers.openai.com/codex/cli),
[Grok](https://docs.x.ai/build/overview). UsagePossible uses the one it finds and never installs or
updates it. It still signs in separately for each account.

Sign-ins waiting for you do not survive a restart: ask the agent to start again.

A browser sign-in opens the provider's page. When you approve there, the provider sends the browser
back to UsagePossible, which finishes the sign-in and says so; close that tab and return to the app.
On the server the provider returns to `<server address>/oauth/callback`, so finish in the browser you
are signed in to UsagePossible with, as the admin who started it. The desktop app listens on a port of
this computer (`http://127.0.0.1:<port>/oauth/callback`) for the 15 minutes the sign-in may take.

## Proposals

A proposal made in a chat stays pinned above the message box until it is decided, even after you send
more messages or reload. Approve or reject it there, or choose **Details** to open **Proposals**.

Open **Proposals** (admins only). The **Waiting** tab lists what the agent proposed, each with its
actions in order. **Approve** applies all of them together, or none if one fails; tick any API hosts
it asks for first. **Reject** changes nothing.

Once approved, rejected or failed, a proposal moves to the **History** tab, with who decided and
when; open one to see its actions. History keeps the last six months: older proposals are deleted.
The audit log keeps its own record of each decision.

## Reviews

Reviews are off until an admin turns on **Run reviews automatically** under **Settings › Agent ›
Spending and reviews**, because each one is billed like a chat. While they are off, **Review now** on
the **Proposals** page still runs the reviews that are due. When they are on, the agent reviews, every
ten minutes:

- accounts that are expected in use but have collected nothing for the review delay (6 hours unless
  you change it under **Spending and reviews**);
- accounts that keep failing;
- policies that are older than the review period (up to three at a time, each at most once a week);
- plans with a renewal alert open.

Each review writes a finding on the **Proposals** page and may propose a fix. **Review now** runs the
reviews that are due.

## Research

The **Research** page has two tabs.

**New Connector** (admins) is where the agent builds collection for a provider UsagePossible has no
built-in connector for. Enter the provider's name or website and choose **Build a connector with the
agent**. The agent researches the provider, works out how its usage, limits, spend or balance can be
read (its API with an account's key, or its CLI), builds the connector, asks you for anything it needs,
tests it against the live provider and proposes it on **Proposals**. Nothing changes until you approve.
Once approved, its mapping or CLI instructions can be downloaded as a Markdown file from its row on
[Providers](Providers).
**Research only** stops after the research. Both need the agent set up first.

**Existing Research** shows a short card per provider: whether its terms allow a third-party
sign-in, when it was researched, and the start of the summary. **Built in** research ships with the
app and is updated by new releases; **Added** research was saved here by the agent. Open a provider
for its full research: how usage can be read, its terms, its CLI, the sources and earlier findings.
There admins can ask the agent to refresh it, and delete Added research after confirming; Built in
research cannot be deleted.

## Fetching web pages

Off unless an admin turns on **Let the agent fetch public web pages**. Fetches are plain GET requests
with no cookies, keys or sign-ins, never to private or local addresses, and every fetch is in the
audit log.

## What the agent never sees

Saved keys, sign-in tokens and CLI sign-ins are never given to the model, to MCP agents, to the logs
or to the audit log. Anything that looks like a key in a provider's answer is removed before the model
reads it.

## Agents over MCP

An external agent connected with a token (**Settings › Agent access**) gets the same tools by its
role: a viewer token reads, an admin token can also propose. Tools that carry a secret, and the panel's
sign-in tools, are never offered over MCP. Approving a proposal always needs an admin in UsagePossible.
