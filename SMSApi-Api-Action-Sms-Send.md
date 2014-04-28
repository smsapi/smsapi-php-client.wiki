SMSApi\Api\Action\Sms
Send
===============

Class AbstractAction




* Class name: Send
* Namespace: SMSApi\Api\Action\Sms
* Parent class: [SMSApi\Api\Action\AbstractAction](SMSApi-Api-Action-AbstractAction)


Methods
-------


### setText

Set SMS text message.

Content of one message is normally 160 characters per single
SMS or 70 in case of using at least one special character


#### Arguments

* `$text` **mixed**

---

### setEncoding

Set the SMS encoding charset, default is UTF-8.

Example:
windows-1250
iso-8859-2


#### Arguments

* `$encoding` **string**

---

### setTo

Set mobile phone number of the recipients.




#### Arguments

* `$to` **string|array|int** - <p>Phone number recipient/s.</p>

---

### setGroup

Set name of the group from the phone book to which message should be sent.




#### Arguments

* `$group` **string** - <p>String group name</p>

---

### setDateSent

Set scheduled date sending message.

Setting a past date will result in sending message instantly.


#### Arguments

* `$date` **mixed** - <p>set timestamp or ISO 8601 date format</p>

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

### setDateExpire

Set expiration date.

Message expiration date (in unix timestamp) is a date after which message won't be
delivered if it wasn't delivered yet. The difference between date sent and expiration
date can't be less than 1 hour and more than 12 hours. Time will be set with
tolerance +/- 5 minutes.


#### Arguments

* `$date` **int** - <p>in timestamp</p>

---

### setSender

Set name of the sender.

To send SMS as ECO use sender name `ECO`.
To send SMS as 2Way use sender name `2Way`.

Only verified names are being accepted.


#### Arguments

* `$sender` **string** - <p>sender name or eco or 2way</p>

---

### setSingle

Set protection from send multipart messages.

If the message will contain more than 160 chars (single message) it won't be
sent and return error


#### Arguments

* `$single` **bool**

---

### setNoUnicode

Set protection from sending messages containing special characters.




#### Arguments

* `$noUnicode` **bool** - <p>if true turn on protection</p>

---

### setDataCoding

Set SMS message data coding.

This parameter allows to send WAP PUSH messages.

Example: bin


#### Arguments

* `$dataCoding` **string**

---

### setFlash

Set SMS message in flash mode.

Flash SMS are automatically presented on the mobile screen and
have to be saved to be default stored in inbox.


#### Arguments

* `$flash` **bool**

---

### setNormalize

Set normalize SMS text.

Removing dialectic characters from message.


#### Arguments

* `$normalize` **bool**

---

### setFast

Set higher priority of sending message.

Prohibited for bulk messages.


#### Arguments

* `$fast` **bool** - <p>if true set higher priority otherwise normal priority</p>

---

### SetParam

Set personalized parameters to bulk messages.




#### Arguments

* `$i` **int**
* `$text` **string|string[]**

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
