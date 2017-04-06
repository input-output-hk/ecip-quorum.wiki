_Version 0.7_

## Abstract ##

ECIP stands for Ethereum Improvement Proposal. A ECIP is a design document providing information to the Ethereum classic community, or describing a new feature for Ethereum or its processes or environment. The ECIP should provide a concise technical specification of the feature and a rationale for the feature.

## Rationale ##

There are already existing procedures for submitting improvement proposals. However, none of them meet standards required by an ETC community:

#### Joining and participation in the process should be easy for everyone.

Different facets of ECIP improvements might require different interested parties to vote, how votes are cast should be accessible to non developers and other.

#### Everyone having non-zero amount of ETC on her account should be able to vote.

#### Except from author of the proposal all participants should have equal rights during the process.

Each participant is free to comment the proposal and ballot on it. Author of the proposal can also cancel it at any time.

#### The process should be transparent and free from coercion

To gain the trust of a potentially large and disparate community a process must be seen to fair and transparent, this means rules exist for all foreseeable scenarios and rules exists for when an un-foreseeable scenario happens. These rules should be published and audit-able. Concepts like 'trusted actors' are weak in that they are narrow points of failure, they involve 'trust' which can rapidly evaporate, and leave these actors open to being coerced.

#### Voting process should be fully automated and performed on-chain in order to ensure fair results.

#### It should work regardless of the size of the community.

#### The process should minimize the risk of chain split in situation when a proposal gets approved only by a part of a community.

## Other processes and why we can't use them ##

### [JEP: JDK Enhancement-Proposal Process](http://cr.openjdk.java.net/~mr/jep/jep-2.0-02.html) ###

This is a mature process used by a Java community to work on proposals for enhancements to the JDK.

Flaws:

* Closed set of voters - only *Committers to the Project* can vote.
* Proposal can be moved between states only by certain non-anonymous actors: *Owner*, *OpenJDK Lead*, *Project Lead*.

### [EIP](https://github.com/ethereum/EIPs/blob/master/EIPS/eip-1.md), [ECIP](https://github.com/ethereumproject/ECIPs/blob/master/README.md), [BIP](https://github.com/bitcoin/bips/blob/master/bip-0002.mediawiki) ###

They seem to work as expected. However, they are not guaranteed to work when the community grows bigger. As of 24/03/2017 BTC network has just split despite year-long discussion regarding SegWit functionality.

Other flaws:

* There exist roles like *ECIP editor* which have more control than others
* Very vague definition of who can do what during the process: *volunteer developers*, *community*, *editor*
* Voting procedure is not well defined.

## New-ECIP Work Flow ##

**TL;DR**:

* **Idea**. Author of the proposal writes it down somewhere (eg. PR on GH) and starts a discussion about it on public communication channels.
* **Discussion**. When proposal seems to be accepted by a rough majority of involved participants the author saves proposal on the blockchain and initiates a voting procedure.
* **Voting with stake**. It's basically carbonvote but vote results should be calculated on-chain.
* **Voting with hashing power**. (_optional_) Miners vote with their beneficiary addresses. After N blocks we'll be able to calculate how big percentage of the hashing power of whole network is in favor of the proposal.
* **Implementation**. When the proposal was accepted in both polls the author is free to start working on it.

There are only two roles in the process:
* **Author** - creates a proposal and initiates a ballot.
* **Voter** - votes in a ballot.

Whole voting procedure should be implemented as a set of smartcontracts and deployed on ETC blockchain.

### 1. Idea ###

The ECIP process begins with a new idea for Ethereum Classic. It is highly recommended that a single ECIP contain a single key proposal or new idea. The more focused the ECIP, the more successful it tends to be. A change to one client doesn't require an ECIP; a change that affects multiple clients or defines a standard for multiple apps to use, does.

Each ECIP must have an author - someone who writes the ECIP using the style and format described below, shepherds the discussions in the appropriate forums, and attempts to build community consensus around the idea.

