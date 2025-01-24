| **Command**                           | **Description**                                                             | **Permission**                     |
|---------------------------------------|-----------------------------------------------------------------------------|------------------------------------|
| **/family**                           | Base command of the plugin, shows the help page if no arguments provided    | `lunaticfamily.family`             |
| **/family list**                      | Shows a list of your family                                                 | `lunaticfamily.family.list`        |
| **/family list <player>**             | Shows a list of another player's family                                     | `lunaticfamily.family.list.others` |
| **/family tree**                      | Updates your family tree                                                    | `lunaticfamily.family.tree`        |
| **/family background**                | Changes the background of your family tree                                  | `lunaticfamily.family.background`  |
| **/family help**                      | Displays the help page for the family command                               | `lunaticfamily.family`             |
| **/family reload**                    | Reloads the plugin configuration                                            | `lunaticfamily.admin.reload`       |
| **/family delete <uuid>**             | Deletes a player from the database                                          | `lunaticfamily.admin.delete`       |
| **/family create <name> <uuid>**      | Creates a player in the database                                            | `lunaticfamily.admin.create`       |
| **/marry**                            | Base command for marriages, shows the help page if no arguments provided    | `lunaticfamily.marry`              |
| **/marry propose <player>**           | Proposes marriage to a player                                               | `lunaticfamily.marry`              |
| **/marry accept**                     | Accepts a marriage proposal                                                 | `lunaticfamily.marry`              |
| **/marry deny**                       | Denies a marriage proposal                                                  | `lunaticfamily.marry`              |
| **/marry divorce**                    | Divorces your partner                                                       | `lunaticfamily.marry`              |
| **/marry gift**                       | Gifts your partner something                                                | `lunaticfamily.marry.gift`         |
| **/marry heart**                      | Changes the color of your heart in the marriage list                        | `lunaticfamily.marry.emoji`        |
| **/marry list**                       | Shows a list of all marriages                                               | `lunaticfamily.marry.list`         |
| **/marry kiss**                       | Kisses your partner                                                         | `lunaticfamily.marry.kiss`         |
| **/marry priest <player> <player>**   | Marries two other players                                                   | `lunaticfamily.priest.marry`       |
| **/marry help**                       | Displays the help page for the marry command                                | `lunaticfamily.marry`              |
| **/marry set <player> <player>**      | Sets two players as married                                                 | `lunaticfamily.admin.marry`        |
| **/marry unset <player>**             | Unsets a player from a marriage                                             | `lunaticfamily.admin.marry`        |
| **/adopt propose <player>**           | Base command for adoptions, shows the help page if no arguments provided    | `lunaticfamily.adopt`              |
| **/adopt accept**                     | Accepts an adoption proposal                                                | `lunaticfamily.adopt`              |
| **/adopt deny**                       | Denies an adoption proposal                                                 | `lunaticfamily.adopt`              |
| **/adopt kickout <player>**           | Kicks out a child                                                           | `lunaticfamily.adopt`              |
| **/adopt moveout**                    | Moves out of your parents' house                                            | `lunaticfamily.adopt`              |
| **/adopt emoji**                      | Changes the color of your emoji in the adoption list                        | `lunaticfamily.adopt.emoji`        |
| **/adopt list**                       | Shows a list of all adoptions                                               | `lunaticfamily.adopt.list`         |
| **/adopt priest <player> <player>**   | Sets up the adoption of two other players                                   | `lunaticfamily.priest.adopt`       |
| **/adopt help**                       | Displays the help page for the adopt command                                | `lunaticfamily.adopt`              |
| **/adopt set <player> <player>**      | Sets two players as parent and child                                        | `lunaticfamily.admin.adopt`        |
| **/adopt unset <player>**             | Unsets a player from an adoption                                            | `lunaticfamily.admin.adopt`        |
| **/sibling propose <player>**         | Base command for siblinghoods, shows the help page if no arguments provided | `lunaticfamily.sibling`            |
| **/sibling accept**                   | Accepts a sibling proposal                                                  | `lunaticfamily.sibling`            |
| **/sibling deny**                     | Denies a sibling proposal                                                   | `lunaticfamily.sibling`            |
| **/sibling unsibling**                | Unsiblings a player                                                         | `lunaticfamily.sibling`            |
| **/sibling emoji**                    | Changes the color of your emoji in the sibling list                         | `lunaticfamily.sibling.emoji`      |
| **/sibling list**                     | Shows a list of all siblings                                                | `lunaticfamily.sibling.list`       |
| **/sibling priest <player> <player>** | Sets up siblinghood for two other players                                   | `lunaticfamily.priest.sibling`     |
| **/sibling help**                     | Displays the help page for the sibling command                              | `lunaticfamily.sibling`            |
| **/sibling set <player> <player>**    | Sets two players as siblings                                                | `lunaticfamily.admin.sibling`      |
| **/sibling unset <player>**           | Unsets a player from a sibling                                              | `lunaticfamily.admin.sibling`      |
| **/gender**                           | Base command for gender, shows the help page if no arguments provided       | `lunaticfamily.gender`             |
| **/gender set**                       | Sets your gender                                                            | `lunaticfamily.gender`             |
| **/gender info**                      | Shows your gender                                                           | `lunaticfamily.gender`             |
| **/gender info <player>**             | Shows a player's gender                                                     | `lunaticfamily.gender.others`      |
| **/gender help**                      | Displays the help page for the gender command                               | `lunaticfamily.gender`             |
| **/gender set <player>**              | Sets a player's gender                                                      | `lunaticfamily.admin.gender`       |
| **/priest**                           | Base command for priest, shows the help page if no arguments provided       | `lunaticfamily.priest`             |
| **/priest stats**                     | Shows your stats as a priest                                                | `lunaticfamily.priest`             |
| **/priest marry <player> <player>**   | Sets up the marriage of two players                                         | `lunaticfamily.priest.marry`       |
| **/priest sibling <player> <player>** | Sets up the siblinghood of two players                                      | `lunaticfamily.priest.sibling`     |
| **/priest adopt <player> <player>**   | Sets up the adoption of two players                                         | `lunaticfamily.priest.adopt`       |
| **/priest help**                      | Displays the help page for the priest command                               | `lunaticfamily.priest`             |
