# Quickstart


Send an SMS

```php
<?php

require_once 'smsapi/Autoload.php';

$client = new \SMSApi\Client('login');
$client->setPasswordHash( md5('super tajne haslo') );

$smsapi = new \SMSApi\Api\SmsFactory();
$smsapi->setClient($client);

try {

	$actionSend = $smsapi->actionSend();

	$actionSend->setTo('600xxxxxx');
	$actionSend->setText('Hello World!!');
	$actionSend->setSender('SMSAPI.pl');

	$response = $actionSend->execute();

	foreach( $response->getList() as $status ) {
		echo  $status->getNumber() . ' ' . $status->getPoints() . ' ' . $status->getStatus();
	}
}
catch( \SMSApi\Exception\SmsapiException $e ) {
	echo 'ERROR: ' . $e->getMessage();
}
```

# Examples

[Example Code](Examples)

# API Index


* SMSApi
    * SMSApi\Api
        * SMSApi\Api\Action
            * [AbstractAction](SMSApi-Api-Action-AbstractAction)
            * SMSApi\Api\Action\Mms
                * [Delete](SMSApi-Api-Action-Mms-Delete)
                * [Get](SMSApi-Api-Action-Mms-Get)
                * [Send](SMSApi-Api-Action-Mms-Send)
            * SMSApi\Api\Action\Phonebook
                * [ContactAdd](SMSApi-Api-Action-Phonebook-ContactAdd)
                * [ContactDelete](SMSApi-Api-Action-Phonebook-ContactDelete)
                * [ContactEdit](SMSApi-Api-Action-Phonebook-ContactEdit)
                * [ContactGet](SMSApi-Api-Action-Phonebook-ContactGet)
                * [ContactList](SMSApi-Api-Action-Phonebook-ContactList)
                * [GroupAdd](SMSApi-Api-Action-Phonebook-GroupAdd)
                * [GroupDelete](SMSApi-Api-Action-Phonebook-GroupDelete)
                * [GroupEdit](SMSApi-Api-Action-Phonebook-GroupEdit)
                * [GroupGet](SMSApi-Api-Action-Phonebook-GroupGet)
                * [GroupList](SMSApi-Api-Action-Phonebook-GroupList)
            * SMSApi\Api\Action\Sender
                * [Add](SMSApi-Api-Action-Sender-Add)
                * [Delete](SMSApi-Api-Action-Sender-Delete)
                * [SenderDefault](SMSApi-Api-Action-Sender-SenderDefault)
                * [SenderList](SMSApi-Api-Action-Sender-SenderList)
            * SMSApi\Api\Action\Sms
                * [Delete](SMSApi-Api-Action-Sms-Delete)
                * [Get](SMSApi-Api-Action-Sms-Get)
                * [Send](SMSApi-Api-Action-Sms-Send)
            * SMSApi\Api\Action\User
                * [Add](SMSApi-Api-Action-User-Add)
                * [Edit](SMSApi-Api-Action-User-Edit)
                * [Get](SMSApi-Api-Action-User-Get)
                * [GetPoints](SMSApi-Api-Action-User-GetPoints)
                * [UserList](SMSApi-Api-Action-User-UserList)
            * SMSApi\Api\Action\Vms
                * [Delete](SMSApi-Api-Action-Vms-Delete)
                * [Get](SMSApi-Api-Action-Vms-Get)
                * [Send](SMSApi-Api-Action-Vms-Send)
        * [ActionFactory](SMSApi-Api-ActionFactory)
        * [MmsFactory](SMSApi-Api-MmsFactory)
        * [PhonebookFactory](SMSApi-Api-PhonebookFactory)
        * SMSApi\Api\Response
            * [AbstractResponse](SMSApi-Api-Response-AbstractResponse)
            * [ContactResponse](SMSApi-Api-Response-ContactResponse)
            * [ContactsResponse](SMSApi-Api-Response-ContactsResponse)
            * [CountableResponse](SMSApi-Api-Response-CountableResponse)
            * [ErrorResponse](SMSApi-Api-Response-ErrorResponse)
            * [GroupResponse](SMSApi-Api-Response-GroupResponse)
            * [GroupsResponse](SMSApi-Api-Response-GroupsResponse)
            * [MessageResponse](SMSApi-Api-Response-MessageResponse)
            * [PointsResponse](SMSApi-Api-Response-PointsResponse)
            * [RawResponse](SMSApi-Api-Response-RawResponse)
            * [Response](SMSApi-Api-Response-Response)
            * [SenderResponse](SMSApi-Api-Response-SenderResponse)
            * [SendersResponse](SMSApi-Api-Response-SendersResponse)
            * [StatusResponse](SMSApi-Api-Response-StatusResponse)
            * [UserResponse](SMSApi-Api-Response-UserResponse)
            * [UsersResponse](SMSApi-Api-Response-UsersResponse)
        * [SenderFactory](SMSApi-Api-SenderFactory)
        * [SmsFactory](SMSApi-Api-SmsFactory)
        * [UserFactory](SMSApi-Api-UserFactory)
        * [VmsFactory](SMSApi-Api-VmsFactory)
    * [Client](SMSApi-Client)
    * SMSApi\Exception
        * [ActionException](SMSApi-Exception-ActionException)
        * [ClientException](SMSApi-Exception-ClientException)
        * [HostException](SMSApi-Exception-HostException)
        * [ProxyException](SMSApi-Exception-ProxyException)
        * [SmsapiException](SMSApi-Exception-SmsapiException)
    * SMSApi\Proxy
        * SMSApi\Proxy\Http
            * [AbstractHttp](SMSApi-Proxy-Http-AbstractHttp)
            * [Curl](SMSApi-Proxy-Http-Curl)
            * [Native](SMSApi-Proxy-Http-Native)
        * [Proxy](SMSApi-Proxy-Proxy)
        * [Uri](SMSApi-Proxy-Uri)

