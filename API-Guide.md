This Guide assumes you have a preferred Blockstack Node-Red Server up and running. Or perhaps are attempting to sync up with a Blockstack server running equivalent api end points (refer to cryptocracy/flows repo for more details on how to setup a preferred node).

***

The host/ip, the port and a secret are specified in the Account Settings in order to facilitate your api interface with the blockchain.

### JWT 
API calls currently are using JWT HS256 for encoding/decoding

***

### Settings Example
So lets assume the app is configured to use host/ip: `api.cryptocracy.io` the port: `1880` and a secret of: `123abc` 

***

### Get Account Deposit Address
**end point:**
 
    /get/deposit?jwt=ENCODEDHEADER.ENCODEDPAYLOAD.SIGNATURE

**example header**

	{
	  "alg": "HS256",
	  "typ": "JWT"
	}

**example payload**

	{
	  "method": "get",
	  "request": "deposit",
	  "admin": true
	}

**example signature**

	HMACSHA256(
	  base64UrlEncode(header) + "." +
	  base64UrlEncode(payload),
	  123abc)

**example api call:**

    http://api.cryptocracy.io:1880/get/deposit?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJtZXRob2QiOiJnZXQiLCJyZXF1ZXN0IjoiZGVwb3NpdCIsImFkbWluIjp0cnVlfQ.x6-OCCjZDcTAz2WOCyC5p0CmUiasvachQ2m32Svqg5A

**example successful response:** 

	{  
	   "address":"14R9L5eCYsjESojSEWsy3okAHcHdzAHRuZ",
	   "message":"Send bitcoins to the address specified."
	}

**example failure response:**

    {"request":"error in request"}

***

### Get Deposit Address Balance
**end point:**
 
    /get/balance?jwt=ENCODEDHEADER.ENCODEDPAYLOAD.SIGNATURE

**example header**

	{
	  "alg": "HS256",
	  "typ": "JWT"
	}

**example payload**

	{
	  "method": "get",
	  "request": "balance",
	  "admin": true
	}

**example signature**

	HMACSHA256(
	  base64UrlEncode(header) + "." +
	  base64UrlEncode(payload),
	  123abc)

**example api call:**

    http://api.cryptocracy.io:1880/get/balance?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJtZXRob2QiOiJnZXQiLCJyZXF1ZXN0IjoiYmFsYW5jZSIsImFkbWluIjp0cnVlfQ.Y0dXYQS4EiKBS-bez6uYB7PHtfz3MLnpDf1NoKHpWmo

**example successful response:** 

	{  
	   "addresses":[  
		  {  
			 "address":"14R9L5eCYsjESojSEWsy3okAHcHdzAHRuZ",
			 "bitcoin":0.00772523,
			 "satoshis":772523
		  }
	   ],
	   "total_balance":{  
		  "bitcoin":0.00772523,
		  "satoshis":772523
	   }
	}

**example failure response:**

    {"request":"error in request"}