The following link contract pushes ticket updates to all subscribing parties, and at the same time the link contract also authorizes incoming updates from publishing parties.

	[
	  {
	    "@xdi": [
	      "$jxd$xdi",
	      "$jxd$xdi$msg",
	      "$jxd$xdi$contract",
	      {
	        "pushcontract": { "@id": "$push$contract", "@type": "@id" },
	        "push": { "@id": "$push", "@type": "@id" }
	      }
	    ],
	    "@id": "+!:did:sov:4azGhZKdwv6rrUwF98lk3b",
	    "+!:did:sov:4azGhZKdwv6rrUwF98lk3b": {
	      "@type": "@graph",
	      "pushcontract": {
	        "do": {
	          "push": [
	            "*!:uuid:972ae814-0120-4361-81dc-473f9e8f7536"
	          ]
	        },
	        "to": [
	          "(+!:did:sov:1yvXbmgPoUm4dl66D7KhyD)",
	          "(+!:did:sov:QQiFNVtQCCEFqHagFOd04Q)",
	          "(+!:did:sov:VpumqBbcVi86RvpEo8lvOn)",
	          "(+!:did:sov:XuRwkbUmj1x6y3Pf3YX26K)",
	          "(=!:did:sov:21tDAKCERh95uGgKbJNHYp)"
	        ]
	      }
	    }
	  }
	]

In the demo, this link contract is pre-configured for all parties in **./src/main/webapp/WEB-INF/applicationContext.xml**.

Some explanations:

 * __*!:uuid:972ae814-0120-4361-81dc-473f9e8f7536__ is an identifier for the train ticket.
