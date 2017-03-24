_Version 1_

## Rationale ##

There are already existing procedures for submiting improvement proposals. However, none of them meet standards required by an ETC community:
* Joining and participation in the process should be easy for everyone. Eg. we shouldn't require from the participants to know what a pull request is.
* Everyone having non-zero amount of ETC on her account should be able to vote.
* Voting should be anonymous.
* The process should be fully decentralized
* The process should minimize the risk of chain split in situation when a proposal gets approved but deployed only by part of miners.

## Other processes and why we can't use them ##

### [JEP: JDK Enhancement-Proposal Process](http://cr.openjdk.java.net/~mr/jep/jep-2.0-02.html) ###

This is a mature process used by a Java community to work on proposals for enhancements to the JDK.

Flaws:

* Closed set of voters - only *Committers to the Project* can vote.
* Proposal can be moved between states only by certain non-anonymous actors: *Owner*, *OpenJDK Lead*, *Project Lead*.

### [EIP](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1.md) and [ECIP](https://github.com/ethereumproject/ECIPs/blob/master/README.md) ###

They seem to work as expected. However, they are not guaranteed to work when the community grows as there is no clearly defined procedure of accepting the PR by the comunity

Flaws:

* Very vague definition of who can do what during the process: *volunteer ETC developers*, *community*
* Voting procedure is not well defined.

### [BIP: Bitcoin Improvement Proposal](https://github.com/bitcoin/bips/blob/master/bip-0002.mediawiki) ###

This process is almost identical to EIP/ECIP (actually large parts of the description were copied to [EIP](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1.md) and [ECIP](https://github.com/ethereumproject/ECIPs/blob/master/README.md)).

Flaws:
* This process clearly stopped working. As of 24/03/2017 we have two competing _main_ chains: BTC and BTU

## How New-ECIP works ##

### TL;DR ###

- *Idea*. Creator of the proposal writes it down somewhere (eg. PR on GH) and starts a discussion about it on public communication channels.
- *Discussion* When proposal seems to be accepted by a rough majority of involved participants the creator saves proposal on the blockchain and initiates voting procedure.
- *Voting with money*. It's basically carbonvote but all ballots are secret. Participants don't know which addresses take part in the poll.
- *Voting with hashing power*. (_optional_) Miners vote with their beneficiary addresses. After N blocks we'll be able to calculate how big percentage of the hashing power of whole network is in favor of the proposal. This poll should probably be secret as well.
- *Implementation* When the proposal was accepted in both polls the creator is free to start working on it.

----------------

To consider:

* Should we store proposals and comments to the proposal off- or on-chain?
* Should all voters pay for voting?
