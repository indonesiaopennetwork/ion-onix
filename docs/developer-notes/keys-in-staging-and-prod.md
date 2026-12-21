## Introduction

Subscriber records (called keys in devlabs) are created differently in the staging and production network. This small note gives details on the differences.

## Context

ION uses the [Beckn protocol](https://github.com/beckn/protocol-specifications-v2) in its transaction and transport layer. Beckn uses two records to faciliate authentication during communication.
1. Beckn Subscriber Record: This record contains the details about the Network Paricitpant including an Id(SubscriberId), Url(SubscriberUrl) and publicKey of the Subscriber. This record is controlled by the NP and whenever his publicKey needs to be rotated, he updates it here.
2. Beckn Subscriber Reference Record: This record contains a pointer to the Subscriber record above. The Network Facilitating Organization will own the registry that contains this record. Every network will have its own registry. 

Authentication details are in [this document](https://github.com/beckn/protocol-specifications-v2/blob/main/docs/Authentication_and_Trust.md). However the gist is that whenever a NP receives a message from another NP, it checks if the sender is part of a network it trusts and then with the public key of the sender, verifies the signature that is present in the packt it received. 

In version 2 of Beckn (current version as of writing this document), both the records are created in public registries created on DeDi(https://dedi.global/). Dedi has a concept of a namespace(simplest equivalence is domain of the NP), registry (a collection of records of same type) and records (Subscriber and reference records as above). All public records will have to be verified (i.e. the NP has to prove he owns the namespace - usually by publishing or proving DNS record ownership).

## Subscriber records in staging vs production.

When ION development started (March 2026), the only way a NP could publish a public Subscriber Record was to verify his domain. This was true for also the staging registry. We felt that this was an unnecessary friction for someone who is just beginning to try and understand network and is still in early development of the app. So for staging registry, it was decided that the Beckn Subscriber Record will be created in the namespace belonging to ion.id. The NP can manage it by logging into devlabs. By the time the NP goes to produciton, he is required to verify.

Subsequently in September of 2026, DeDi introduced the concept of self published registry. This involved creating a `dedi.index.json` file in the `.well-known` folder of the domain. Any number of registries could be publised by the NP and listed in `dedi.index.json`. This method automatically proved ownership of the domain (erstwhile verify) as well as allow the NP to publish and manage globally discoverable records, just by publishing to his own file system. The ability to publish through API/website still remained. After this change was introduced, ION is recommending its NPs to use this process for production subscriber records, while staging subscriber records are still created by ION on NP's behalf. The management of the Subscriber Reference records by ION (in its capacity as Network Facilitating Organization) remains identical to previous. 

The following table differentiates the records in the two environments. 


| Detail	                               | ION Staging Network	            | ION Production Network                               |
|----------------------------------------|----------------------------------|------------------------------------------------------|
| Beckn Subscriber Record - creation	   | Created using devlabs	          | Self published by the NP                             |
| Beckn Subscriber Record - namespace	   | Created in the ion.id namespace	| Created in the NP namespace                          |
| Beckn Subscriber Record - subscriberId | Should end in ion.id	            | Usually will end in NP namespace domain              |
| Beckn Reference Record - NetworkId	   | ion.id/staging	                  | ion.id/prod                                          |
| Beckn Reference Record - registration	 | Registered by devlabs	          | Registered by devlabs after approval/Manual by admin |


## Conclusion

Due to history and to reduce friction for new developers, the publishing of Subscriber records differs by a bit between Staging and Prod network. This note describes the same.