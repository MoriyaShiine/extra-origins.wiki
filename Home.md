### Welcome to the extra-origins wiki! This wiki does not contain the list of powers, just the list of power types and conditions to help with data pack creation. Powers can be found [here.](https://github.com/MoriyaShiine/extra-origins/tree/master/src/main/resources/data/extraorigins/powers)

***

**Power Types**

`extraorigins:bone_meal`
Applies the Bone Meal item effect to the block the entity is looking at. Costs a configurable amount of exhaustion, and doesn't work if the block can't have the Bone Meal item used on it. Allows conditions.
* `exhaustion`: A [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/). Optional, defaults to `0`.
* `key`: A [Key](https://origins.readthedocs.io/en/latest/types/data_types/key)

`extraorigins:start_riding`
Causes an entity to ride a player. Allows conditions.
* `key`: A [Key](https://origins.readthedocs.io/en/latest/types/data_types/key)

`extraorigins:modify_size`
Changes the entity's scale based on the `scale_types` [Array](https://origins.readthedocs.io/en/latest/types/data_types/array/). Allows conditions.
* `scale_types`: An [Array](https://origins.readthedocs.io/en/latest/types/data_types/array/) of Scale Type [Identifiers](https://origins.readthedocs.io/en/latest/types/data_types/identifier/). Optional, defaults to `extraorigins:modify_size` which contains width, height, drop size, and visibility.
* `scale`: A [Float](https://origins.readthedocs.io/en/latest/types/data_types/float/)

`extraorigins:mob_neutrality`
Prevents mobs from attacking the entity unless the entity attacks first. Allows conditions.
* `entity_types`: An [Array](https://origins.readthedocs.io/en/latest/types/data_types/array/) of Entity Type [Identifiers](https://origins.readthedocs.io/en/latest/types/data_types/identifier/)

***

**Conditions**

`extraorigins:piglin_safe`
An [Entity Condition](https://origins.readthedocs.io/en/latest/types/entity_condition_types/) that returns true if the dimension the entity is in is safe for Piglins.

`extraorigins:crossbow_arrow`
A [Damage Condition](https://origins.readthedocs.io/en/latest/types/damage_condition_types/) that returns true if the entity is an Arrow shot from a Crossbow.