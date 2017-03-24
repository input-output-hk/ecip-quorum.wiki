_Version 1_

## Rationale ##

There are already existing procedures for submiting improvement proposals. However, none of them meets standards required by an ETC community:
* Joining and participation in the process should be easy for everyone. Eg. we shouldn't require from the participants to know what a pull request is.
* Everyone having non zero amount of ETC on her account should be able to vote.
* Voting should be anonymous.
* The process should minimize the risk of chain split if a propsal gets approved but deployed only by part of miners.

## Other processes and why we can't use them ##

### [JEP: JDK Enhancement-Proposal Process](http://cr.openjdk.java.net/~mr/jep/jep-2.0-02.html) ###

This is a mature process used by a Java community to work on proposals for enhancements to the JDK.

Flaws:

* Closed set of voters - only *Committers to the Project* can vote.
* Proposal can be moved between states only by certain non-anonymous actors: *Owner*, *OpenJDK Lead*, *Project Lead*.

### [EIP](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1.md) and [ECIP](https://github.com/ethereumproject/ECIPs/blob/master/README.md) ###

They seem to work as expected. However, they are not guaranteed to work when the community grows as there is no clearly defined procedure of approving the PR.

Flaws:

* Very vague definition of who can do what during the process: *volunteer ETC developers*, *community*
* Voting procedure is not well defined.

### [BIP: Bitcoin Improvement Proposal](https://github.com/bitcoin/bips/blob/master/bip-0002.mediawiki) ###

This process is almost identical to EIP/ECIP (actually large parts of the description were copied to [EIP](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1.md) and [ECIP](https://github.com/ethereumproject/ECIPs/blob/master/README.md)).

Flaws:
* This process clearly stopped working. As of 24/03/2017 we have two competing _main_ chains: BTC and BTU
