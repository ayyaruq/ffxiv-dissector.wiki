This page is an index of `message.type` identifiers and what they get used for, let's try to keep it up to date to simplify message level dissecting. The IDs in the list have their `0x1400` prefix removed since it appears to be static, although this could be an incorrect assumption.

| ID | Use Case |
-----|-----------
| 1001 | start casting |
| 1501 | ground effects (or object loading in general) |
| 2F02 | zone change |
| 4101 | status application |
| 4201 | server tick/updates - DoT/HoT tick, status wearing off, deaths, ability cancelled/interrupted |
| 4601 | effect list - payload is a list of status effects inflicted by actions from `4701` |
| 4701 | action list - payload is a list of actions that trigger status effects |
| 4E01 | crafting actions (prepare, sync, start, finish, cancel) |
| 5101 | crafting status updates after a crafting action is executed (progress, quality, state...) |
| D300 | marketboard info (prices, qty, retainer name...) |
| EC00 | status sync (id, stack, duration, from who) |