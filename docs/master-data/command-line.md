---
title: Use it from the command line
description: Drive the Master Data workbench headless with adri md, for people, scripts and coding agents.
---

# Use it from the command line

Everything you do in the Master Data pages you can also do from the command line, the API or an agent. The **Adri command line** has `adri md` for the workbench. It answers in JSON, so scripts and coding agents can use it as well as people.

Sign in once with `adri login`. Scripts can use a personal access token instead (`ADRI_TOKEN=<token> adri …`) for everything except decisions (see below). Every command runs with your own roles, and SAP is read and posted with your own SAP user.

## Records

| Command | What it does |
|---|---|
| `adri md domains` | the domains you may see |
| `adri md records <domain> [--q text] [--filter F=v] [--issues]` | the domain's records, as read from SAP |
| `adri md record <domain> <key> [--live]` | one record; `--live` reads it from SAP now |
| `adri md record history <domain> <key>` | its requests and changes |
| `adri md export <domain> --out suppliers.csv` | the records as a CSV file |
| `adri md quality <domain>` · `adri md issues <domain> [--rule R]` | data quality and open findings |

## Requests and tasks

| Command | What it does |
|---|---|
| `adri md request create -f request.json [--submit]` | ask for a new record |
| `adri md request change <domain> <key> -f changes.json [--submit]` | ask to change one |
| `adri md request show\|submit <id>` · `request cancel <id> --reason …` | follow or withdraw a request |
| `adri md inbox` | the tasks and approvals waiting for you |
| `adri md task fill <task> -f values.json` or `--set FIELD=value` | fill in your part |
| `adri md task submit\|claim <task>` | submit your part, or claim a group's task |
| `adri md task approve <task>` · `task return <task> --reason …` | decide an approval |
| `adri md post <request> [--simulate]` | SAP's test run, then the post |

A request file names the domain, the request type, the org units and the values per view, for example:

```json
{
  "domain_id": "<the domain's id from adri md domains>",
  "request_type": "create",
  "title": "New spice supplier",
  "org_levels": { "company_code": ["3000"], "purchasing_org": ["3000"] },
  "draft": {
    "address": { "": { "NAME1": "XADRI SPICE TRADERS", "ORT01": "Savannah", "LAND1": "US" } },
    "control": { "": { "KTOKK": "KRED" } }
  }
}
```

Decisions stay with people: approving, returning, rejecting and posting for real need a person signed in with `adri login`. With a personal access token, or from an agent, they are refused with exit code 4.

## Duplicates

| Command | What it does |
|---|---|
| `adri md duplicates <domain> [--scan]` | the candidate groups; `--scan` runs the matching rules again |
| `adri md duplicates show\|usage <group>` | a group side by side, and each record's usage in SAP |
| `adri md duplicates preview <group> --target K` | the merge preview, keeping record K |
| `adri md duplicates merge <group> --target K` | turn the merge into a request |
| `adri md duplicates decide <group> not-duplicates --reason …` | close a group that isn't one |

## The setup as files

A domain's setup (model, views, rules, workflows, roles, access) can live in files next to your other code, and change through the same governance:

| Command | What it does |
|---|---|
| `adri md pull [<domain>…] [--dir master-data]` | write the domains' setup to files |
| `adri md validate` | check the files offline |
| `adri md diff` · `adri md plan` | what would change |
| `adri md push --message …` | save the change as a draft version (code rules' examples run on the server first) |
| `adri md activate <domain> [--note …]` | ask to activate it; others approve |
| `adri md rule test <domain> <rule> [--examples]` | try a rule on its examples |
| `adri md changes [--waiting-for-me]` · `adri md change approve\|return\|reject <id>` | governance changes |

## Workflows, landscapes and people

| Command | What it does |
|---|---|
| `adri md setup check` | what is still to set up |
| `adri md onboard --system <connection> --home <landscape system>` | start MD Onboarding |
| `adri md job run refresh\|changes <domain> --system <connection>` | MD Refresh or MD Change detection |
| `adri md promote <domain> --to <landscape system> [--mode posted]` | the landscape analysis |
| `adri md binding <domain>` · `binding show <id> [--gaps]` · `binding decide <id> -f decisions.json` | review a binding and decide its gaps |
| `adri md binding pair\|bind <id>` | pair the records, ask to bind |
| `adri md access <domain> [--member m]` · `access explain <domain> <view>` | who may see and change what, and why |
| `adri md people sap-roles <words> --system S` | who holds an SAP role today |

## Errors

On an error, the last line on standard error is a JSON object with the status, a code and a message. The exit code says what kind: 0 ok, 1 error, 2 usage, 3 not signed in, 4 forbidden (a role or scope), 5 not found, 6 conflict, 7 invalid input, 8 rate limited.

See [Requests](./requests.md) for what each step of a request means.
