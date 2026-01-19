### Welcome to the extra-origins wiki! This wiki does not contain the list of powers, just the list of power types, conditions, and actions to help with data pack creation. Powers can be found [here.](https://github.com/MoriyaShiine/extra-origins/tree/main/src/main/resources/data/extraorigins/powers)

## Power Types
`extraorigins:can_walk_on_powder_snow`
Allows an entity to walk on Powder Snow as if they were wearing Leather Boots. Allows conditions.

`extraorigins:delayed_hitbox`
Allows an entity to be hit after an attacker's crosshair has left its hitbox for a certain amount of ticks. Allows conditions.
* `ticks`: A positive [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/).

`extraorigins:food_effect_immunity`
Grants Status Effect immunity from food effects, such as Hunger from Rotten Flesh. Allows conditions.
* `effects`: An [Array](https://origins.readthedocs.io/en/latest/types/data_types/array/) of [Status Effects](https://origins.readthedocs.io/en/latest/types/entity_condition_types/status_effect/). Defaults to `empty`.
* `inverted`: A [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/). Defaults to `false`.

`extraorigins:innate_unbreaking`
Causes tools to have an innate level of the Unbreaking enchantment that stacks with the actual enchantment. Allows conditions.
* `item_condition`: An [Item Condition](https://origins.readthedocs.io/en/latest/types/item_condition_types/). Defaults to `empty`. If `empty`, applies to all items.
* `level`: A positive [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/).

`extraorigins:mob_neutrality`
Prevents mobs from attacking or fleeing from the entity unless the entity attacks first. Allows conditions.
* `target_condition`: An [Entity Condition](https://origins.readthedocs.io/en/latest/types/entity_condition_types/), defaults to `empty`. If `empty`, applies to all entities.

`extraorigins:modify_hostile_detection_range`
Modifiers the detection range of hostile mobs targeting the entity. Allows conditions.
* `modifier`: An [Attribute Modifier](https://origins.readthedocs.io/en/latest/types/data_types/attribute_modifier/). Defaults to `empty`. If `empty`, `modifiers` must be defined.
* `modifiers`: An [Array](https://origins.readthedocs.io/en/latest/types/data_types/array/) of [Attribute Modifiers](https://origins.readthedocs.io/en/latest/types/data_types/attribute_modifier/). Defaults to `empty`. If `empty`, `modifier` must be defined.

`extraorigins:modify_item_attributes`
Modifies the attributes of an item and displays the attributes in the item's tooltip. Allows conditions.
* `modifier`: An [Attribute Modifier](https://origins.readthedocs.io/en/latest/types/data_types/attribute_modifier/). Defaults to `empty`. If `empty`, `modifiers` must be defined.
* `modifiers`: An [Array](https://origins.readthedocs.io/en/latest/types/data_types/array/) of [Attribute Modifiers](https://origins.readthedocs.io/en/latest/types/data_types/attribute_modifier/). Defaults to `empty`. If `empty`, `modifier` must be defined.
* `update_health`: A [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean/). Determines whether the health percentage will update to match the entity's new maximum health. Defaults to `true`.
* `item_condition`: An [Item Condition](https://origins.readthedocs.io/en/latest/types/item_condition_types/).
* `slot`: A [String](https://origins.readthedocs.io/en/latest/types/data_types/string/). Determines which equipment slot to check for the item. Accepts `"any"`, `"mainhand"`, `"offhand"`, `"hand"`, `"head"`, `"chest"`, `"legs"`, `"feet"`, `"armor"`, and `"body"`.
* `tick_rate`: A positive [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer/). The frequency (in ticks) with which to check the condition. Lower values mean the condition changes are detected more quickly, but this comes at a potential performance cost. Defaults to `10`.

`extraorigins:prevent_block_slowness`
Prevents the entity from being slowed by blocks, such as Cobwebs. Allows conditions.

`extraorigins:radial_menu`
Allows actions to be run from an in game menu, up to four directions (up, down, left, right). Allows conditions.
* `key`: A [Key](https://origins.readthedocs.io/en/latest/types/data_types/key).
* `sprite_location`: An [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier) to be used as the menu's texture.
* `up_action`: An [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types) that is executed when the radial menu's direction is set to `up`. Defaults to `empty`.
* `down_action`: An [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types) that is executed when the radial menu's direction is set to `down`. Defaults to `empty`.
* `left_action`: An [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types) that is executed when the radial menu's direction is set to `left`. Defaults to `empty`.
* `right_action`: An [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types) that is executed when the radial menu's direction is set to `right`. Defaults to `empty`.
* `lost_action`: An [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types) that is executed when the radial menu power is lost. Defaults to `empty`.
* `swap_time`: An [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer) that determines how long it takes to change directions. Defaults to `20`.
* `default_direction`: A [String](https://origins.readthedocs.io/en/latest/types/data_types/string/). Determines which Radial Direction that the power starts at. Accepts `"up"`, `"down"`, `"left"`, and `"right"`. Defaults to `up`.

`extraorigins:random_power_granter`
Causes an entity to have 3 additional random powers that change every 5 to 15 minutes.

## Condition Types
`extraorigins:fertilizable`
A [Block Condition](https://origins.readthedocs.io/en/latest/types/block_condition_types) that returns true if the block can be grown using Bone Meal.

`extraorigins:crossbow_projectile`
A [Damage Condition](https://origins.readthedocs.io/en/latest/types/damage_condition_types) that returns true if the entity is a projectile shot from a Crossbow.

`extraorigins:piglin_safe`
An [Entity Condition](https://origins.readthedocs.io/en/latest/types/entity_condition_types) that returns true if the dimension the entity is in is safe for Piglins.

`extraorigins:radial_menu_direction`
An [Entity Condition](https://origins.readthedocs.io/en/latest/types/entity_condition_types) that returns true if the entity's radial direction from a Radial Menu `power` is equal to a `direction`.

## Action Types
`extraorigins:block_raycast_action`
An [Entity Action](https://origins.readthedocs.io/en/latest/types/entity_action_types/) that performs a [Block Action](https://origins.readthedocs.io/en/latest/types/block_action_types/) (or actions) and an [Entity Action](https://origins.readthedocs.io/en/latest/types/entity_action_types/) (or actions) if a [Block Condition](https://origins.readthedocs.io/en/latest/types/block_condition_types) is met at the block the entity is looking at.