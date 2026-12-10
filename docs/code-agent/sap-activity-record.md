---
title: SAP Activity Record
sidebar_position: 2
description: See every SAP operation the Code Agent performed in a conversation, how each one ended, and ask the agent about its own earlier work.
---

# SAP activity record

Adri keeps a record of every operation the Code Agent performs in your SAP systems: each read, change, save, activation, creation, deletion and transport step, with the object, the system, the time and how it ended. You can read it next to the chat, and the agent can read it too.

Use it to answer three questions:

- **What did the agent do in SAP in this conversation?**
- **Did anything fail, get blocked, or end with an unknown result?**
- **Which objects were changed?**

## Open the record

1. Open a conversation in Adri Code.
2. Select the **Audit** button in the message box.

![The Audit button in the message box](/img/code-agent/sap-activity-record/01-audit-button.png)

3. Select the **All SAP activity** tab. The **Files** tab next to it shows the files the agent read and changed, with their diffs.

![The All SAP activity tab](/img/code-agent/sap-activity-record/03-activity-tab.png)

## Read the timeline

Operations are listed oldest first. Each line says what was done, to which object, on which system and when.

- The line at the top counts the operations: reads, changes, and anything that did not simply succeed.
- Reads of the same object in a row are shown as one line with a count, for example **2 times**.
- **by a sub-agent** marks operations a sub-agent performed for this conversation.
- The day is shown for anything that did not happen today. Hover over a time for the exact moment.

![Reads grouped, and a sub-agent's read](/img/code-agent/sap-activity-record/07-sub-agent.png)

### Filters

| Filter | Shows |
|---|---|
| **All** | Every operation |
| **Changes** | Everything except plain reads |
| **Problems** | Operations that failed, were blocked by policy, or have an unknown outcome |

## How an operation ended

A line with no label succeeded, and is written in the past tense ("Changed", "Activated"). Anything else has a label, and the line says what was attempted ("Change", "Activate").

| Label | Meaning | What to do |
|---|---|---|
| **Failed** | SAP or Adri returned an error. Nothing was changed by this operation. | Read the agent's message in the chat for the reason. |
| **Outcome unknown** | A change was sent to SAP but no answer came back (a timeout, or the run was stopped). SAP may or may not have done it. | Check the object in SAP before relying on either result. |
| **Blocked by policy** | Your project's Agent Actions policy refused it. | Nothing ran. Ask a policy manager if it should be allowed. |
| **Waiting for approval** | The policy requires an approval that has not been given yet. | An approver decides it in Approvals. |
| **Approved, ran later** | It was held for approval, then approved and run. The run is its own line further down. | Nothing. |
| **Nothing to do** | The object was already in the requested state, for example a delete of something that does not exist. | Nothing. |

![One line for each way an operation can end](/img/code-agent/sap-activity-record/04-outcomes.png)

![A held activation that was approved, and a delete the policy blocked](/img/code-agent/sap-activity-record/06-policy.png)

## Ask the agent

The agent can read the same record with its `sap_activity` tool. This matters in long conversations: when Adri summarises earlier messages to save space, the agent can still look up what it did.

Ask in plain words, for example:

- "What did you change in SAP in this conversation?"
- "Did anything fail?"
- "Which objects did the sub-agent read?"

![The agent answering from the record](/img/code-agent/sap-activity-record/09-agent-answer.png)

The agent can only read the record of its own conversation and its sub-agents. It cannot read other conversations.

## What the record does not hold

- **Source code and diffs.** Use the **Files** tab for those.
- **Conversations from before the record existed.** They show **Not in the record**; the Files tab still shows what was read and changed.
- **Other people's conversations.** You see the record of your own conversations only.

![An older conversation](/img/code-agent/sap-activity-record/08-older-conversation.png)

## Undoing changes

The record shows what happened; it does not undo anything. To undo the agent's SAP changes from a turn, and from every turn after it, select **Revert from this turn** under your message in the chat.

1. A preview opens in a new tab. Nothing has changed in SAP yet. Red lines are what SAP holds now; green lines are what the revert puts back.
2. Select **Approve**, then **Execute**, and confirm.

Until you select Execute you can select **Cancel**, also after the proposal was approved.

A revert undoes source edits, activations, and objects the agent created or deleted. If the agent changed anything else in those turns, the preview says **This proposal may be incomplete** and names the objects it cannot undo. Check those in SAP.

![A completed revert with its steps](/img/code-agent/sap-activity-record/16-revert-completed.png)

When the revert completes:

- In SAP, the version from before the turn is the active one again. A draft that existed before the turn is put back as a draft.
- In the chat, each reverted turn shows **Reverted** instead of the revert button. Select it to open the revert.
- In **All SAP activity**, the revert's own operations are marked **by a revert**.
- On the **Files** tab, a notice says some of the listed changes were reverted. The list shows what the agent did, not what SAP holds now.
- On your next message, the agent is told which objects were put back or deleted.

![A reverted turn in the chat](/img/code-agent/sap-activity-record/14-turn-reverted.png)

![Revert operations in the timeline](/img/code-agent/sap-activity-record/15-activity-by-revert.png)

### If SAP changed after the agent's edit

Before each step, the revert compares SAP with what the agent wrote. If someone else changed the object, the revert stops, writes nothing, and shows what is in SAP now, what the agent wrote, and what the revert would put back.

![The revert stopped because SAP changed](/img/code-agent/sap-activity-record/13-revert-sap-changed.png)

- **Cancel** leaves SAP as it is.
- **Force the revert** overwrites what is in SAP now. You must give a reason; it is kept in the audit log with your name.

### If a proposal no longer applies

| Message | What it means |
|---|---|
| **This proposal was cancelled** because another revert completed first | Another revert of the same conversation ran. Start a new revert from the chat if more needs undoing. |
| **This proposal is out of date** | After the proposal was made, the agent changed SAP again in this conversation, or another revert of it completed. Start a new revert from the chat. |
| **This revert is already running** | Execute was selected twice, or the proposal is open in two tabs. Wait for the first one, then select **Refresh**. |

### If a revert stops part-way

The page lists which steps are done and which did not run, with the reason on the failed step. Fix the cause and start the revert for the same turn again. Steps that are already done are skipped.