Vetting an idea publicly before going as far as writing a ECIP is meant to save the potential author time. Asking the Ethereum Classic community first if an idea is original helps prevent too much time being spent on something that is guaranteed to be rejected based on prior discussions (searching the Internet does not always do the trick). It also helps to make sure the idea is applicable to the entire community and not just the author. Just because an idea sounds good to the author does not mean it will work for most people in most areas where Ethereum Classic is used.

### 2. Discussion ###

Once the author has asked the Ethereum Classic community whether an idea has any chance of acceptance a draft ECIP should be presented as a publicly available document. Community members have to be able to add comments. This gives the author a chance to continuously edit the draft ECIP for proper formatting and quality. This also allows for further public comment and the author of the ECIP to address concerns about the proposal.

### 3. Voting with stake ###

Once the community expressed a rough approval, author of the proposal can begin a formal ballot.

TODO: similar to Carbonvote. Voters reigster their addresses. After given period of time (measured in blocks) external application

#### TL;DR: Example flow ####

Values used in the chart below:
* `Author`'s deposit: 1 ETC.
* Block number when the ballot ends: `BLOCK_END`.

![Voting with stake](https://raw.githubusercontent.com/wiki/input-output-hk/ecip-quorum/assets/voting-with-stake.png "Voting with stake")

#### 3.1. Initiate a ballot ####

`Author` submits a proposal and a deposit to a `Ballot` smartcontract.

Proposal should contain the following fields:
* **Title**.
* **Author**. List of authors' real names and optionally an email address.
* **Description**. A short description of the ECIP.
* **URL** to the full proposal description.
* **Hash** of the full proposal description: `curl -s URL-TO-THE-FULL-PROPSAL-DESC | shasum -a 256`
* **BallotEnd**. number of the block when a ballot ends. Since that block `Author` will be able to retrieve her deposit.

Deposit is required to prevent a `Ballot` from getting DOSed by fake proposals. It will be returned to `Author`s account after when vote ends.

`Ballot` creates three contracts:
* `VoteYes`, `VoteNo` - voting addresses
* `ProposalData` - stores proposal data and voting addresses for informational purposes.

Additionally, a `Ballot` emits a `NewBallot` event which contains three addresses:
* address storing a proposal data
* address for voting for the proposal
* address for voting against the proposal

#### 3.2. Voting ####

`Voter`s vote by sending 0 ETC transactions to `VoteYes` or `VoteNo` addresses.

Both addresses can only accept transactions with zero amount of ETC. For each successful transaction a contract emits a `LogVote` event which contains sender's address.

#### 3.3. Results ####

Ballot ends when a block with a number equal to `proposalData.ballotEnd` is mined. Any votes sent after this block won't be accepted.

Due to potential cost in gas, results of ballot should be calculated by an off-chain application. It can be easily achieved by scanning blockchain for `NewBallot` and `LogVote` events.

The off-chain application need be easy to run, so everyone interested can verify result his/herself. Additionally it should also display results of all ballots which have ended so far.

`Author` is free to invoke a `returnDeposit()` method on a `Ballot` contract to retrieve her deposit back.

#### Notes ####

It may happen that price of the ETC grows so much that an initial deposit sent by an `Author` to the `Ballot` contract would be very high. In such situation `Author` should be free to create new `Ballot`contract with required deposit set to a lower value.

### 5. Voting with hashing power ###

**TODO**

## Further improvements ##

Voting with stake / hashing power may lead to a small group of powerful players making decisions which are not necessarily the voice of whole community. Thus, in the long run we should introduce the concept of reputation / identity into the future versions of ECIP procedure.

Implement treasury model to make network self-sustainable, make voting anonymous and provide incentives for users to participate in the procedure. More about treasury:
* https://iohk.io/research/papers/a-proposal-for-an-ethereum-classic-treasury-system/
* https://www.youtube.com/watch?v=zxZoSjnHN84

## References ##

* [ECIP-?-smart contract based system for ECIP management #42](https://github.com/ethereumproject/ECIPs/issues/42)
* [Carbonvote](https://github.com/ethfans/carbonvote)
