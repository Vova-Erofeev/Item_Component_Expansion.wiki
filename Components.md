Подробнее см. на [Minecraft Wiki](https://minecraft.wiki/w/Data_component_format)

## Простые компоненты
| Component | Value |
|-|-|
| `damage` | |
| `dyed_color` | |
| `enchantment_glint_override` | |
| `equippable` | `allowed_entities`, `asset_id`, `camera_overlay`, `can_be_sheared`, `damage_on_hurt`, `dispensable`, `equip_on_interact`, `equip_sound`, `shearing_sound`, `slot`, `swappable` |
| `food` | `can_always_eat`, `nutrition`, `saturation` |
| `glider` | |
| `item_model` | |
| `item_name` | |
| `lore` | |
| `max_damage` | |
| `max_stack_size` | |
| `rarity` | |
| `repair_cost` | |
| `tool` | `can_destroy_blocks_in_creative`, `damage_per_block`, `default_mining_speed`, ~`rules`~ |
| `tooltip_display` | `hidden_components`, `hide_tooltip`, `split_lines`|
| `unbreakable` | |
| `use_cooldown` | `cooldown_group`, `seconds` |
| `weapon` | `disable_blocking_for_seconds`, `item_damage_per_attack` |

# Нововведения
## Простые компоненты
| Component | Value |
|-|-|
| [attribute_modifiers](https://github.com/Vova-Erofeev/Item_Component_Expansion/blob/main/repository/components/Attribute_Modifiers.md) | `amount`, `display`, `id`, `operation`, `type`, `slot` |

## Сложные компоненты
| Component | Value |
|-|-|
| [attribute_modifiers](https://github.com/Vova-Erofeev/Item_Component_Expansion/blob/main/repository/components/Attribute_Modifiers.md) | `amount`, `display`, `id`, `operation`, `type`, `slot` |
| [consumable](https://github.com/Vova-Erofeev/Item_Component_Expansion/blob/main/repository/components/Consumable.md) | `animation`, `consume_seconds`, `has_consume_particles`, `on_consume_effects`, `sound` |
| [custom_model_data](https://github.com/Vova-Erofeev/Item_Component_Expansion/blob/main/repository/components/Custom_Model_Data.md) | `colors`, `flags`, `floats`, `strings` |