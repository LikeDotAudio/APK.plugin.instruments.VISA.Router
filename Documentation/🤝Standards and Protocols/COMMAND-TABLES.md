# Command tables

A script made this list from the `.komand` files: 38 entries.
Do not edit by hand.


## `3235/3235.komand` — 3235


### set (2)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Close_Channels` | `CLOSE <channel_list>` | string |  |
| `Open_Channels` | `OPEN <channel_list>` | string |  |

### do (34)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Close_Card_0` | `CLOSE 000-099` |  |  |
| `Close_All` | `CLOSE 000-999` |  |  |
| `Close_Card_1` | `CLOSE 100-199` |  |  |
| `Close_Card_6` | `CLOSE 600-699` |  |  |
| `Connect_Card_6_AB0` | `CLOSE 690` |  |  |
| `Connect_Card_6_AB1` | `CLOSE 691` |  |  |
| `Connect_Card_6_AB2` | `CLOSE 692` |  |  |
| `Connect_Card_6_AB3` | `CLOSE 693` |  |  |
| `Close_Card_7` | `CLOSE 700-799` |  |  |
| `Connect_Card_7_AB0` | `CLOSE 790` |  |  |
| `Connect_Card_7_AB1` | `CLOSE 791` |  |  |
| `Connect_Card_7_AB2` | `CLOSE 792` |  |  |
| `Connect_Card_7_AB3` | `CLOSE 793` |  |  |
| `Close_Card_8` | `CLOSE 800-899` |  |  |
| `Connect_Card_8_AB0` | `CLOSE 890` |  |  |
| `Connect_Card_8_AB1` | `CLOSE 891` |  |  |
| `Connect_Card_8_AB2` | `CLOSE 892` |  |  |
| `Connect_Card_8_AB3` | `CLOSE 893` |  |  |
| `Close_Card_9` | `CLOSE 900-999` |  |  |
| `Connect_Card_9_AB0` | `CLOSE 990` |  |  |
| `Connect_Card_9_AB1` | `CLOSE 991` |  |  |
| `Connect_Card_9_AB2` | `CLOSE 992` |  |  |
| `Connect_Card_9_AB3` | `CLOSE 993` |  |  |
| `Clear_State` | `CLR` |  |  |
| `Card_Reset` | `CRESET <slot>` |  |  |
| `Open_Card_0` | `OPEN 000-099` |  |  |
| `Open_All` | `OPEN 000-999` |  |  |
| `Open_Card_1` | `OPEN 100-199` |  |  |
| `Open_Card_6` | `OPEN 600-699` |  |  |
| `Open_Card_7` | `OPEN 700-799` |  |  |
| `Open_Card_8` | `OPEN 800-899` |  |  |
| `Open_Card_9` | `OPEN 900-999` |  |  |
| `Reset_Device` | `RESET` |  |  |
| `Select_Channel` | `SELECT <chan>` |  |  |

### nab (2)

| Command | SCPI | Argument | Unverified |
|---|---|---|---|
| `Query_Channel_State` | `CLOSE? <chan>` |  | yes |
| `Query_Slot_ID` | `ID? <slot>` |  | yes |
