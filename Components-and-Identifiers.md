## Components

The following components are involved and can be run on localhost to execute the demo:

 * **Maria**, a train passenger: https://github.com/projectdanube/aeternam-xdi-maria
 * **Webshop**: https://github.com/projectdanube/aeternam-xdi-webshop
 * **ÖBB**, a railway operator: https://github.com/projectdanube/aeternam-xdi-oebb
 * **Deutsche Bahn**, a railway operator: https://github.com/projectdanube/aeternam-xdi-db
 * **SNCF**, a railway operator: https://github.com/projectdanube/aeternam-xdi-sncf

These components store their local XDI data in a file called **graph.xdi**. This can be deleted manually to reset the demo.

Also, the components expose an XDI web-based status page at path **/xdi/**.

The following components are not specific to the demo, but also required to run on localhost:

 * **XDI2 Connect Service** to discover personal clouds: http://github.com/projectdanube/xdi2-connect-service/
 * **XDI2 Auth Service** to process web-based requests to Maria'
s personal cloud: http://github.com/projectdanube/xdi2-connect-auth-service/

## Identifiers

The following Decentralized Identifiers (DIDs) are used:

 * `=maria / =!:did:sov:21tDAKCERh95uGgKbJNHYp`
 * `+webshop / +!:did:sov:1yvXbmgPoUm4dl66D7KhyD`
 * `+oebb / +!:did:sov:QQiFNVtQCCEFqHagFOd04Q`
 * `+db / +!:did:sov:VpumqBbcVi86RvpEo8lvOn`
 * `+sncf / +!:did:sov:XuRwkbUmj1x6y3Pf3YX26K`

## Identifier discovery

For the purpose of this demo, identifiers are registered in a centralized cloud service at https://registry.xdi2.org/. This will be replaced by distributed ledger technology (DLT).

See also "DID Specification Implementer's Draft 01":

https://docs.google.com/document/d/1Z-9jX4PEWtyRFD5fEyyzEnWK_0ir0no1JJLuRu8O9Gs/

The "XDI Discoverer" tool can be used to look up identifiers:

https://server.xdi2.org/XDIDiscoverer