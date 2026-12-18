---
title: Use the adri CLI on a computer
description: Sign the adri CLI in on your computer and use it to reach your project's workflows, SAP systems and API.
---

# Use the adri CLI on a computer

The `adri` command is installed on every computer and already knows your project's API address. Sign it in once, and you, your scripts and coding agents on the computer can use everything Adri offers from the command line.

## 1. Create a personal access token

1. Open **My settings › Access Tokens** and select **Create Token**.
2. Give it a name you will recognise later, such as *agent-tools computer*, and choose how long it lasts.
3. Copy the token. Adri shows it only once.

![The Access Tokens page with Create Token](/img/computers/use-the-adri-cli/1.png)

The token acts as you: it can do what you can do in the project, nothing more. Delete it on the same page when you no longer need it.

## 2. Store it on the computer

Open the computer's **Terminal** tab and save the token in a file only you can read. `read -s` keeps it off the screen:

```bash
read -s -p "Adri token: " T && umask 077 && printf '%s' "$T" > /work/.adri-token && unset T && echo
```

Then put it in the environment of each new shell:

```bash
echo 'export ADRI_TOKEN="$(cat /work/.adri-token)"' >> ~/.bashrc
export ADRI_TOKEN="$(cat /work/.adri-token)"
```

:::tip Signing in without a token
`adri login --no-browser` prints a sign-in address instead. Open it in your own browser, approve, and paste the address you land on back into the terminal. Use a token when scripts or coding agents run `adri` for you.
:::

## 3. Check it works

```bash
adri whoami
adri computer list
```

`adri whoami` shows the project and member the token belongs to. `adri computer list` lists your computers, the one you are on included.

![adri whoami and adri computer list in a computer's terminal](/img/computers/use-the-adri-cli/2.png)

## What you can do with it

Every command prints JSON, so its output is easy to pass to `jq`, scripts and coding agents.

| Command | What it does |
|---|---|
| `adri ops search <words>` | Finds the operation that does what you want, from every Adri API. |
| `adri call <operation> name=value …` | Calls that operation. |
| `adri wf list`, `adri wf start <workflow>` | Lists workflows and starts a run. |
| `adri sap find "<words>"` | Finds SAP Enabler endpoints; `adri sap call <system> <endpoint> …` calls one with your SAP access. |
| `adri surfaces` | What you can read and drive: Adri itself and each workflow. |
| `adri code read <path> --in <surface>` | Reads a surface's code, with line numbers. |
| `adri docs "<question>"` | Asks the API's documentation a question. |

Run `adri --help` for the full list. When a command fails, the last line it prints is a JSON object with the reason, and the exit code says what kind of failure it was: `3` means you are not signed in, `4` means your role does not allow it.
