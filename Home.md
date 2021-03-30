# Documentation

## `define("DEBUG_REQUESTS",false)`

set to true to echo information regarding sent requests

## `define("IMPORT_FOLDER",".`

points to folder for configuration includes

## `define("RETURN_TYPE_RAW",0)`

integer constant to return albis requests as raw text

## `define("RETURN_TYPE_OBJECT",1)`

integer constant to return albis requests as php object

## `define("RETURN_TYPE_ASSOC",2)`

integer constant to return albis requests as associative array

## `define("RETURN_TYPE_STANDARD",RETURN_TYPE_RAW)`

definition of standard return type for requests.

## `define("DOCUMENT_TYPE_IDENTITY_CARD",1)`

integer constant for the Albis document type "Identity card"

## `define("DOCUMENT_TYPE_ACQUIRED_POSSESSION_FORM",2)`

integer constant for the Albis document type "posession form"

## `define("DOCUMENT_TYPE_SIGNED_CONTRACT",3)`

integer constant for the Albis document type "signed contract"

## `define("DOCUMENT_TYPE_DEBIT_AUTHORIZATION",4)`

integer constant for the Albis document type "debit authorization"

## `define("DOCUMENT_TYPE_MISC",99)`

integer constant for the Albis document type "miscellaneous"

## `class Albis`

Albis Wrapper class

## `private $credentials`

"username" => Albis Username "password" => Albis Password "auth0Username" => Auth0-Username "auth0Password" => Auth0-Password "realm" => user realm (e.g. TestUsers)

## `private $localSessionToken`

stored session token

## `private $localSessionTokenExpires`

expiry date of session token, UNIX-Timestamp in seconds

## `function __construct($credentials = false)`

 * **Parameters:** `[$credentials]` — array with credential information

     "username" => Albis Username

     "password" => Albis Password

     "auth0Username" => Auth0-Username

     "auth0Password" => Auth0-Password

     "realm" => user realm (e.g. TestUsers)

     optional; in case of boolean false or unset, the SDK will try to parse

     the request body for a JSON that includes those fields
 * **Returns:** `Albis` — object

## `function killSessionTokenCache()`

 * **Returns:** `void` — 

## `function getAlbisToken($customCredentials = false, $forceRenew = false)`

one from the Albis endpoint, if $forceRenew is true, no cached token exists, or current time is after the expiry date of cached token

 * **Parameters:**
   * `[$customCredentials]` — array with custom

     credentials (for example see constructor) to use for

     authorization with Albis endpoint. If unset or false, takes

     credentials given in constructor
   * `[$forceRenew]` — renewal of token, ignore cache
 * **Returns:** `string` — with Albis token
 * **Exceptions:** `Exception` — in case of missing credentials or error on

     endpoint's side

## `function logout()`

 * **Returns:** `void` — 

## `function changePassword($albisNewPassword, $auth0NewPassword, $returnType = RETURN_TYPE_STANDARD)`

 * **Parameters:**
   * `$albisNewPassword` — password for albis
   * `$auth0NewPassword` — auth0 passwort
   * `[$returnType]` — return type (RETURN_TYPE_RAW,RETURN_TYPE_OBJECT,RETURN_TYPE_ASSOC)
 * **Returns:** `response` — from Albis in requested return type
 * **Exceptions:** `Exception` — if endpoint declines request or problems in token aquisition

## `function doPing($returnType = RETURN_TYPE_STANDARD)`

 * **Parameters:** `[$returnType]` — return type (RETURN_TYPE_RAW,RETURN_TYPE_OBJECT,RETURN_TYPE_ASSOC)
 * **Returns:** `response` — from Albis in requested return type
 * **Exceptions:** `Exception` — if endpoint declines request or problems in token aquisition

## `function doEcho($data, $returnType = RETURN_TYPE_STANDARD)`

 * **Parameters:**
   * `$data` — to echo back
   * `[$returnType]` — return type (RETURN_TYPE_RAW,RETURN_TYPE_OBJECT,RETURN_TYPE_ASSOC)
 * **Returns:** `response` — from Albis in requested return type
 * **Exceptions:** `Exception` — if endpoint declines request or problems in token aquisition

## `function findApplication($id, $returnType = RETURN_TYPE_STANDARD)`

 * **Parameters:**
   * `$id` — application id
   * `[$returnType]` — return type (RETURN_TYPE_RAW,RETURN_TYPE_OBJECT,RETURN_TYPE_ASSOC)
 * **Returns:** `response` — from Albis in requested return type
 * **Exceptions:** `Exception` — if endpoint declines request or problems in token aquisition

