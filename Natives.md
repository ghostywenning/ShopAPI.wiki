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
* [ShopGetItemsCount](#ShopGetItemsCount)
* [ShopGetItemCustomData](#ShopGetItemCustomData)

***

## ShopRegisterEvent
The function registers a call to the specified function during the triggering of a certain event

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **func**                | The function to hook (see [Events](https://github.com/KaidoRen/ShopAPI/wiki/Events))     |
| **handle**              | The forward to call                          |
| **this** <br> _optional (true)_  | Only for items created by the current plugin |

### ShopRegisterEvent::return
> Returns a event handle. Use ShopDisableEvent/ShopEnableEvent to toggle the forward

***

## ShopRegisterEventFromItem
Registers an event for single item

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **func**                | The function to hook (see [Events](https://github.com/KaidoRen/ShopAPI/wiki/Events))     |
| **item**                | Item id                                  |
| **handle**              | The forward to call                      |

### ShopRegisterEventFromItem::return
> Returns a event handle. Use ShopDisableEvent/ShopEnableEvent to toggle the forward

***

## ShopEnableEvent
Enable calling a function when an event is triggered

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **event**                | The event to enable                     |

### ShopEnableEvent::return
> true or false

***

## ShopDisableEvent
Disable calling a function when an event is triggered

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **event**                | The event to disable                    |

### ShopDisableEvent::return
> true or false

***

## ShopPushItem
Creating a new item

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **name**            | Item name                                    |
| **cost**            | Item cost                                    |
| **access** <br> _optional (ADMIN_ALL)_          | Item access                                  |
| **flags** <br> _optional (IF_None)_           | Item flags                                   |
| **discounts** <br> _optional (true)_       | Enable discounts for this item               |
| **inventory** <br> _optional (false)_       | Save item in inventory                       |
| **strkey** <br> _optional ("")_          | Unique key to search for the item            |
| **cmd** <br> _optional ("")_          | Command for purchase of this item            |
| **data** <br> _optional ("")_          | Custom data            |

### ShopPushItem::return
> Index of the new item

***

## ShopDestroyItem
Delete item

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **item**            | Item id                                      |

***

## ShopGetItemInfo
Retrieves info about a item

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **item**            | Item id                                      |
| **name** <br> _optional_            | Item name buffer                             |
| **namelen** <br> _optional_         | Item name buffer len                         |
| **cost** <br> _optional_            | Variable to store cost to                    |
| **access** <br> _optional_          | Variable to store access flags to            |
| **strkey** <br> _optional_          | Item strkey buffer                           |
| **keylen** <br> _optional_          | Item strkey buffer len                       |
| **cmd** <br> _optional_             | Item cmd buffer                              |
| **cmdlen** <br> _optional_          | Item cmd buffer len                          |

### ShopGetItemInfo::return
> Item exists (true/false)

***

## ShopGetItemFlags
Get item flags

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **item**            | Item id                                      |
| **flags**           | Variable to store flags to                   |

### ShopGetItemInfo::return
> Item flags or always IF_None flag

***

## ShopFindItemByKey
Find item by string key

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **strkey**          | Item string key                              |

### ShopFindItemByKey::return
> Item id

***

## ShopGetItemsCount
Returns a items count

### ShopGetItemsCount::return
> Size of array with items

***

## ShopGetItemCustomData
Returns a custom item data

| Parameter           | Description                                  |
| ------------------- | -------------------------------------------- |
| **item**            | Item id                                      |

### ShopGetItemCustomData::return
> Custom data (int)