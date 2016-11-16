This page contains some technical details about the ÆTERNAM "Passenger Name Record" (PNR) demo.

## Components

The following components are involved and can be run on localhost to execute the demo:

 * **Maria**, a train passenger: https://github.com/projectdanube/aeternam-xdi-maria
 * **Webshop**: https://github.com/projectdanube/aeternam-xdi-webshop
 * **ÖBB**, a railway operator: https://github.com/projectdanube/aeternam-xdi-oebb
 * **Deutsche Bahn**, a railway operator: https://github.com/projectdanube/aeternam-xdi-db
 * **SNCF**, a railway operator: https://github.com/projectdanube/aeternam-xdi-sncf

## Identifiers

The following identifiers are used:

 * `=maria / =!:did:sov:21tDAKCERh95uGgKbJNHYp`
 * `+webshop / +!:did:sov:1yvXbmgPoUm4dl66D7KhyD`
 * `+oebb / +!:did:sov:QQiFNVtQCCEFqHagFOd04Q`
 * `+db / +!:did:sov:VpumqBbcVi86RvpEo8lvOn`
 * `+sncf / +!:did:sov:XuRwkbUmj1x6y3Pf3YX26K`

## Identifier discovery

For the purpose of the demo, identifers are registered in a centralized cloud service at https://registry.xdi2.org/. This will be replaced by distributed ledger technology (DLT).

See also "DID Specification Working Draft 05":

https://docs.google.com/document/d/1Z-9jX4PEWtyRFD5fEyyzEnWK_0ir0no1JJLuRu8O9Gs/

The "XDI Discoverer" tool can be used to look up identifiers:

https://server.xdi2.org/XDIDiscoverer

## Maria's personal data

Maria's personal cloud is pre-configured to contain the following data:

	=!:did:sov:21tDAKCERh95uGgKbJNHYp$card<#first><#name>/&/"Maria"
	=!:did:sov:21tDAKCERh95uGgKbJNHYp$card<#last><#name>/&/"Fischer"
	=!:did:sov:21tDAKCERh95uGgKbJNHYp$card#address<#street>/&/"Hauptstrasse 18"
	=!:did:sov:21tDAKCERh95uGgKbJNHYp$card#address<#locality>/&/"Frankfurt"
	=!:did:sov:21tDAKCERh95uGgKbJNHYp$card#address<#country>/&/"Deutschland"

The above data is express in the **XDI DISPLAY** format. The "XDI Converter" tool can be used to convert to the JSON-based **JXD** format:

https://server.xdi2.org/XDIConverter

	[
	  {
	    "@xdi": {
	        "firstname": "<#first><#name>",
	        "lastname": "<#last><#name>",
	        "address": { "@id": "#address", "@type": "@id" },
	        "street": "<#street>",
	        "locality": "<#locality>",
	        "country": "<#country>"
	    },
	    "@id": "=!:did:sov:21tDAKCERh95uGgKbJNHYp$card",
	    "firstname": "Maria",
	    "lastname": "Fischer",
	    "address": {
	      "street": "Hauptstrasse 18",
	      "locality": "Frankfurt",
	      "country": "Deutschland"
	    }
	  }
	]

## Train ticket

The train ticket is expressed in **JXD** format as follows:

	[
	  {
	    "@xdi": {
	        "departure": { "@id": "#departure", "@type": "@id" },
	        "destination": { "@id": "#destination", "@type": "@id" },
	        "city": "<#city>",
	        "t": "<$t>",
	        "carrier": { "@id": "#carrier", "@type": "@id" },
	        "passenger": { "@id": "#passenger", "@type": "@id" }
	      }
	    ],
	    "@id": "*!:uuid:972ae814-0120-4361-81dc-473f9e8f7536",
	    "departure": {
	      "city": "Vienna"
	    },
	    "destination": {
	      "city": "Paris"
	    },
	    "t": "Tue Oct 18 11:26:27 CEST 2016",
	    "passenger": [
	      "=!:did:sov:21tDAKCERh95uGgKbJNHYp"
	    ],
	    "carrier": [
	      "+!:did:sov:QQiFNVtQCCEFqHagFOd04Q",
	      "+!:did:sov:VpumqBbcVi86RvpEo8lvOn",
	      "+!:did:sov:XuRwkbUmj1x6y3Pf3YX26K"
	    ]
	  }
	]