## `function getApplicationStatus($id, $returnType = RETURN_TYPE_STANDARD)`

 * **Parameters:**
   * `$id` — application id
   * `[$returnType]` — return type (RETURN_TYPE_RAW,RETURN_TYPE_OBJECT,RETURN_TYPE_ASSOC)
 * **Returns:** `response` — from Albis in requested return type
 * **Exceptions:** `Exception` — if endpoint declines request or problems in token aquisition

## `function updateApplication($applicationObject, $returnType = RETURN_TYPE_STANDARD)`

 * **Parameters:**
   * `$applicationObject` — or associative array with application values.
   * `{number}` — - application number, which will be updated
   * `{boolean}$applicationObject.contactByEmail` — is contact by email required
   * `{number}` — - contract type
   * `{number}` — - down payment
   * `{string}` — - iban
   * `{Object}` — - lessee data
   * `{string}` — - lessee city
   * `{string}` — - lessee email
   * `{number}` — - lessee legal form
   * `{string}` — - lessee name
   * `{string}` — - lessee phone number
   * `{string}` — - lessee street
   * `{string}` — - lessee zip code
   * `{number}` — - lease term (returned from getRates() method)
   * `{string}` — - name of the object (80 char max)
   * `{number}` — - payment method
   * `{number}` — - product group
   * `{string}` — - lease term (returned from getRates() if conditions matched any promotion)
   * `{string}` — - defines how much commission, retailer wants to receives for each deal. Possible $applicationObject min: 0, max: 5. Default 0
   * `{number}` — - purchase price (object value)
   * `{number}` — - rate (returned from getRates() method)
   * `{string}` — - application reference (helper for shop employees)
   * `[$returnType]` — return type (RETURN_TYPE_RAW,RETURN_TYPE_OBJECT,RETURN_TYPE_ASSOC)

## `function saveApplication($applicationObject, $returnType = RETURN_TYPE_STANDARD)`

 * **Parameters:**
   * `$applicationObject` — or associative array with application values.

     {Object} $applicationObject - An object with application data

     {boolean} $applicationObject.contactByEmail - is contact by email required

     {number} $applicationObject.contractType - contract type

     {number} $applicationObject.downPayment - down payment

     {number} $applicationObject.finalPayment - final payment (returned from getRates() method)

     {string} $applicationObject.iban - iban

     {Object} $applicationObject.lessee - lessee data

     {string} $applicationObject.lessee.city - lessee city

     {string} $applicationObject.lessee.email - lessee email

     {number} $applicationObject.lessee.legalForm - lessee legal form

     {string} $applicationObject.lessee.name - lessee name

     {string} $applicationObject.lessee.phoneNumber - lessee phone number

     {string} $applicationObject.lessee.street - lessee street

     {string} $applicationObject.lessee.zipCode - lessee zip code

     {Object} $applicationObject.lessee.manager - lessee's manager data

     {string} $applicationObject.lessee.manager.birthDate - lessee's manager birth date (format required: "DD.MM.YYYY")

     {string} $applicationObject.lessee.manager.city - lessee's manager city

     {string} $applicationObject.lessee.manager.firstName - lessee's manager first name

     {string} $applicationObject.lessee.manager.lastName - lessee's manager last name

     {string} $applicationObject.lessee.manager.salutation - lessee's manager salutation form

     {string} $applicationObject.lessee.manager.street - lessee's manager street

     {string} $applicationObject.lessee.manager.zipCode - lessee's manager zip code

     {number} $applicationObject.leaseTerm - lease term (returned from getRates() method)

     {string} $applicationObject.object - name of the object (80 char max)

     {number} $applicationObject.paymentMethod - payment method

     {number} $applicationObject.productGroup - product group

     {string} $applicationObject.promotionId - lease term (returned from getRates() if conditions matched any promotion)

     {number} $applicationObject.purchasePrice - purchase price (object value)

     {number} $applicationObject.rate - rate (returned from getRates() method)

     {number} $applicationObject.rateWithInsurance - rate with insurance (returned from getRates() method)

     {string} $applicationObject.reference - application reference (helper for shop employees)

     {Object} $applicationObject.retailer - retailer (supplier) data - a company, which stores the object

     {string} $applicationObject.retailer.city - retailer (supplier) city

     {string} $applicationObject.retailer.email - retailer (supplier) email

     {string} $applicationObject.retailer.name - retailer (supplier) name

     {string} $applicationObject.retailer.street - retailer (supplier) street

     {string} $applicationObject.retailer.telnr - retailer (supplier) phone number

     {string} $applicationObject.retailer.zipCode - retailer (supplier) zip code

     {string} $applicationObject.receiverEndpoint - endpoint address where requests about application/documentation updates should be delivered (optional)

     {Object[]} $applicationObject.receiverFailEmails - array of string emails where info about connection with reveiver endpoint should be delivered (optional)
   * `[$returnType]` — return type (RETURN_TYPE_RAW,RETURN_TYPE_OBJECT,RETURN_TYPE_ASSOC)

