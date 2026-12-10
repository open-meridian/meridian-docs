# Connect your AI agent

An AI agent connected to your deployment acts as you, only as far as you could yourself at the
same pages, until you revoke it. Anyone with a sign-in to a deployment can follow this page with
only a browser.

You need an AI agent that can use a remote MCP server that signs in by OAuth.

## Connect it

**You.** Signing in and consenting are yours.

1. **The address.** Your dashboard's address followed by `/mcp`: on a local deployment
   `https://meridian.localhost/mcp`; otherwise the address you open the dashboard at.
2. **Add it** in your AI agent as a remote MCP server (a connector).
3. **Sign in** at your deployment's own sign-in page when it asks. Never give the agent your
   password.
4. **Consent.** The page **Allow a client to act as you** names the client and offers
   **everything you hold, as that changes**, or only the rows you tick: a level on each plugin's
   roles you hold, the account groups your permissions name, and the deployment admin's
   capabilities. Each row lists the tools it grants and offers **Make** or **Prepare only**.
   Everything you hold follows your access as it changes. A narrowed delegation never grows: to
   widen it, connect again.

**Check (agent):** the deployment's tools are listed to it, and `dashboard__list_plugins` answers.
The tools follow your levels: a plugin's tools (`<instance>__…`) appear once you hold a level on
it; the deployment admin's tools (`dashboard__launch_plugin`, `dashboard__list_datasets`, …) only
on a delegation covering the deployment admin.

Each change the agent makes is recorded as yours, naming the client. See
[Where a change is recorded](../api/core-tools.md#where-a-change-is-recorded).

## Revoke it

In the dashboard, the menu under your name, **Connected clients**: each client acting for you,
what it covers, when it was made, until when, when last used, with **Revoke**. Revoking stops the
client at its next request. A deployment admin can revoke any person's in Settings, **Connected
clients**. Withdrawing a person's access reaches their clients within 30 seconds. You are told a
week before a delegation lapses; connecting again renews it.
