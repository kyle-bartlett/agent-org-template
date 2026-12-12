# What breaks when you hand work to agents

The model is rarely what fails when a small business hands real work to an agent. The handoff is.

These are the breaks we design around at Bartlett Labs. Read them before you fill the org chart, and again before the first agent touches a live workflow.

## Nobody owns the exception queue

Demos show the happy path. A lead comes in, the agent replies, the calendar updates.

Real work is full of exceptions. The customer already booked. The invoice doesn't match the quote. The person who usually approves this is out on Thursday.

If you don't give the agent a place to put those cases, and a person whose job is to clear that list, the agent will stall or guess. Guessing is worse.

Name the owner of the exception queue. Give it a daily check. Write down how long a case can sit.

## There's no line for "stop and wait," and no undo

A lot of first agents are built to always answer. That's a bad default. Some work should stop and wait.

If an agent can take an action you can't reverse quickly, you don't have a system. You have a liability.

Hold anything that leaves the building (a send, a charge, a booking, a public post) until a person or a written clearance rule releases it. Prefer an undo, or keep the action narrow enough that a miss is cheap and obvious.

## The process in people's heads is not the process you gave the agent

The agent can only follow the process you actually wrote down. Most small teams don't have that process written down. They have a habit. The weekend rule lives in a group text. The real price lives in a conversation the agent can't see.

You can give the agent a clean set of instructions and still get a messy result, because the instructions describe the official version of the work, not the real one.

Before you let an agent touch a workflow, write down the unwritten rules. Who can approve a discount. What happens when the price changed last week. Who owns the cases the agent can't handle.

It will look like the agent made a mistake. It used the process you actually wrote down.

## The demo works. Production fails quietly.

A demo runs on a fresh record, with a person watching, against a test calendar.

Production is messier. A login expires. Someone renames a field. A calendar sync drops a time zone. The after-hours line isn't monitored. The agent still "runs," so the dashboard looks fine, but the action never lands where a customer will see it.

Silent failure is worse than a hard crash. A crash gets fixed. A quiet miss shows up as a customer who says nobody ever called them back.

Check four things for a given day. Did the agent run? Did the action actually land? Did it land in the right place? If it failed, did a person get the exception? If you can't answer those, you're still on the demo.

## The team doesn't trust it, so they work around it

Even a good agent will get ignored if the first week is sloppy.

People will keep a side spreadsheet. They'll call the customer themselves and not tell the system. They'll copy the draft out and edit it somewhere the system can't see, which means your record of what happened is now fiction. Once that starts, you don't have an agent in the workflow. You have a toy running next to the real process.

Trust comes from a tight scope, a visible review step, and a clean first stretch of work. Let the team correct the agent in a way that actually updates the process. If they have to fight the tool to do the job right, they will stop using the tool.

## What to do instead

Start with one workflow, not a pile of them. Write down the real process, including the ugly exceptions, before you connect any tools. A person stays in the loop for anything that reaches a customer. There is a line for "stop and wait," an owned queue, and a record of what happened. The agent can be undone, or its action is narrow enough that a miss is cheap and obvious. Measure exceptions and missed handoffs, not just how many times the agent ran.

That is slower than buying a bot and turning it on. It is also the difference between an agent that takes work off your plate and an agent that creates a second job called "cleaning up after the agent."

The org chart, role cards, and escalation rules in this pack exist to make that slower path easier to run.
