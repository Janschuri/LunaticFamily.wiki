| Command                           | Description                                                             | Permission                       |
|-----------------------------------|-------------------------------------------------------------------------|----------------------------------|
| /family                           | base command of the plugin, without any args you will get the help page | lunaticfamily.family             |
| /family list                      | show a list of your family                                              | lunaticfamily.family.list        |
| /family list <player>             | show a list of a players family                                         | lunaticfamily.family.list.others |
| /family tree                      | update your family tree                                                 | lunaticfamily.family.tree        |
| /family help                      | show the help page for family command                                   | lunaticfamily.family             |
| /family reload                    | reload the plugin config                                                | lunaticfamily.admin.reload       |
| /family delete <uuid>             | delete a player out of the database                                     | lunaticfamily.admin.delete       |
| /family create <name> <uuid>      | create a player in the database                                         | lunaticfamily.admin.create       |
|                                   |                                                                         |                                  |
| /marry                            | marry other players                                                     | lunaticfamily.marry              |
| /marry propose <player>           | propose to a player                                                     | lunaticfamily.marry              |
| /marry accept                     | accept a proposal                                                       | lunaticfamily.marry              |
| /marry deny                       | deny a proposal                                                         | lunaticfamily.marry              |
| /marry divorce                    | divorce your partner                                                    | lunaticfamily.marry              |
| /marry gift                       | gift your partner something                                             | lunaticfamily.marry.gift         |
| /marry heart                      | change the color of your heart in the marriage list                     | lunaticfamily.marry.emoji        |
| /marry list                       | show a list of all marriages                                            | lunaticfamily.marry.list         |
| /marry kiss                       | kiss your partner                                                       | lunaticfamily.marry.kiss         |
| /marry help                       | show the help page for marry command                                    | lunaticfamily.marry              |
| /marry set <player> <player>      | set two players as married                                              | lunaticfamily.admin.marry        |
| /marry unset <player>             | unset a player from a marriage                                          | lunaticfamily.admin.marry        |
|                                   |                                                                         |                                  |
| /adopt propose <player>           | propose to adopt a player                                               | lunaticfamily.adopt              |
| /adopt accept                     | accept a proposal                                                       | lunaticfamily.adopt              |
| /adopt deny                       | deny a proposal                                                         | lunaticfamily.adopt              |
| /adopt kickout <player>           | kick out a child                                                        | lunaticfamily.adopt              |
| /adopt moveout                    | move out of your parents house                                          | lunaticfamily.adopt              |
| /adopt emoji                      | change the color of your emoji in the adoption list                     | lunaticfamily.adopt.emoji        |
| /adopt list                       | show a list of all adoptions                                            | lunaticfamily.adopt.list         |
| /adopt help                       | show the help page for adopt command                                    | lunaticfamily.adopt              |
| /adopt set <player> <player>      | set two players as parent and child                                     | lunaticfamily.admin.adopt        |
| /adopt unset <player>             | unset a player from an adoption                                         | lunaticfamily.admin.adopt        |
|                                   |                                                                         |                                  |
| /sibling propose <player>         | propose to be a sibling                                                 | lunaticfamily.sibling            |
| /sibling accept                   | accept a proposal                                                       | lunaticfamily.sibling            |
| /sibling deny                     | deny a proposal                                                         | lunaticfamily.sibling            |
| /sibling unsibling                | unsibling a player                                                      | lunaticfamily.sibling            |
| /sibling emoji                    | change the color of your emoji in the sibling list                      | lunaticfamily.sibling.emoji      |
| /sibling list                     | show a list of all siblings                                             | lunaticfamily.sibling.list       |
| /sibling help                     | show the help page for sibling command                                  | lunaticfamily.sibling            |
| /sibling set <player> <player>    | set two players as siblings                                             | lunaticfamily.admin.sibling      |
| /sibling unset <player>           | unset a player from a sibling                                           | lunaticfamily.admin.sibling      |
|                                   |                                                                         |                                  |
| /gender                           | specify your gender                                                     | lunaticfamily.gender             |
| /gender set                       | set your gender                                                         | lunaticfamily.gender             |
| /gender info                      | show your gender                                                        | lunaticfamily.gender             |
| /gender info <player>             | show a players gender                                                   | lunaticfamily.gender.others      |
| /gender help                      | show the help page of gender command                                    | lunaticfamily.gender             |
| /gender set <player>              | set a players gender                                                    | lunaticfamily.admin.gender       |
|                                   |                                                                         |                                  |
| /priest stats                     | show your stats as a priest                                             | lunaticfamily.priest             |
| /priest marry <player> <player>   | setup the marriage of two players                                       | lunaticfamily.priest.marry       |
| /priest sibling <player> <player> | setup the siblinghood of two players                                    | lunaticfamily.priest.sibling     |
| /priest adopt <player> <player>   | setup the adoption of two players                                       | lunaticfamily.priest.adopt       |
| /priest help                      | show the help page of priest command                                    | lunaticfamily.priest             |