Some explanations:

 * __*!:uuid:972ae814-0120-4361-81dc-473f9e8f7536__ is an identifier for the train ticket.

## Request for personal data

The webshop requests Maria's name and address using the following XDI message in **JXD** format:

	[
	  {
	    "@id": "+!:did:sov:1yvXbmgPoUm4dl66D7KhyD[$msg]@~0",
	    "do": {
	      "get": [
	        "{$to}$card#address"
	      ]
	    },
	    "contract": [
	      "({$to}/$get)$contract"
	    ],
	    "to": [
	      "{($to)}"
	    ]
	  }
	]

Some explanations:

 * **+!:did:sov:1yvXbmgPoUm4dl66D7KhyD** is the Webshop, i.e. the sender of the request.
 * **{$to}$card#address** is the personal data that is being request, it is an "address" on a "card". These are common structures in XDI graphs.
 * The **contract** is a reference to the link contract for sending this request for personal data. It is a standard link contract that requires Maria to manually approve the request.
 * The **to** is the target of the request to store the ticket. This uses a variable, since Maria's identifier is not known at the time this request is created.

## Request for storing ticket

The webshop stores the ticket in Maria's personal cloud using the following XDI message in **JXD** format:

	[
	  {
	    "@xdi": [
	      "$jxd$xdi",
	      "$jxd$xdi$msg",
	      "$jxd$xdi$contract",
	      {
	        "departure": { "@id": "#departure", "@type": "@id" },
	        "destination": { "@id": "#destination", "@type": "@id" },
	        "city": "<#city>",
	        "t": "<$t>",
	        "carrier": { "@id": "#carrier", "@type": "@id" },
	        "passenger": { "@id": "#passenger", "@type": "@id" },
	        "ispush": { "@id": "$is$push", "@type": "@id" },
	        ":uuid:972ae814-0120-4361-81dc-473f9e8f7536": {
	          "@id": "*!:uuid:972ae814-0120-4361-81dc-473f9e8f7536",
	          "@type": "@id"
	        }
	      }
	    ],
	    "@id": "+!:did:sov:1yvXbmgPoUm4dl66D7KhyD[$msg]@~0",
	    "do": {
	      "set-graph": {
	        "@type": "@graph",
	        ":uuid:972ae814-0120-4361-81dc-473f9e8f7536": {
	          "departure": {
	            "city": "Vienna"
	          },
	          "destination": {
	            "city": "Paris"
	          },
	          "t": "Tue Oct 18 11:26:27 CEST 2016",
	          "passenger": [
	            "=!:did:sov:21tDAKCERh95uGgKbJNHYp"
	          ],
	          "carrier": [
	            "+!:did:sov:QQiFNVtQCCEFqHagFOd04Q",
	            "+!:did:sov:VpumqBbcVi86RvpEo8lvOn",
	            "+!:did:sov:XuRwkbUmj1x6y3Pf3YX26K"
	          ],
	          "ispush": [
	            "(+!:did:sov:4azGhZKdwv6rrUwF98lk3b/+!:did:sov:4azGhZKdwv6rrUwF98lk3b)$push$contract"
	          ]
	        }
	      }
	    },
	    "contract": [
	      "({$to}/$set)$contract"
	    ],
	    "to": [
	      "{($to)}"
	    ]
	  }
	]

Some explanations:

 * **+!:did:sov:1yvXbmgPoUm4dl66D7KhyD** is the Webshop, i.e. the sender of the request.
 * __*!:uuid:972ae814-0120-4361-81dc-473f9e8f7536__ is an identifier for the train ticket.
 * The **ispush** entry is a reference to a link contract that pushes updates to all parties when the ticket is updated. See next section for that link contract.
 * The **contract** is a reference to the link contract for sending this request to store the ticket. It is a standard link contract that requires Maria to manually approve the request.
 * The **to** is the target of the request to store the ticket. This uses a variable, since Maria's identifier is not known at the time this request is created.
