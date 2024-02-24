ProSkillAPI parties is an addon plugin for ProSkillAPI that allows you to share experience with other party members.

## Quick Links
* [Commands](commands) List of commands
* [Permissions](permissions) List of permissions

## Config Options
| Settings | Options | Descriptions |
| :---: | :---: | :---: |
| max-size | `<amount>` | Maximum size of a party. `<amount>` would be the maximum amount of members the part is allowed to have. |
| invite-time | `<amount>` | How long an invitation lasts in seconds before it is automatically cancelled. |
| remove-on-dc | true/false | If true players will be removed from the party if they disconnect from the server for any reason |
| new-leader-on-dc | true/false | If true the party leader will be replaced if they disconnect for any reason. |
| friendly-fire | true/false | If true, members of the same party can hurt/damage each other |
| party-ally | true/false | If true, members of the same party are considered allies by ProSkillAPI. |
| use-scoreboard | true/false | If true, party information will be displayed in the scoreboard. |
| only-leader-invites | true/false | If true, only the leader of the party can invite new members to the party |
| level-scoreboard | true/false | If true, levels will be shown in the scoreboard instead of health. |

Experience Modifications
| Settings | Options | Descriptions |
| :---: | :---: | :---: |
| radius | `<amount>` | Maximum distance between party members for the exp sharing to take effect, in blocks. Set to 0 to disable exp sharing, or -1 to enable regardless of distance. |
| members| 0/1 | If set to `0` everyone will get the full experience. If set to `1` the experience will be evenly split. |
| level| `0.0 - 0.01` | `0.01` is a good range, this determines the difference in level between party members in order to be in the same party |

Sharing
| Settings | Options | Descriptions |
| :---: | :---: | :---: |
| type| `<type>` | none -> Disables item sharing<br/>sequential -> Members of the party take turns getting items, in a per-unit basis<br/>random -> Each picked up item unit is granted to a random party member<br/>sequential-stack -> Members of the party take turns getting items, in a per-stack basis<br/>random-stack -> Each picked up item stack is granted to a random party member |
| Settings | Options | Descriptions |
| radius | `<amount>` | Maximum distance between party members for the item sharing to take effect, in blocks<br/>Set to -1 to enable regardless of distance |


