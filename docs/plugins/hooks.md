---
title: Connect other systems with hooks
sidebar_position: 1
---

import {ADRI_URLS} from '@site/src/constants/urls';

A **hook** connects Adri to a service of yours: an audit log, a ticketing system, a change-freeze check. Adri calls the service when something happens in your project:

- **After a change**, to tell it. Adri never waits: if the service is down, Adri keeps the event and tries again.
- **Before a change**, to ask it. The service can let the change go ahead or stop it, with a reason that people see.

Almost anything that changes something in Adri can be hooked: editing a persona, connecting an SAP system, creating a Kanban task, deleting a library, and hundreds more. So can events such as *a conversation was started*.

If the service you connected needs to know what Adri sends and how to answer, see [Receive hooks in your service](./receive-hooks.md).

## Before you start

- You are an **Admin** of the project (you can install plugins).
- The service has an **https** address that Adri can reach from the internet.

## What can be hooked

Each thing that can be hooked is a **hook point**. There are two kinds:

- **Actions** are named after what they do, such as `personas.update`, `sap_systems.systems.create` or `kanban.tasks.create`. Every action that creates, changes or deletes something is one.
- **Events** are things Adri reports however they happen. `conversation.created` is sent whenever any agent, chat, sub-agent or copy starts a conversation.

A group takes many at once: `personas.*` means every hook point whose name starts with `personas.`. Only actions can be asked *before*; events are told *after*.

## 1. Open the Hooks list

1. <a href={ADRI_URLS.projects}>Open your project</a>, then go to **Project settings › Plugins**.
2. The **Hooks** card says how many hook points your project has.

![The Hooks card, with no hooks yet](/img/plugins/hooks/1.png)

## 2. Add a hook that is told after a change

1. In the **Hooks** card, select **Add hook**.
2. **Name**: what it is for, for example *Audit log*.
3. **When**: *After the change: tell it*.
4. **Hook points**: search, and tick the ones you want. To take a whole group, type it (for example `personas.*`) and select **Add every point under personas.\***. Your choices show above the list; select one to remove it.
5. **URL**: where Adri sends the events.
6. Select **Add hook**.

![Adding a hook on personas.* and conversation.created](/img/plugins/hooks/2.png)

Adri shows the hook's **signing secret once**. Copy it into your service: the service uses it to check that each call really comes from Adri.

![The signing secret, shown once](/img/plugins/hooks/3.png)

## 3. Add a hook that is asked before a change

Follow the same steps with **When** set to *Before the change: ask it*. The list then shows only the hook points that can be asked first.

A hook that is asked first has two more settings:

- **Wait at most**: how long Adri waits for the answer, from 100 milliseconds to 10 seconds. The change waits too, so keep it short.
- **What happens if the service fails**: for each of *no answer in time*, *can't be reached*, *answers with an error* and *answers something unreadable*, choose **Go ahead** (the default) or **Stop the change**.

![A hook on personas.update that stops the change if the service can't be reached](/img/plugins/hooks/4.png)

Each hook is listed with its hook points and where it sends. Use the switch to turn it off and on.

![Two hooks: Audit log and Change freeze](/img/plugins/hooks/5.png)

## 4. What people see

Nothing changes while your service allows what people do. When it says no, the change isn't made and people see your service's reason. Here, the *Change freeze* service refuses any persona whose name is marked FROZEN:

![Saving is stopped: "Stopped by plugin: Change freeze"](/img/plugins/hooks/6.png)

Any other name saves as usual:

![The persona saves](/img/plugins/hooks/7.png)

**A problem on Adri's side never stops a change.** If Adri itself can't reach its list of hooks or record an event, the change goes ahead and Adri catches up later. Only your service can stop a change: by saying no, or by failing in a way you chose to treat as a stop.

## 5. Test a hook and see what was sent

Select **Send a test** on a hook. Adri sends a signed test call and shows what came back.

![The service answered 200](/img/plugins/hooks/8.png)

For a hook that is told after a change, select **Deliveries** to see what Adri sent, newest first. **Event** shows what one delivery carried. **Send again** sends it again.

![Deliveries of the Audit log hook, with one event shown](/img/plugins/hooks/9.png)

## 6. When your service is down

A delivery that fails waits and is tried again: after 30 seconds, then at longer and longer intervals up to an hour, six times in all. Its error shows in **Deliveries**.

![A delivery waiting to be sent again](/img/plugins/hooks/10.png)

Once your service is back, the next try delivers it. After six failed tries the delivery shows as **gave up**; select **Send again** when your service is back.

![The same delivery, delivered on the second try](/img/plugins/hooks/11.png)

A hook that is asked first follows its own settings. Here *Change freeze* is set to stop the change when it **can't be reached**, so renaming a persona is refused while the service is down:

![Stopped by plugin: Change freeze (unreachable)](/img/plugins/hooks/12.png)

With **Go ahead**, the rename would have been saved.

## Manage a hook

- **New secret** gives the hook a new signing secret, shown once. For 24 hours Adri signs with both the old and the new one, so your service can switch over without missing a call.
- **Delete** removes the hook and its delivery history.
- Hooks that come **from a plugin** are set up by the plugin. You can switch them off and on; to change them, upgrade the plugin.

## Troubleshooting

- **"hook URL refused"**: Adri only calls `https` addresses on the public internet, not addresses inside private networks.
- **"… matches no hook point"**: check the name in the hook point search. A group needs the form `name.*`.
- **"… has no point that can be gated"**: you chose *Before the change* for events, which can only be told after.
- **People see "Stopped by plugin" but your service said yes**: look at the reason after the hook's name, for example *unreachable* or *timeout*. The hook is set to stop the change when that happens; change the setting, or make the service answer within the wait time.
