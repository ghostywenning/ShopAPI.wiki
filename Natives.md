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
| **func**                | The function to hook (see [Events](https://github.com/KaidoRen/ShopAPI/wiki/Events))     |
| **handle**              | The forward to call                          |
| **this** <br> _optional_  | Only for items created by the current plugin |

### ShopRegisterEvent::return
> Returns a event handle. Use ShopDisableEvent/ShopEnableEvent to toggle the forward

## ShopRegisterEventFromItem
Registers an event for single item

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **func**                | The function to hook (see [Events](https://github.com/KaidoRen/ShopAPI/wiki/Events))     |
| **item**                | Item id                                  |
| **handle**              | The forward to call                      |

### ShopRegisterEventFromItem::return
> Returns a event handle. Use ShopDisableEvent/ShopEnableEvent to toggle the forward

## ShopEnableEvent
Enable calling a function when an event is triggered

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **event**                | The event to enable                     |

### ShopEnableEvent::return
> true or false

## ShopDisableEvent
Disable calling a function when an event is triggered

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **event**                | The event to disable                    |

### ShopDisableEvent::return
> true or false

## ShopPushItem
Creating a new item

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **name**            | Item name                                    |
| **cost**            | Item cost                                    |
| **access**          | Item access                                  |
| **flags**           | Item flags                                   |
| **discounts**       | Enable discounts for this item               |
| **inventory**       | Save item in inventory                       |
| **strkey**          | Unique key to search for the item            |

### ShopPushItem::return
> Index of the new item

## ShopDestroyItem
Delete item

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **item**            | Item id                                      |

## ShopGetItemInfo
Retrieves info about a item

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **item**            | Item id                                      |
| **cost**            | Item cost buffer                             |
| **name**            | Item name buffer                             |
| **namelen**         | Item name buffer len                         |
| **strkey**          | Item string key buffer                       |
| **keylen**          | Item string key buffer len                   |

### ShopGetItemInfo::return
> Item exists (true/false)

## ShopGetItemFlags
Get item flags

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **item**            | Item id                                      |
| **flags**           | Variable to store flags to                   |

### ShopGetItemInfo::return
> Item flags or always IF_None flag

## ShopFindItemByKey
Find item by string key

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **strkey**          | Item string key                              |

### ShopFindItemByKey::return
> Item id