## `function getLegalForms($returnType = RETURN_TYPE_STANDARD)`

 * **Parameters:** `[$returnType]` — return type (RETURN_TYPE_RAW,RETURN_TYPE_OBJECT,RETURN_TYPE_ASSOC)
 * **Returns:** `response` — from Albis in requested return type
 * **Exceptions:** `Exception` — if endpoint declines request or problems in token aquisition

## `function getRatesByAssoc($assoc, $returnType = RETURN_TYPE_STANDARD)`

 * **Parameters:**
   * `$assoc` — array containing the following fields

     "contractType" the type-id (integer) of the contract

     "$downPayment" amount of down payment (decimal value)

     "object" the object name (string)

     "paymentMethod" id of payment method

     "productGroup" id of product group

     "purchasePrice" amount of purchase price

     "provision" provision type id
   * `[$returnType]` — return type (RETURN_TYPE_RAW,RETURN_TYPE_OBJECT,RETURN_TYPE_ASSOC)
 * **Returns:** `response` — from Albis in requested return type
 * **Exceptions:** `Exception` — if endpoint declines request or problems in token aquisition

## `function getRates($contractType,$downPayment,$object,$paymentMethod,$productGroup,$purchasePrice,$provision,$returnType = RETURN_TYPE_STANDARD)`

 * **Parameters:**
   * `$contractType` — type-id (integer) of the contract
   * `$downPayment` — of down payment (decimal value)
   * `$object` — object name (string)
   * `$paymentMethod` — of payment method
   * `$productGroup` — of product group
   * `$purchasePrice` — of purchase price
   * `$provision` — type id
   * `[$returnType]` — return type (RETURN_TYPE_RAW,RETURN_TYPE_OBJECT,RETURN_TYPE_ASSOC)
 * **Returns:** `response` — from Albis in requested return type
 * **Exceptions:** `Exception` — if endpoint declines request or problems in token aquisition

## `function getSalutations($returnType = RETURN_TYPE_STANDARD)`

 * **Parameters:** `[$returnType]` — return type (RETURN_TYPE_RAW,RETURN_TYPE_OBJECT,RETURN_TYPE_ASSOC)
 * **Returns:** `response` — from Albis in requested return type
 * **Exceptions:** `Exception` — if endpoint declines request or problems in token aquisition

## `function getProductGroups($returnType = RETURN_TYPE_STANDARD)`

 * **Parameters:** `[$returnType]` — return type (RETURN_TYPE_RAW,RETURN_TYPE_OBJECT,RETURN_TYPE_ASSOC)
 * **Returns:** `response` — from Albis in requested return type
 * **Exceptions:** `Exception` — if endpoint declines request or problems in token aquisition

## `function getDocumentsByAssoc($assoc)`

 * **Parameters:** `$assoc` — array with the following fields:
            "applicationId" => Albis application id

     "purchasePrice" => the requested purchase price

     "iban" => IBAN to be referenced by the document

     "rate" => payment rate
 * **Returns:** `PDF` — as base64 string
 * **Exceptions:** `Exception` — if endpoint declines request or problems in token aquisition

## `function getDocuments($applicationId,$purchasePrice,$iban,$rate)`

 * **Parameters:**
   * `$applicationId` — application id
   * `$purchasePrice` — requested purchase price
   * `$iban` — to be referenced by the document
   * `$rate` — rate
 * **Returns:** `PDF` — as base64 string
 * **Exceptions:** `Exception` — if endpoint declines request or problems in token aquisition

## `function streamDocuments($base64, $close = true)`

 * **Parameters:**
   * `$base64` — string of the file to stream
   * `[$close]` — after streaming
 * **Returns:** `void` — 

