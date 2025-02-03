# config.yml

### `servers`:
- **Description**: List of servers that are connected to the proxy via LunaticFamily
- **Default**: `[server1, server2]`

### `use_proxy`
- **Description**: Enables proxy server configuration for LunaticFamily
- **Default**: `false`
- **Note**: When enabled, all other settings are ignored

### `default_gender`
- **Description**: Sets the default gender for new family members
- **Default**: `"fe"`
- **Possible Values**: All genders with specified relation translations in langfile

### `use_vault`
- **Description**: Enables or disables withdrawal of money through Vault
- **Default**: `true`

### `decision_as_inv_gui`
- **Description**: Determines if decisions are made through an inventory GUI or clickable chat messages
- **Default**: `false`

### `command_withdraws`
A collection of withdrawal amounts for various family-related actions. Each setting represents the amount withdrawn when performing specific actions.

- `marry_proposing_player`: `10.0`
- `marry_proposed_player`: `10.0`
- `marry_divorce_leaving_player`: `10.0`
- `marry_divorce_left_player`: `10.0`
- `adopt_parent`: `10.0`
- `adopt_child`: `10.0`
- `adopt_kickout_parent`: `10.0`
- `adopt_kickout_child`: `10.0`
- `adopt_moveout_parent`: `10.0`
- `adopt_moveout_child`: `10.0`
- `sibling_proposing_player`: `10.0`
- `sibling_proposed_player`: `10.0`
- `sibling_unsibling_leaving_player`: `10.0`
- `sibling_unsibling_left_player`: `10.0`
- `priest_marry`: `10.0`
- `priest_marry_player`: `10.0`
- `priest_adopt`: `10.0`
- `priest_adopt_child`: `10.0`
- `priest_adopt_parent`: `10.0`
- `priest_sibling`: `10.0`
- `priest_sibling_player`: `10.0`

### `default_background`
- **Description**: Sets the default background for family-related interfaces
- **Default**: `"moss_block"`

### `backgrounds`
- **Description**: List of suggested backgrounds for family tree, even if not on the list, players can still use them
- **Default**:
    - `"moss_block"`
    - `"oak_planks"`
    - `"red_wool"`
    - `"pink_wool"`
    - `"diamond_block"`
    - `"gold_block"`

### `allow_single_adopt`
- **Description**: Allows single players to adopt children, even if they are not married
- **Default**: `true`

### `language`
- **Description**: Sets the language for the plugin
- **Default**: `"EN"`

### `use_crazy_advancement_api`
- **Description**: Enables the family tree in the treeAdvancement tab, you need to install the CrazyAdvancements plugin for your specific minecraft version
- **Default**: `false`

### `date_format`
- **Description**: Defines the format for displaying dates
- **Default**: `"yyyy-MM-dd HH:mm:ss"`

### `distances`
Settings defining the interaction ranges for various actions:
- `marry_kiss_range`: `3`
- `marry_propose_range`: `3`
- `marry_priest_range`: `3`
- `adopt_propose_range`: `3`
- `sibling_propose_range`: `3`
- `sibling_priest_range`: `3`
- `adopt_priest_range`: `3`

### `success_commands`
Configurable commands to be executed after specific family-related events. Supports placeholders like `%player1%`, `%player2%`, `%priest%`, etc.

Supported event types:
- `marry`
- `marry_priest`
- `adopt`
- `adopt_priest`
- `adopt_single`
- `sibling`
- `sibling_priest`
- `divorce`
- `kickout`
- `moveout`
- `kickout_single`
- `moveout_single`

### `emoji_colors`
Default colors for family status emojis:
- `married`: `"white"`
- `unmarried`: `"gray"`
- `adopted`: `"white"`
- `unadopted`: `"gray"`
- `siblinged`: `"white"`
- `unsiblinged`: `"gray"`

### `colors`
Predefined color palette with hex color codes for various color names:
- `black`: `"#000000"`
- `dark_blue`: `"#0000AA"`
- And more... (you can add your own colors)

The `family_list` defines which relationships are displayed in the family list. The default list includes all possible relationships.

default:

    - partner
    - sibling
    - first_child
    - second_child
    - first_parent
    - second_parent
    - first_grandchild
    - second_grandchild
    - third_grandchild
    - fourth_grandchild
    - first_grandparent
    - second_grandparent
    - third_grandparent
    - fourth_grandparent
    - first_parent_in_law
    - second_parent_in_law
    - first_child_in_law
    - second_child_in_law
    - first_aunt_or_uncle
    - second_aunt_or_uncle
    - third_aunt_or_uncle
    - fourth_aunt_or_uncle
    - first_sibling_in_law
    - second_sibling_in_law
    - first_cousin
    - second_cousin
    - third_cousin
    - fourth_cousin
    - first_niece_or_nephew
    - second_niece_or_nephew
    - first_great_grandparent
    - second_great_grandparent
    - third_great_grandparent
    - fourth_great_grandparent
    - fifth_great_grandparent
    - sixth_great_grandparent
    - seventh_great_grandparent
    - eighth_great_grandparent
    - first_great_aunt_or_uncle
    - second_great_aunt_or_uncle
    - third_great_aunt_or_uncle
    - fourth_great_aunt_or_uncle
    - first_grandchild_in_law
    - second_grandchild_in_law
    - third_grandchild_in_law
    - fourth_grandchild_in_law
    - first_great_grandchild
    - second_great_grandchild
    - third_great_grandchild
    - fourth_great_grandchild
    - fifth_great_grandchild
    - sixth_great_grandchild
    - seventh_great_grandchild
    - eighth_great_grandchild