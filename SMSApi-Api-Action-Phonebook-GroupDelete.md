SMSApi\Api\Action\Phonebook
GroupDelete
===============

Class GroupDelete




* Class name: GroupDelete
* Namespace: SMSApi\Api\Action\Phonebook
* Parent class: [SMSApi\Api\Action\AbstractAction](SMSApi-Api-Action-AbstractAction)


Methods
-------


### setGroup






#### Arguments

* `$groupName` **string** - <p>group name</p>

---

### filterByGroupName

Set group to delete.




#### Arguments

* `$groupName` **string** - <p>group name</p>

---

### removeContacts

Set true to remove contacts from phonebook.

If contacts are in other groups, they will be only unbind.

If this flag is false or unset contact will be only unbind from group.


#### Arguments

* `$remove` **bool** - <p>if true contact in group will be removed</p>

---

### file






---

### client






#### Arguments

* `$client` **[SMSApi\Client](SMSApi-Client)**

---

### proxy






#### Arguments

* `$proxy` **[SMSApi\Proxy\Proxy](SMSApi-Proxy-Proxy)**

---

### setTest






#### Arguments

* `$val` **mixed**

---

### execute






---
