SMSApi\Api\Action\Mms
Send
===============

Class Send




* Class name: Send
* Namespace: SMSApi\Api\Action\Mms
* Parent class: [SMSApi\Api\Action\AbstractAction](SMSApi-Api-Action-AbstractAction)


Methods
-------


### setTo

Set mobile phone number of the recipients.




#### Arguments

* `$to` **mixed** - <p>array|string phone number</p>

---

### setGroup

Set name of the group from the phone book to which message should be sent.




#### Arguments

* `$group` **string** - <p>group name</p>

---

### setDateSent

Set scheduled date sending message.

Setting a past date will result in sending message instantly.


#### Arguments

* `$date` **mixed**

---

### setIDx

Set optional custom value sent with SMS and sent back in CALLBACK.




#### Arguments

* `$idx` **string|array**

---

### setCheckIDx

Set checking idx is unique.

Prevents from sending more than one message with the same idx.
When this parameter is set and message with the same idx was
already sent error 53 is returned.


#### Arguments

* `$check` **bool**

---

### setPartner

Set affiliate code.




#### Arguments

* `$partner` **string** - <p>affiliate code</p>

---

### setSubject

Set message subject.




#### Arguments

* `$subject` **string** - <p>subject of message</p>

---

### setSmil

Set MMS smill.




#### Arguments

* `$smil` **string** - <p>xml smill</p>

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
