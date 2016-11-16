This page contains more details about the ÆTERNAM "Passenger Name Record" (PNR) demo.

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

## Ticket

The train ticket is expressed in XDI as follows:

