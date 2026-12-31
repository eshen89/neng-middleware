# Issue tracker: Trello

Issues and specs live as cards on the Trello board "Neng" (short link `BFPeWFR8`), shared by all
six Neng repos. Lists: Backlog / In Progress / Blocked / Done. Card text is mostly Chinese, so
read it as written and write new cards in English unless asked. Trello sets priority and workflow;
repo code is the implementation truth. Card text often lags the code, so compare it with
`develop` before starting.

Access: the Trello MCP (`trelloReadCard`, `trelloWriteCard`, ...) or the workspace helper
`../scripts/trello.sh` (`lists BFPeWFR8`, `cards <list-id>`, `card <card-id>`).

## Conventions

- This repo's cards carry the repo label `middleware`. Cards that span several repos carry every
  label that applies.
- A spec is a card in Backlog; its description holds the spec. Implementation tickets are one card
  per ticket, each linking the spec card in its description.
- Triage state is a label from `triage-labels.md`. Workflow state is the card's list.
- Conversation goes in card comments.

## Permission

Reading never needs permission. Creating, moving, labelling, archiving or commenting on cards only
happens when the user asks in the current conversation. When a skill says "publish to the issue
tracker", show the draft card(s) first and create them only after the user confirms.

## When a skill says "fetch the relevant ticket"

The user passes a card URL, short link or ID. Read it with `trelloReadCard`, including comments
and checklists.
