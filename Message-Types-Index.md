This page is an index of `message.type` identifiers and what they get used for, let's try to keep it up to date to simplify message level dissecting. The IDs in the list have their `0x1400` prefix removed since it appears to be static, although this could be an incorrect assumption.

| ID | Use Case |
-----|-----------
| 0801 | ??? |
| 0B01 | ??? |
| 0F01 | ??? |
| 1001 | start casting |
| 1201 | ??? |
| 1501 | ground effects (or object loading in general) |
| 1601 | ??? |
| 1901 | ??? |
| 1A01 | ??? |
| 1D01 | ??? |
| 1F01 | ??? |
| 2001 | ??? |
| 2101 | ??? |
| 2F02 | zone change |
| 3A02 | ??? |
| 4101 | status application |
| 4201 | server tick/updates - DoT/HoT tick, status wearing off, deaths, ability cancelled/interrupted |
| 4301 | ??? |
| 4401 | ??? |
| 4501 | ??? |
| 4601 | action - payload contains a main action and a list of effects inflicted |
| 4701 | action list - payload is a list of actions (like `4601`) and corresponding targets |
| 4E01 | crafting actions (prepare, sync, start, finish, cancel) |
| 5101 | crafting status updates after a crafting action is executed (progress, quality, state...) |
| 6500 | ??? |
| 9101 | ??? |
| 9401 | ??? |
| 9901 | ??? |
| BD00 | ??? |
| D300 | marketboard info (prices, qty, retainer name...) |
| EC00 | status sync (id, stack, duration, from who) |
| F000 | ??? |

# New in StormBlood
Following types are found in StormBlood:

| ID | Use Case |
-----|-----------
| F100 | action - payload contains a main action and a list of effects inflicted, same as `4601` with minor changes |
| F400 | action list - replaces `4701`, a list(8 max) of actions like `F100` with a list of corresponding targets appended after the actions |
| FA00 | ??? |