SMSApi\Api\Action\Phonebook
ContactList
===============

Class ContactList




* Class name: ContactList
* Namespace: SMSApi\Api\Action\Phonebook
* Parent class: [SMSApi\Api\Action\AbstractAction](SMSApi-Api-Action-AbstractAction)


Methods
-------


### setNumber






#### Arguments

* `$number` **mixed**

---

### filterByPhoneNumber

Set filter contacts by phone number.




#### Arguments

* `$number` **string|SMSApi\Api\Action\Phonebook\number** - <p>phone number</p>

---

### setGroup






#### Arguments

* `$group` **mixed**

---

### filterByGroup

Set filter contacts by group name.




#### Arguments

* `$group` **string** - <p>group name</p>

---

### filterByGroups

Set filter contacts by group names.




#### Arguments

* `$groups` **array**

---

### setGroups






#### Arguments

* `$groups` **array**

---

### setText






#### Arguments

* `$text` **mixed**

---

### search

The result list will contain contacts with given chars string.




#### Arguments

* `$text` **string** - <p>search string</p>

---

### setGender






#### Arguments

* `$gender` **mixed**

---

### filterByGender

Set filter by gender.




#### Arguments

* `$gender` **string** - <p>The value of $gender can be: male, female, unknown</p>

---

### setOrderBy

Set order parameter.




#### Arguments

* `$orderBy` **string** - <p>The value of $orderBy can be: first_name, last_name</p>

---

### setOrderDir

Set order direction.




#### Arguments

* `$orderDir` **string** - <p>The value of $orderBy can be: desc, asc</p>

---

### setLimit

Set result limit.




#### Arguments

* `$limit` **int** - <p>Max limit is 200 contacts</p>

---

### setOffset

Set result offset.




#### Arguments

* `$offset` **int**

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
