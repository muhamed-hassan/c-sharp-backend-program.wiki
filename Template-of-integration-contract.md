![500239328-64bc15c5-cbcb-47a7-84ce-60ca1455b5c5](https://github.com/user-attachments/assets/2cace5d3-884e-47ec-9b5e-632af5f5e051)

***

# Can be applied when designing: 

* RESTful web service(s) (providers)
  - Implemented as a set of RESTful endpoints

* RESTful web service(s) (consumers)
  - Implemented as a set of RESTful clients

***

- **Controller / Client:** `ControllerName / ClientName`
- **[HttpMethod](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_methods)** Endpoint-URI
- **[Request:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Request_syntax)**
  - [Query string](https://en.wikipedia.org/wiki/Query_string) if any: `key_1=value_1& .. & key_N=value_N`
    - key_1 => data type
    - ..
    - key_N => data type
  - [Body](https://en.wikipedia.org/wiki/HTTP#Body) as a [JSON](https://en.wikipedia.org/wiki/JSON) if any: `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}`
    - Validation requirements per field if any: as a list
  - [Headers](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields): as a list
  - [Media type](https://en.wikipedia.org/wiki/Media_type)
- **[Response:](https://en.wikipedia.org/wiki/Hypertext_Transfer_Protocol#Response_syntax)**
  - [Body](https://en.wikipedia.org/wiki/HTTP#Body) as a [JSON](https://en.wikipedia.org/wiki/JSON) if any: `{fieldName_1: fieldDataType_1, .., fieldName_N: fieldDataType_N}`
  - [HttpStatus:](https://en.wikipedia.org/wiki/HTTP#Status_code) [`Hint`](https://en.wikipedia.org/wiki/List_of_HTTP_status_codes) 
- **Data storage READ / WRITE[[TX](https://en.wikipedia.org/wiki/Database_transaction)]**
  - Details about required operations over the data storage
    - READ => No need to use DB transactions 
    - WRITE => You have to use a DB transaction.

***

Nice to check [this](https://en.wikipedia.org/wiki/Data_type) regarding data types.