### Shop_OpenMenu
| Parameters           | Description                            |
| --------------------| ---------------------------------------|
| (const _player_)    | Called when the shop menu is opened    |


***

### Shop_AddItemToMenu
| Parameters                                  | Description                               |
| -------------------------------------------| ------------------------------------------|
| (const _player_, const ShopItem: _item_)   | Called before adding an items to the menu |

***

### Shop_ItemEnablePressing
| Parameters                                  | Description                               |
| -------------------------------------------| ------------------------------------------|
| (const _player_, const ShopItem: _item_)   | Called before enable pressing for item    |

***

### Shop_ItemBuy
| Parameters                                                        | Description                               |
| -----------------------------------------------------------------| ------------------------------------------|
| (const _player_, const ShopItem: _item_, BuyState: _buyState_)   | Called when buying any item               |

| Buy State                                            | Description                                         |
| -----------------------------------------------------| ----------------------------------------------------|
| _Buy_NotEnoughMoney_                                 | Not enough money                                    |
| _Buy_PlayerDead_                                     | Player is dead (if item with flag `IF_OnlyAlive`)   |
| _Buy_PlayerAlive_                                    | Player is alive (if item with flag `IF_OnlyDead`)   |
| _Buy_OK_                                             | All conditions are satisfied for purchase           |