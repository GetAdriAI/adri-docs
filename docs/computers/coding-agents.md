---
title: Run Claude Code or Codex on a computer
description: Allow the model provider's host, install Claude Code or the Codex CLI with npm, sign it in, and let it work next to the adri CLI.
---

# Run Claude Code or Codex on a computer

Coding agents such as **Claude Code** and OpenAI's **Codex CLI** run on a computer like on any Linux machine. They work in `/work`, keep their files when the computer stops, and can use the [adri CLI](./use-the-adri-cli.md) to reach your project.

You need:

- a project admin to allow npm and the model provider's host (step 1);
- your own subscription or API key for the coding agent.

## 1. Allow npm and the provider's host

A project admin opens **Project settings › Computers › Network**:

1. Under **Package registries**, tick **npm**, so the computer can install the agent.
2. Under **Other allowed hosts**, add the host the agent talks to, one per line, and select **Save hosts**:

   | Agent | Host |
   |---|---|
   | Claude Code | `api.anthropic.com:443` |
   | Codex CLI | `auth.openai.com:443` to sign in, then `chatgpt.com:443` with a ChatGPT plan or `api.openai.com:443` with an API key |

![Network settings with api.anthropic.com in Other allowed hosts](/img/computers/coding-agents/1.png)

Changes apply to the next command; you don't need to restart the computer. Each host the agent connects to shows in the computer's **Activity** tab. If an agent can't connect, its error names the host; add that host and try again.

## 2. Install the agent

Open the computer's **Terminal** tab. Install global npm packages into `/work`, so they are kept when the computer stops:

```bash
npm config set prefix /work/.npm-global
echo 'export PATH=/work/.npm-global/bin:$PATH' >> ~/.bashrc
export PATH=/work/.npm-global/bin:$PATH
```

Then install one agent or both, one at a time:

```bash
npm install -g @anthropic-ai/claude-code --no-audit --no-fund
npm install -g @openai/codex --no-audit --no-fund
```

:::tip If npm runs out of memory
A small computer can run out of memory while npm installs a large package, and the install stops with `Killed` or exit code 137. Install one package at a time, or choose a bigger size under **Settings**. If npm then reports `ENOTEMPTY`, move the half-installed folder it names out of the way and run the install again.
:::

## 3. Sign in and run Claude Code

A computer has no browser, so sign in with a long-lived token:

1. On your own machine, where Claude Code is already signed in, run `claude setup-token` and copy the token it prints.
2. On the computer, store it where only you can read it, and load it in each shell:

   ```bash
   read -s -p "Claude token: " T && umask 077 && printf '%s' "$T" > /work/.claude-token && unset T && echo
   echo 'export CLAUDE_CODE_OAUTH_TOKEN="$(cat /work/.claude-token)"' >> ~/.bashrc
   export CLAUDE_CODE_OAUTH_TOKEN="$(cat /work/.claude-token)"
   ```

3. Check it works:

   ```bash
   claude --version
   claude -p "In one short sentence, say which computer you are running on (use hostname)." --allowedTools "Bash(hostname)"
   ```

![Claude Code answering in a computer's terminal](/img/computers/coding-agents/2.png)

With an Anthropic API key instead of a subscription, set `ANTHROPIC_API_KEY` the same way.

Run `claude` with no arguments for the interactive session. To let it use your project, sign in the [adri CLI](./use-the-adri-cli.md) first; Claude Code can then run `adri` commands in the same terminal.

## 4. Sign in and run Codex

```bash
codex --version
codex login --device-auth
codex login status
```

`codex login --device-auth` prints a code and an address: open the address in your own browser, sign in, and enter the code. With an OpenAI API key instead, run `printenv OPENAI_API_KEY | codex login --with-api-key` after setting the key. Until you sign in, `codex login status` says **Not logged in**.

![Codex installed on a computer, before signing in](/img/computers/coding-agents/3.png)

Then run `codex` for the interactive session, or `codex exec "<task>"` for one task without prompts.

## Keep your tokens safe

- Tokens on a computer act as you. People you share the computer with can open its terminal and read its files, so share it only with people who may use your subscription.
- Never type a token into the command line itself: the terminal shows what you type, and the shell may keep it in its history. Use `read -s` as above.
- To sign out, delete the token file and revoke the token where you created it (for Claude, under your account's settings; for Adri, under **My settings › Access Tokens**).
