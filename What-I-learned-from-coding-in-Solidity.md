## Don't store data on blockchain ##

Storing data on blockchain is expensive. Eg. running a [beginBallot()](https://github.com/input-output-hk/ecip-quorum/blob/d360628e753b465e4ee2d2786a3c5efe65cc0add/contracts/Ballot.sol#L86) function with a following data:
``` javascript
{
    title: "Precompiled contracts for addition and scalar multiplication on the elliptic curve alt_bn128",
    url: "https://github.com/ethereum/EIPs/pull/213",
    hash: "c935937a8fc17e9f870cd811e228a021",
    ballotEnd: 420000
}
```
costs around 5 cents:

```
ξ Begin ballot | Gas: 1046181 | Gwei: 20923620 | USD: 0.0550291206 | (1 ETC = 2.63 USD)
```

## Avoid running computations on blockchain ##

Running computations on the blockchain is extremely expensive. Storing 5 new proposals in a `BallotList` contract using the  [newBallot()](https://github.com/input-output-hk/ecip-quorum/blob/9d1e9e4d8b5137d9bd32f23f4f658aff6ce0b12c/contracts/BallotList.sol#L25) function has the following cost:
``` txt
ξ New ballot | Gas: 901718  | Gwei: 18034360 | USD: 0.0474303668 | (1 ETC = 2.63 USD)
ξ New ballot | Gas: 1489834 | Gwei: 29796680 | USD: 0.0783652684 | (1 ETC = 2.63 USD)
ξ New ballot | Gas: 2185837 | Gwei: 43716740 | USD: 0.1149750262 | (1 ETC = 2.63 USD)
ξ New ballot | Gas: 3038114 | Gwei: 60762280 | USD: 0.1598047964 | (1 ETC = 2.63 USD)
ξ New ballot | Gas: 4005877 | Gwei: 80117540 | USD: 0.2107091302 | (1 ETC = 2.63 USD)
```
In each invocation, a [newBallot()](https://github.com/input-output-hk/ecip-quorum/blob/9d1e9e4d8b5137d9bd32f23f4f658aff6ce0b12c/contracts/BallotList.sol#L25) function builds a new JSON string which is stored in a [ballotsJson](https://github.com/input-output-hk/ecip-quorum/blob/9d1e9e4d8b5137d9bd32f23f4f658aff6ce0b12c/contracts/BallotList.sol#L23) variable. Please also note that cost of consecutive calls of a [newBallot()](https://github.com/input-output-hk/ecip-quorum/blob/9d1e9e4d8b5137d9bd32f23f4f658aff6ce0b12c/contracts/BallotList.sol#L25) function increases faster than linearly despite the fact that an overall size of the data stored in the contract grows linearly.
After 5 calls JSON stored in the contract looked like this:

``` json
{"ballots":[{"proposalAddr":"0xfa6a886905ad44d39b0b7ea5512b65d46f9e6e57","title":"Precompiled contracts for addition and scalar multiplication on the elliptic cu
rve alt_bn128","url":"https://github.com/ethereum/EIPs/pull/213","hash":"c935937a8fc17e9f870cd811e228a021","ballotStart":277,"ballotEnd":420000,"status":"active","we
iYes":0,"weiNo":0},{"proposalAddr":"0xfa6a886905ad44d39b0b7ea5512b65d46f9e6e58","title":"Precompiled contracts for addition and scalar multiplication on the elliptic
 curve alt_bn128 [1]","url":"https://github.com/ethereum/EIPs/pull/214","hash":"c935937a8fc17e9f870cd811e228a021","ballotStart":278,"ballotEnd":420001,"status":"acti
ve","weiYes":0,"weiNo":0},{"proposalAddr":"0xfa6a886905ad44d39b0b7ea5512b65d46f9e6e59","title":"Precompiled contracts for addition and scalar multiplication on the e
lliptic curve alt_bn128 [2]","url":"https://github.com/ethereum/EIPs/pull/215","hash":"c935937a8fc17e9f870cd811e228a021","ballotStart":279,"ballotEnd":420002,"status
":"active","weiYes":0,"weiNo":0},{"proposalAddr":"0xfa6a886905ad44d39b0b7ea5512b65d46f9e6e50","title":"Precompiled contracts for addition and scalar multiplication o
n the elliptic curve alt_bn128 [3]","url":"https://github.com/ethereum/EIPs/pull/215","hash":"c935937a8fc17e9f870cd811e228a021","ballotStart":280,"ballotEnd":420002,
"status":"active","weiYes":0,"weiNo":0},{"proposalAddr":"0xfa6a886905ad44d39b0b7ea5512b65d46f9e6e51","title":"Precompiled contracts for addition and scalar multiplic
ation on the elliptic curve alt_bn128 [4]","url":"https://github.com/ethereum/EIPs/pull/215","hash":"c935937a8fc17e9f870cd811e228a021","ballotStart":281,"ballotEnd":
420002,"status":"active","weiYes":0,"weiNo":0}]}
```
and I'd have to pay 21 cents to generate it!

## Use events to talk to the outside world ##

Voting is done by sending 0 ETC transaction to a [Vote](https://github.com/input-output-hk/ecip-quorum/blob/9d1e9e4d8b5137d9bd32f23f4f658aff6ce0b12c/contracts/Ballot.sol#L16-L22) contract which just emits one event. This is operation is cheap:
```
ξ Vote 'yes'    | Gas: 22336 | Gwei: 446720 | USD: 0.0011748735999999999 | (1 ETC = 2.63 USD)
ξ Vote 'no'     | Gas: 22336 | Gwei: 446720 | USD: 0.0011748735999999999 | (1 ETC = 2.63 USD)
```
