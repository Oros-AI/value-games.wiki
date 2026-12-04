# Smart Contract: the Program Enforces the Terms

Nick Szabo's 1997 example is a vending machine: it escrows the drink and the money and swaps them only when both are present, so neither side needs a court. Miller and Stiegler's definition:

> "In smart contracts, a software program is the operational embodiment of a contract, where the program's behavior enforces the terms of the contract, or at least raises the cost of violating the contract."
> — [The Digital Path: Smart Contracts and the Third World](http://www.erights.org/talks/pisa/paper/#smart-contracts), Miller and Stiegler, 2003

Dean Tribble, then CEO of Agoric, gave nearly the same one in 2019: "a contract-like agreement, expressed in code, where the behavior of the program enforces the terms of the contract" ([FreightWaves](https://www.freightwaves.com/news/smart-contracts-bringing-the-world-economy-online), May 2019). Neither mentions blockchain.

## Smart Contracts Predate Blockchain

Tribble's examples: eBay, Amazon, PayPal, Airbnb, Uber, StubHub. A trusted third party runs software that enforces the terms between strangers, and only a tiny fraction of transactions escalate to people. Blockchain replaces the third party with replicated execution; the pattern is the same.

## Ocaps Bound What a Contract Can Reach

A contract holds only the references it was handed. Communicating event loops with eventual send rule out reentrancy: each message runs in its own turn, so no call re-enters a contract partway through an update.

Miller, Morningstar, and Frantz cast capability security as a multi-player game: "During a player's turn in a board game, the state of the board constrains what moves that player may make." A move is a message to an object you hold, possibly carrying references. A smart contract adds rules of its own, and the program is the referee.

## Split Contracts: Code for the Usual Case, People for Disputes

Code can't say everything prose can, so Miller and Stiegler split the contract:

> "Between the poles of fully human contracts and fully automated contracts is a spectrum of arrangements we call split contracts -- the contract is split between automated and non-automated parts."

Their example: an automated game, adequate if no dispute arises; prose saying what the game could not; and an agreed arbiter who reads it. Declaring a dispute "is only another move in the game, and the arbiter is only another player." Seen from the paper side, the prose as the arbiter reads it is the real contract, and the game handles the usual case. AMIX, the first smart contracting system, already worked this way. Tribble calls it a hybrid smart contract: "The code portions are enforced by the smart contract system, while the prose portions are enforced by people."

Contracts also split by layers: a mortgage's logic can be fully automated while the collateral is only what local law lets the owner pledge.

## Sources

- [Dean Tribble on Distributed Systems, JavaScript in Crypto, MetaMask Snaps, and Institutional Adoption of DeFi](https://cryptonews.com/exclusives/dean-tribble-ceo-of-agoric-on-distributed-systems-javascript-in-crypto-metamask-snaps-and-institutional-adoption-of-defi-ep-302), CryptoNews podcast Ep. 302, Jan 2024, full transcript
- [Is JavaScript the Future of Smart Contracts?](https://thenewstack.io/is-javascript-the-future-of-smart-contracts), The New Stack, Feb 2022, interview with Tribble
- Morningstar, Meng Weng Wong, and Federico Ast, [Split Contracts, Comp. Law & Decentralized Arbitration](https://foresight.org/resource/split-contracts-comp-law-decentralized-arbitration-chip-morningstar-meng-weng-federico-ast/), Foresight Institute salon, May 2021
- [Smart contracts bringing the world economy online](https://www.freightwaves.com/news/smart-contracts-bringing-the-world-economy-online), FreightWaves, May 2019, on Tribble's talk at the BiTA Spring Symposium
- [Trains, Hotels, and Async](https://papers.agoric.com/assets/slides/async-train-hotel.pdf), Agoric slides, Feb 2019, slide "What is a smart contract?"
- Miller and Stiegler, [The Digital Path: Smart Contracts and the Third World](http://www.erights.org/talks/pisa/paper/), in *Markets, Information and Communication: Austrian Perspectives on the Internet Economy*, Routledge, 2003; split contracts in [Incorporating Human Language, Perception, and Judgment](http://www.erights.org/talks/pisa/paper/#human)
- Miller, Morningstar, and Frantz, [Capability-based Financial Instruments: Game Rules](http://www.erights.org/elib/capability/ode/overview.html#perspective-game), Financial Cryptography 2000
- Nick Szabo, [Formalizing and Securing Relationships on Public Networks](https://firstmonday.org/ojs/index.php/fm/article/view/548), First Monday, Sep 1997
- John Walker, [Understanding AMIX](https://www.fourmilab.ch/autofile/www/chapter2_76.html), *The Autodesk File*, 1989 (4th edition 1994)
