SMSApi\Api\Action\Vms
Send
===============

Class Send




* Class name: Send
* Namespace: SMSApi\Api\Action\Vms
* Parent class: [SMSApi\Api\Action\AbstractAction](SMSApi-Api-Action-AbstractAction)


Methods
-------


### file






---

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

### setFile

Set local audio filename.




#### Arguments

* `$file` **mixed**

---

### setTts

Set text to voice synthesizer.




#### Arguments

* `$tts` **string** - <p>text to read</p>

---

### setSkipGsm

Set flag to not send messages on cell phone numbers.




#### Arguments

* `$skipGsm` **mixed**

---

### setTtsLector

Set lector name.




#### Arguments

* `$lector` **string** - <p>The value of $lector can be: agnieszka, ewa, jacek, jan or maja</p>

---

### setFrom

Set called number. Leaving the field blank causes the sending of the default number of callers.




#### Arguments

* `$from` **mixed**

---

### setTry

Set number of connection attempts.




#### Arguments

* `$try` **integer** - <p>Number of connection attempts</p>

---

### setInterval

Set the time in seconds where the connection have to be repeated
in the case of not answer by receiver or reject this connection.




#### Arguments

* `$interval` **integer** - <p>Time in seconds</p>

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
