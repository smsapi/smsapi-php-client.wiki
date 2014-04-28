SMSApi\Api\Action\User
Edit
===============

Class Edit




* Class name: Edit
* Namespace: SMSApi\Api\Action\User
* Parent class: [SMSApi\Api\Action\User\Add](SMSApi-Api-Action-User-Add)


Methods
-------


### setUsername

New account user name.




#### Arguments

* `$username` **string** - <p>account name</p>

---

### filterByUsername

Set username to edit account.




#### Arguments

* `$username` **string** - <p>user name to edit</p>

---

### setPassword

Set account password encoded md5 algorithm.




#### Arguments

* `$password` **string** - <p>password encoded md5</p>

---

### setPasswordApi

Set account api password hashed with md5.




#### Arguments

* `$password` **string** - <p>password api encoded md5</p>

---

### setLimit

Set credit limit granted to account.




#### Arguments

* `$limit` **SMSApi\Api\Action\User\number** - <p>limit</p>

---

### setMonthLimit

Set month credits, the amount that will be granted 1st day of every month.




#### Arguments

* `$limit` **SMSApi\Api\Action\User\number** - <p>limit number</p>

---

### setFullAccessSenderNames

Set access to main account sender names.




#### Arguments

* `$access` **bool** - <p>if true access is granted</p>

---

### setSenders






#### Arguments

* `$access` **mixed**

---

### setFullAccessPhoneBook

Set access to main account phonebook contacts.




#### Arguments

* `$access` **bool**

---

### setPhonebook






#### Arguments

* `$access` **mixed**

---

### setActive

Set account active status.




#### Arguments

* `$val` **bool** - <p>if true set account enable otherwise disabled</p>

---

### setInfo

Set additional account description.




#### Arguments

* `$info` **string** - <p>description</p>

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
