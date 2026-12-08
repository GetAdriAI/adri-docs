---
title: What members see in the chat
description: The Confirm card, Waiting for approval, and how the agent carries on once a request is decided.
---

# What members see in the chat

When the policy acts on something your agent wants to do, a card shows in the chat. It looks the same in Adri Code on the web and in VS Code.

> In every screenshot, the red box shows where to focus.

## Ask the requester to confirm

The agent stops and shows **Your confirmation**. Select **Confirm** to let the action run, or **Decline** to stop it.

![Running a script asks you first](/img/agent-actions/in-the-chat/1.png)

After you confirm, the agent makes the call and reports the result.

## Needs approval

The card says **Waiting for approval**, and the agent tells you what it asked for and who decides. Nothing has run.

![Creating a Kanban board waits for a Change Approver](/img/agent-actions/in-the-chat/2.png)

- **Cancel request** withdraws it.
- **Open in Approvals** shows the request as approvers see it.
- The request is also listed under **Background tasks** at the bottom of the chat.

You don't need to wait: carry on with other work, or close the chat. The agent won't try another way to do the same thing.

### When it is decided

The card updates, and the agent is told and takes the next step:

![Approved and ran](/img/agent-actions/in-the-chat/3.png)

![The agent continues with the result](/img/agent-actions/in-the-chat/4.png)

- **If the chat is open**, the agent continues at once.
- **If nobody has it open**, you get an email, and the agent continues the next time you open the conversation.
- **Approved actions that Adri can run on its own** (for example ABAP Development Tools calls on a system Adri signs in to for you) run right after approval, even with the chat closed; the agent is told the result.

The approval covers that one call only. If the agent needs to do something else, that is a new request.

## Refuse

The agent is told no, with the reason your policy gives, and tells you. It may suggest another way that your policy allows.

## Limits

To keep approvers from being flooded, a conversation can have at most 5 requests waiting (and a person 20, with 30 new ones an hour). Over a limit, the agent is told to wait for decisions or cancel some.
