### Welcome to the extra-origins wiki! This wiki does not contain the list of powers, just the list of power types and conditions to help with data pack creation. Powers can be found [here.](https://github.com/MoriyaShiine/extra-origins/tree/master/src/main/resources/data/extraorigins/powers)

***

**Power Types**

`extraorigins:radial_menu`
Allows actions to be run from an in game menu, up to four directions (up, down, left, right). Allows conditions.
* `key`: A [Key](https://origins.readthedocs.io/en/latest/types/data_types/key)
* `sprite_location`: An [Identifier](https://origins.readthedocs.io/en/latest/types/data_types/identifier) to be used as the menu's texture.
* `up_action`: An [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types) that is executed when the radial menu's direction is set to `up`. Defaults to `null`.
* `down_action`: An [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types) that is executed when the radial menu's direction is set to `down`. Defaults to `null`.
* `left_action`: An [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types) that is executed when the radial menu's direction is set to `left`. Defaults to `null`.
* `right_action`: An [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types) that is executed when the radial menu's direction is set to `right`. Defaults to `null`.
* `lost_action`: An [Entity Action Type](https://origins.readthedocs.io/en/latest/types/entity_action_types) that is executed when the radial menu power is lost. Defaults to `null`.
* `swap_time`: An [Integer](https://origins.readthedocs.io/en/latest/types/data_types/integer) that determines how long it takes to change directions. Defaults to `20`.
* `default_direction`: The Radial Menu Direction that the power starts at. Defaults to `up`.

`extraorigins:food_effect_immunity`
Grants [Status Effect](https://origins.readthedocs.io/en/latest/types/entity_condition_types/status_effect) immunity from food effects, such as Hunger from Rotten Flesh. Allows conditions.
* `effects`: An [Array](https://origins.readthedocs.io/en/latest/types/data_types/array) of [Status Effects](https://origins.readthedocs.io/en/latest/types/entity_condition_types/status_effect). Optional, defaults to an empty set.
* `inverted`: A [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean). Optional, defaults to `false`.

`extraorigins:modify_size`
Changes the entity's scale. Allows conditions.
* `scale_types`: An [Array](https://origins.readthedocs.io/en/latest/types/data_types/array) of Scale Type [Identifiers](https://origins.readthedocs.io/en/latest/types/data_types/identifier). There is a built in Scale Type that can be used, `extraorigins:modify_size`, which contains width, height, drop size, and visibility.
* `scale`: A [Float](https://origins.readthedocs.io/en/latest/types/data_types/float)


`extraorigins:prevent_block_slowness`
Prevents the entity from being slowed by blocks, such as Cobwebs. Allows conditions.
* `blocks`: An [Array](https://origins.readthedocs.io/en/latest/types/data_types/array) of [Blocks](https://origins.readthedocs.io/en/latest/types/block_condition_types/block). Optional, defaults to an empty set.
* `inverted`: A [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean). Optional, defaults to `false`.

`extraorigins:can_walk_on_powder_snow`
Allows an entity to walk on Powder Snow as if they were wearing Leather Boots. Allows conditions.

`extraorigins:start_riding`
Causes an entity to ride a player. Allows conditions.
* `key`: A [Key](https://origins.readthedocs.io/en/latest/types/data_types/key)

`extraorigins:mob_neutrality`
Prevents mobs from attacking the entity unless the entity attacks first. Allows conditions.
* `entity_types`: An [Array](https://origins.readthedocs.io/en/latest/types/data_types/array) of Entity Type [Identifiers](https://origins.readthedocs.io/en/latest/types/data_types/identifier). Optional, defaults to an empty set.
* `inverted`: A [Boolean](https://origins.readthedocs.io/en/latest/types/data_types/boolean). Optional, defaults to `false`.

***

**Conditions**

`extraorigins:fertilizable`
A [Block Condition](https://origins.readthedocs.io/en/latest/types/block_condition_types) that returns true if the block can be interacted with using Bone Meal.

`extraorigins:radial_menu_direction`
An [Entity Condition](https://origins.readthedocs.io/en/latest/types/entity_condition_types) that returns true if the entity's radial direction from a Radial Menu power is the same as the `direction` field

`extraorigins:piglin_safe`
An [Entity Condition](https://origins.readthedocs.io/en/latest/types/entity_condition_types) that returns true if the dimension the entity is in is safe for Piglins.

`extraorigins:crossbow_arrow`
A [Damage Condition](https://origins.readthedocs.io/en/latest/types/damage_condition_types) that returns true if the entity is an Arrow shot from a Crossbow.