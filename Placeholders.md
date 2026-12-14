| Placeholder | Example |
|-|-|
| `%itemcomponent_<slot>:<component>%` | `%itemcomponent_weapon.mainhand:item_name%` |
| `%itemcomponent_<slot>:<component>:<value>%` | `%itemcomponent_armor.head:equippable:slot%` |

## Специальные
| Component | Placeholder | Result (example) |
|-|-|-|
| `consumable/on_consume_effects` | `%itemcomponent_<slot>:consumable:on_consume_effects.<line>.type%` | 1 <br> `apply_effects`, `clear_all_effects`, `play_sound`, `remove_effects`, `teleport_randomly` |
| `custom_name` | `%itemcomponent_<slot>:custom_name:plain%` <br> `%itemcomponent_<slot>:custom_name:minimessage%` | `Dirt` <br> `<blue>Dirt` |
| `item_name` | `%itemcomponent_<slot>:item_name:plain%` <br> `%itemcomponent_<slot>:item_name:minimessage%`| `Dirt` <br> `<blue>Dirt` |
| `lore` | `%itemcomponent_<slot>:lore:<number>%` <br> `%itemcomponent_<slot>:lore:plain%`, `%itemcomponent_<slot>:lore:plain.<number>%`, <br> `%itemcomponent_<slot>:lore:minimessage%`, `%itemcomponent_<slot>:lore:minimessage.<number>%` | 1 <br> 1 <br> 1 |

## Числовые
| Component | Placeholder |  Result (example) |
|-|-|-|
| `consumable/on_consume_effects` | `%itemcomponent_<slot>:consumable:on_consume_effects.count%` | 1 |
| `lore` | `%itemcomponent_<slot>:lore:count%` / `%itemcomponent_<slot>:lore:size%` | 1 |