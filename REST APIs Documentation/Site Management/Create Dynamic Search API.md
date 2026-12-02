# Create Dynamic Search API Design
 
## ***PUT*** /V1/CMDB/Sites/Leaf/DynamicSearch
Call this API to set the dynamic search criteria of a leaf site in NetBrain Domain Management - Site Manager. Devices that match the criteria are added to the site when the site is rebuilt.

**Note that this API must be called inside a site transaction, and the site must be rebuilt for the criteria to take effect. See [Note 1](#note-1-create-a-leaf-site-with-dynamic-search-criteria) for the full call sequence.
Refer to [Golden Use Case Templates - Site Management by Calling APIs](https://github.com/NetBrainAPI/NetBrain-REST-API-R12/blob/main/Golden%20Use%20Case%20Templates/Sites%20Management%20by%20Calling%20APIs.md) for more information.

## Detail Information
 
> **Title** : Create Dynamic Search API<br>
 
> **Version** : 01/12/2026
 
> **API Server URL** : http(s)://IP address of NetBrain Web API Server/ServicesAPI/API/V1/CMDB/Sites/Leaf/DynamicSearch
 
> **Authentication** :
 
|**Type**|**In**|**Name**|
|------|------|------|
|<img width=100/>|<img width=100/>|<img width=500/>|
|Bearer Authentication| Headers | Authentication token |

## Request body(****required***)
 
|**Name**|**Type**|**Description**|
|------|------|------|
|<img width=100/>|<img width=100/>|<img width=500/>|
| siteId^ | string | The unique ID of the leaf site. Get it from the Get Site Info API. |
| sitePath^ | string | Full path name of the leaf site. e.g. 'My Network/Site1/Boston'. |
| filter* | object | The dynamic search criteria, as a JSON object (not a string). It holds the parameters selected in Site Manager, such as Device Property, Interface Property, Module Property, Config File, and Front Server, and their respective parameters. Setting the criteria replaces any criteria the site already has. |
| filter.expression | string | Logical expression that combines the conditions, which are labelled A, B, C, ... in the order of `filter.conditions`. e.g. A and B and C |
| filter.conditions | array | |
| filter.conditions.schema | string | Schema name  |
| filter.conditions.operator | integer |<table>  <thead>  <tr>  <th>Operator</th>  <th>Operator int value</th>  <th>Schema Type</th>  <th>Schema</th>  </tr>  </thead>  <tbody>  <tr>  <td>Matches any</td>  <td>0</td>  <td rowspan="2">Select</td>  <td rowspan="2">mainType<br>subType</td>  </tr>  <tr>  <td>Does not match any</td>  <td>1</td>  </tr>  <tr>  <td>Contains</td>  <td>4</td>  <td rowspan="4">String</td><td rowspan="4">  </tr>  <tr>  <td>Does not match</td><td>5</td></tr><tr><td>Matches</td><td>0</td>  </tr>  <tr>  <td>Does not contain</td>  <td>1</td></tr>    <tr>  <td>Matches</td>  <td>0</td>   <td rowspan="2">IP or Int</td><td rowspan="2"><br>iploc<br>mgmtip<br>ips<br>ipv6<br>proxyserver<br>externalservers.externalserverid</td></tr><tr><td>Does not match any</td>  <td>1</td></tr><tr><td>is</td><td>0</td><td>Bool</td><td></td></tr></tbody>  </table>|
| filter.conditions.expression | string | |
| filter.conditions.fieldType | integer | Optional. String = 0, Double = 1, Boolean = 2. |

>**Note :** ^ required if the other parameter is null.


> ***Example***
 
 
```python
{
    "sitePath": "My Network/Unnamed-site1",
    "filter": {
        "expression": "A and (b and C)",
        "conditions": [
            {
                "schema": "subType",
                "operator": 0,
                "expression": "rootType"
            },
            {
                "schema": "intfs.speed",
                "operator": 4,
                "expression": "1"
            },
            {
                "expression": "False",
                "operator": 0,
                "schema": "hasEIGRPConfig",
                "fieldType": 2
            }
        ]
    }
}
```
 
## Parameters(****required***)
 
>No parameters required.
 
## Headers
 
> **Data Format Headers**
 
|**Name**|**Type**|**Description**|
|------|------|------|
|<img width=100/>|<img width=100/>|<img width=500/>|
| Content-Type | string  | support "application/json" |
| Accept | string  | support "application/json" |
 
> **Authorization Headers**
 
|**Name**|**Type**|**Description**|
|------|------|------|
|<img width=100/>|<img width=100/>|<img width=500/>|
| token | string  | Authentication token, get from login API. |
 
## Response
 
|**Name**|**Type**|**Description**|
|------|------|------|
|<img width=100/>|<img width=100/>|<img width=500/>|
| statusCode | integer | The returned status code of executing the API. |
| statusDescription | string | The explanation of the status code. |
 
> ***Example***
 
 
```python
{
    'statusCode': 790200,
    'statusDescription': 'Success.'
}
```
 
# Full Example:
 
 
```python
# import python modules
import requests
import time
import urllib3
import pprint
import json
urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)
 
# Set the request inputs
# A site transaction must already be open (see Note 1).
token = '684c4e42-833a-428d-a5c9-3f047f3d3a67'
nb_url = "http://192.168.31.191"
full_url = nb_url + "/ServicesAPI/API/V1/CMDB/Sites/Leaf/DynamicSearch"
headers = {'Content-Type': 'application/json', 'Accept': 'application/json'}
headers["Token"] = token
 
sitePath = "My Network/Unnamed-site1"
filter = {
    "expression": "A and (b and C)",
    "conditions": [
        {
            "schema": "subType",
            "operator": 0,
            "expression": "rootType"
        },
        {
            "schema": "intfs.speed",
            "operator": 4,
            "expression": "1"
        },
        {
            "expression": "False",
            "operator": 0,
            "schema": "hasEIGRPConfig",
            "fieldType": 2
        }
    ]
}

body = {
    "sitePath": sitePath,
    "filter" : filter
}
 
try:
    response = requests.put(full_url, json.dumps(body), headers=headers, verify=False)
    print(response)
    if response.status_code == 200:
        result = response.json()
        print (result)
    else:
        print ("Failed to create dynamic search - " + str(response.text))

except Exception as e:
    print (str(e)) 

```
 
    <Response [200]>
    {'statusCode': 790200, 'statusDescription': 'Success.'}
     
 
# cURL Code from Postman:
 
 
```python
curl -X PUT \
  http://192.168.31.191/ServicesAPI/API/V1/CMDB/Sites/Leaf/DynamicSearch \
  -H "Content-Type: application/json" \
  -H 'token: db4363c3-2f5f-47da-bfc8-2d14b6992558' \
  -d '{
    "sitePath": "My Network/Unnamed-site1",
    "filter" : {
        "expression": "A and (b and C)",
        "conditions": [
            {
                "schema": "subType",
                "operator": 0,
                "expression": "rootType"
            },
            {
                "schema": "intfs.speed",
                "operator": 4,
                "expression": "1"
            },
            {
                "expression": "False",
                "operator": 0,
                "schema": "hasEIGRPConfig",
                "fieldType": 2
            }
        ]
    }
}'
```

# Error Examples and Note:

## Error Example 1: Neither `siteId` nor `sitePath`
```python
Input 1:
    
        body = {
            "filter": filter    # siteId or sitePath is required
        }
          
Response 1:
    
    Failed to create dynamic search - {"statusCode":791000,"statusDescription":"Null parameter: the parameter 'siteId and sitePath' cannot be null."}
```
```python
Input 2:
    
        body = {
            "sitesId": "538f420c-f20c-4edc-9494-a16bf1f605a0",    # misspelled; the parameter is siteId
            "filter": filter
        }
          
Response 2:
    
    Failed to create dynamic search - {"statusCode":791000,"statusDescription":"Null parameter: the parameter 'siteId and sitePath' cannot be null."}
```

## Error Example 2: `sitePath` is not a leaf site
```python
Input 1:
    
        sitePath = "My Network/Site-Not-Exist"    # there is no such site
          
Response 1:
    
    Failed to create dynamic search - {"statusCode":791006,"statusDescription":"site with path My Network/Site-Not-Exist does not exist."}
```
```python
Input 2:
    
        sitePath = "My Network/NA"    # a container (parent) site; dynamic search applies to leaf sites only
          
Response 2:
    
    Failed to create dynamic search - {"statusCode":791006,"statusDescription":"site with path My Network/NA does not exist."}
```

## Error Example 3: Built-in root site
```python
Input:
    
        sitePath = "My Network"    # the built-in root site cannot be modified
          
Response:
    
    Failed to create dynamic search - {"statusCode":792111,"statusDescription":"The built-in node My Network cannot be modified."}
```

## Error Example 4: No open site transaction
```python
Input:
    
        # called without POST /V1/CMDB/Sites/Transactions first
        sitePath = "My Network/Unnamed-site1"
          
Response:
    
    Failed to create dynamic search - {"statusCode":792100,"statusDescription":"No transaction for site modification opertaion"}
```

## Error Example 5: `filter` sent as a string
```python
Input:
    
        body = {
            "sitePath": sitePath,
            "filter": json.dumps(filter)    # filter must be a JSON object, not a string
        }
          
Response:
    
    Failed to create dynamic search - {"statusCode":791009,"statusDescription":"Invalid value for parameter 'filter'."}
```

## Note 1: Create a leaf site with dynamic search criteria
Site changes must be made inside a site transaction, and the new criteria only populate the site when the site is rebuilt. To create a leaf site and set its dynamic search criteria entirely through the API, call:

1. [Create A Site Transaction API](https://github.com/NetBrainAPI/NetBrain-REST-API-R12/blob/main/REST%20APIs%20Documentation/Site%20Management/Create%20A%20Site%20Transaction%20API.md): `POST /V1/CMDB/Sites/Transactions`
2. [Create A Leaf Site API](https://github.com/NetBrainAPI/NetBrain-REST-API-R12/blob/main/REST%20APIs%20Documentation/Site%20Management/Create%20A%20Leaf%20Site%20API.md): `POST /V1/CMDB/Sites/Leaf`
3. Create Dynamic Search API (this API): `PUT /V1/CMDB/Sites/Leaf/DynamicSearch`
4. [Commit Site Transaction API](https://github.com/NetBrainAPI/NetBrain-REST-API-R12/blob/main/REST%20APIs%20Documentation/Site%20Management/Commit%20Site%20Transaction%20API.md): `PUT /V1/CMDB/Sites/Transactions` with `{"rebuildSite": true}`, so that the site is rebuilt and the matching devices are added.
5. [Remove Site Transaction API](https://github.com/NetBrainAPI/NetBrain-REST-API-R12/blob/main/REST%20APIs%20Documentation/Site%20Management/Remove%20Site%20Transaction%20API.md): `DELETE /V1/CMDB/Sites/Transactions`, to release the site lock.

A transaction is dropped if no site operation or [heartbeat](https://github.com/NetBrainAPI/NetBrain-REST-API-R12/blob/main/REST%20APIs%20Documentation/Site%20Management/Site%20Transaction%20Heartbeat%20API.md) reaches the server within 30 seconds. Use the [Get Site Devices API](https://github.com/NetBrainAPI/NetBrain-REST-API-R12/blob/main/REST%20APIs%20Documentation/Site%20Management/Get%20Site%20Devices%20API.md) to check which devices the criteria added.
