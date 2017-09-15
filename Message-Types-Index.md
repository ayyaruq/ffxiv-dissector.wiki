This page is an index of `message.type` identifiers and what they get used for, let's try to keep it up to date to simplify message level dissecting. The IDs in the list have their `0x1400` prefix removed since it appears to be static, although this could be an incorrect assumption.

It may be that the high byte is used for type processor identification and the low byte for the query type, possibly something like the following:

| Low Byte | Query Type |
-----------|-------------
| 00 | push from server |
| 01 | get from server |
| 02 | set on server|

Below is the actual type index, once more is discovered it may be worth splitting into categories:

| ID | Use Case |
-----|-----------
| 0801 | ??? |
| 0B01 | ??? |
| 0F01 | ??? |
| 1001 | start casting |
| 1101 | ??? |
| 1201 | ??? |
| 1401 | ??? |
| 1501 | ground effects (or object loading in general) |
| 1601 | ??? |
| 1901 | ??? |
| 1A01 | ??? |
| 1B01 | ??? |
| 1C01 | ??? |
| 1D01 | ??? |
| 1F01 | ??? |
| 2001 | ??? |
| 2101 | ??? |
| 2401 | ??? |
| 2501 | ??? |
| 2801 | ??? |
| 2901 | ??? |
| 2F02 | zone change |
| 3101 | ??? |
| 3201 | ??? |
| 3301 | ??? |
| 3902 | ??? |
| 3A02 | ??? |
| 3B01 | ??? |
| 3B02 | ??? |
| 3C01 | ??? |
| 3F01 | ??? |
| 4001 | ??? |
| 4101 | status application |
| 4201 | server tick/updates - DoT/HoT tick, status wearing off, deaths, ability cancelled/interrupted |
| 4301 | ??? |
| 4401 | ??? |
| 4501 | ??? |
| 4601 | action - payload contains a main action and a list of effects inflicted |
| 4701 | action list - payload is a list of actions (like `4601`) and corresponding targets |
| 4E01 | crafting actions (prepare, sync, start, finish, cancel) |
| 5101 | crafting status updates after a crafting action is executed (progress, quality, state...) |
| 5401 | ??? |
| 5501 | ??? |
| 5601 | ??? |
| 5D01 | ??? |
| 5E01 | ??? |
| 6001 | ??? |
| 6101 | ??? |
| 6201 | ??? |
| 6301 | ??? |
| 6500 | ??? |
| 6901 | ??? |
| 6A00 | ??? |
| 6B01 | ??? |
| 6D01 | ??? |
| 7D00 | ??? |
| 8201 | ??? |
| 9101 | ??? |
| 9401 | ??? |
| 9901 | ??? |
| A501 | ??? |
| BD00 | ??? |
| C900 | ??? |
| CA00 | ??? |
| CB00 | ??? |
| D300 | marketboard info (prices, qty, retainer name...) |
| D700 | ??? |
| D800 | ??? |
| D900 | ??? |
| DC00 | ??? |
| DE00 | ??? |
| DF00 | ??? |
| EC00 | status sync (id, stack, duration, from who) |
| F000 | ??? |
| F700 | ??? |
| F800 | ??? |
| FA00 | ??? |

# New in StormBlood
Following types are found in StormBlood:

| ID | Use Case |
-----|-----------
| F100 | action - payload contains a main action and a list of effects inflicted, same as `4601` with minor changes |
| F400 | action list - replaces `4701`, a list(8 max) of actions like `F100` with a list of corresponding targets appended after the actions |