## `function uploadDocuments($applicationId,$documentArray,$returnType = RETURN_TYPE_STANDARD)`

 * **Parameters:**
   * `$applicationId` — application id
   * `$documentArray` — of document objects or associative arrays
   * `{number}` — - document type number (possible values: 1 for Identity card, 2 for Acquired possession form, 3 for Signed contract, 4 for Direct debit authorization, 99 for miscellaneous)
   * `{string}` — - file extension (possible values: 'pdf', 'jpg', 'jpeg', 'png')
   * `{string}` — - string created by file encoding using base64
   * `[$returnType]` — return type (RETURN_TYPE_RAW,RETURN_TYPE_OBJECT,RETURN_TYPE_ASSOC)

## `static function getStorage($key)`

php-native session handling is taken in standard

 * **Parameters:** `$key` — key of the key-value-pair
 * **Returns:** `the` — value in storage, null if no such key is set

## `static function setStorage($key,$value)`

php-native session handling is taken in standard

 * **Parameters:**
   * `$key` — key of the key-value-pair
   * `$value` — value to set
 * **Returns:** `void` — 

## `static function killStorage($key)`

php-native session handling is taken in standard

 * **Parameters:** `$key` — key of the key-value-pair
 * **Returns:** `void` — 

## `function formatJsonReturn($json,$returnType)`

an associative array or a php-object

 * **Parameters:**
   * `$json` — json string to be formatted
   * `$returnType` — return type (RETURN_TYPE_RAW,RETURN_TYPE_OBJECT,RETURN_TYPE_ASSOC)

## `static function getRequestBodyJSONArray()`

returns associative array of JSON on success

## `static function createDocumentObjectArray($fileType,$fileExtension,$data)`

 * **Parameters:**
   * `$fileType` — id of document type - either DOCUMENT_TYPE_IDENTITY_CARD,

     DOCUMENT_TYPE_ACQUIRED_POSSESSION_FORM,DOCUMENT_TYPE_SIGNED_CONTRACT,

     DOCUMENT_TYPE_DEBIT_AUTHORIZATION or DOCUMENT_TYPE_MISC
   * `$fileExtension` — File Extension
   * `$data` — file's data, either as byte array or as base64 string
 * **Returns:** `associative` — array

## `static function createDocumentObjectArrayByFile($fileType,$fileExtension,$filename)`

 * **Parameters:**
   * `$fileType` — id of document type - either DOCUMENT_TYPE_IDENTITY_CARD,

     DOCUMENT_TYPE_ACQUIRED_POSSESSION_FORM,DOCUMENT_TYPE_SIGNED_CONTRACT,

     DOCUMENT_TYPE_DEBIT_AUTHORIZATION or DOCUMENT_TYPE_MISC
   * `$fileExtension` — File Extension
   * `$filename` — of a file on the php server to be included in the array as a base64 encoded string
 * **Returns:** `associative` — array
 * **Exceptions:** `Exception` — if file not found or unreadable

## `static function error($text,$severity,$throw)`

override / change this for custom exception logging

 * **Parameters:**
   * `$text` — error text
   * `$severity` — on a scale from 1-4 debug,log,warning,error
   * `$throw` — true, throws an exception
 * **Exceptions:** `Exception` — if $throw is true

## `static function getEndpoint($call)`

tests identity and validity of endpoint beforehand

 * **Parameters:** `call` — API-Call to attach
 * **Returns:** `string` — of complete endpoint
 * **Exceptions:** `Exception` — if version is not "staging" nor a numeric value identical to the SDK version

## `static function checkVersion($version)`

 * **Returns:** `void` — 
 * **Exceptions:** `Exception` — if version is not "staging" nor a numeric value identical to the SDK version

## `static function sendPost($call,$contentToSend,$authToken = false,$isJson = true, $method="POST")`

 * **Parameters:**
   * `$call` — api call
   * `$contentToSend` — to sent in either the body or as GET-call in URI (depending on method=
   * `[$authToken]` — authentication token to attach
   * `[$isJson]` — to true if $contentToSend is an object or associative array to be sent as JSON-String
   * `[$method]` — to use (POST, GET, PUT,...)
 * **Returns:** `response` — body as string
 * **Exceptions:** `exception` — in case of problem in sending or receiving (return code != 200).

     if setting $USE_CURL is set to true, exception will contain a JSON with Error-Information from Albis