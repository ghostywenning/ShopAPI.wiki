# Events
* [ShopRegisterEvent](#ShopRegisterEvent)
* [ShopRegisterEventFromItem](#ShopRegisterEventFromItem)
* [ShopEnableEvent](#ShopEnableEvent)
* [ShopDisableEvent](#ShopDisableEvent)

# Items
* [ShopPushItem](#ShopPushItem)
* [ShopDestroyItem](#ShopDestroyItem)
* [ShopGetItemInfo](#ShopGetItemInfo)
* [ShopGetItemFlags](#ShopGetItemFlags)

***

## ShopRegisterEvent
The function registers a call to the specified function during the triggering of a certain event

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **func**                | The function to hook (see [Events](https://github.com/KaidoRen/ShopAPI/wiki/Events-🇺🇸))     |
| **handle**              | The forward to call                          |
| **this** <br> _optional_  | Only for items created by the current plugin |

## ShopRegisterEventFromItem
In the process...