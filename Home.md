# A short introduction to the Request Network for the builders of the ecosystem
This is the very beginning of a wiki gathering the necessary information to build and innovate on Request. Note that many features (including extensions and adding more currencies) are not yet documented nor implemented as the project is still early and we decided to publish features continuously rather than wait longer and publish a complete product.

## Additional documentations
[JS Library](https://github.com/RequestNetwork/requestNetwork/tree/master/packages/requestNetwork.js)

[Smart contracts](https://github.com/RequestNetwork/requestNetwork/tree/master/packages/requestNetworkSmartContracts)

## Ecosystem environment
A mindmap was created to gather high level information about the protocol and the use cases, feel free to have a look:
https://mm.tt/991002501?t=R1iofDilV0

## Smart contract Architecture
There is 3 types of smart contracts within the Request Network. 

1.  Core
The core contract stores the base data of the request. It is as flexible as possible to allow any flow implementation.
This modularity architecture will allow us to upgrade more easily to the next versions.

2. Currency contracts
The rules are enforced within the whitelisted currency contracts which rule the currencies (see Actions and Statuses). They specify which action can be done at which moments and detect payments.

3. Extensions
Extensions specify business rules that can be developed on top of Request. 
Example: the escrow. The escrow keeps the money until either the payer or the payee decides to release it in one direction or the other. It also has an access to release or refund the payment by itself.

## Actions and Statuses 
List of actions:
* Create 
* Sign (create offline but don’t broadcast)
* Pay (partially or entirely)
* Add an additional (tips…)
* Add a subtract (refunds, discounts…)
* Accept (useful to recognize an invoice which have a later due date. It is not mandatory to accept a request to pay it)
* Cancel

All of these Actions can be done by specific people at specific moments. 
![Request diagram](https://cdn-images-1.medium.com/max/1000/1*HGJEuIuUNRQGXdBNLLSITw.png)

[UPDATE : A request can now be paid and refunded or someone can add Additionals/Subtracts in the Created status. Schema will soon be updated.]

When the payer cancels a Request, it is assimilated to a declined Invoice. We will use this notion for the reputation system.
In addition to the 3 status stored in the blockchain, applications can determine more information about the flow. A Request with a balance equal to the expected amount is considered complete and a Request with a partial payment can be considered in progress.



## ECDSA Request - how to sign a request and let the user broadcast it (for online payments, Points of sale...)
When dealing with B2B invoices, you especially need to broadcast your transaction on the blockchain so that your client can detect it automatically. But when you are at a Point of Sale or online, the vendor doesn’t need to broadcast the invoice on the blockchain. If he would do so, he would have to wait for blockchain confirmation and it would add a gas cost.

The solution to bypass the invoice broadcasting is to work on an ECDSA optimization where the seller encrypts his transaction, provides it to the client who accepts the invoice, pays it and broadcasts it in a single transaction.
Most blockchain systems (including Ethereum & Bitcoin) use the Elliptic Curve Digital Signature Algorithm (ECDSA) for cryptographically signing transactions. We use it to prove that the sender of the transaction had access to a private key and that the transaction has not been changed since it was signed.


## Financial flows (How to handle data to manage Invoices, Salaries...) - _Available soon_

Request can handle every flow of money from a point A to a point B.

A type of financial flow implies different metadata that are stored in the request.
Examples:
* Standard Request 
* Invoice (can vary depending on the country)
* Salaries (can vary depending on the country)
* Lending

The metadata formats will be developed over time and the Request default app interface (app.request.network) will display most of them.

More information can be read [here](https://blog.request.network/request-network-project-update-december-8th-2017-financial-flows-management-request-colossus-ef62fed295c0)

The Request Network Team will release a first format for invoices metadata during Q1 2018. 

## Fees (Pay the fee / Add your own fee in an application)
* A REQ fee is burnt when someone creates a Request.
* The amount is 0.1% of the amount of the request. The fee is limited to a max of ~1USD (Test network : 0.002 - more or less the rate on 05/12/2017).
* The fee is paid by the one who broadcast the request
* The fee is paid even if the request is declined. It acts as an anti-phishing and anti-spam mechanism.
* The fee is paid in Ethers.
* We use a decentralized exchange to convert and burn the fee. We plan to use Kyber Network at the moment.

A mechanism to specify several recipients will be implemented inside the request which will allow developer to add a fee when someone creates a request through their application.


## Cross Currency - _Available soon_
Documentation for onchain cross currency will be released when implemented. 

With the multiplication of currencies and tokens, people will often be asked to pay in a currency they do not store. To pay a request without owning tokens of the requested currency there are 2 solutions:

* Convert and pay (0x project): the wallet or the bank storing the user funds could convert the tokens and pay. This is a good use case for 0x as we can interact with off chain systems and select orders to fill.

* Pay with any token and let the request manage (Kyber Network). The user will be able to simply pay the request with the equivalent amount of its own tokens. The request contract will forward the funds to the Kyber Network contract and exchange them transparently to finance the request. This is possible thanks to the Kyber Network decentralized exchange which facilitates instant conversion of crypto-assets with guaranteed liquidity.

Both options are interesting depending on the context and users/developers/wallets will be empowered to choose the solution filling the best their need.


## Identity 

### Separation of ID and wallet
In the blockchain world, an address can take on different meanings. The distinction between ID and wallet address is becoming clearer and clearer, notably when looking at the EIP725 and EIP735.

In request a payer can receive requests sent to his ID and is able to pay with another address if needed.

### Register - _Available soon_
The register allows the payer to verify who is asking the money and allows accounting and auditing systems to be automated.

The network is registration agnostic. Anyone can create a registration system on top of the protocol and the applications can choose which one to refer to.

The Request Network foundation team will work on the support of one of them.

At the moment 3 main systems are developing their standards : Civic, uPort and the EIP725
As a reminder of the experience provided by these services, Civic was used by 0x during their token sale and you can experience uPort on the Olympia release of the Gnosis project.

We favorise using EIP725 as it aims to be decentralized and non profit.

EIP725 ensures anonymity by allowing one person to create a claim to verify the identity of the user (EIP 735)

https://github.com/ethereum/EIPs/issues/725

https://github.com/ethereum/EIPs/issues/735


## Multi-recipient management flows
Request Network is not bound to the current limitations of the financial system and aims to tackle the reality of payments best. Today, when you pay somewhere, your money is split between different payees — we usually count at least 3 payees between the payment provider, the taxes, and a seller/provider. In many cases, this results in having some parties incur a debt with another one at the moment of payment (company debt to tax office for example).

Request allows to split the funds right at the moment of payment and instead of having one payee, Request manages an array of payees.

To manage an array of payees, the smart contracts also manage an array of balances and expected amounts per payee. 
The main payee can do all the actions while the other ones are just observers. Except when it comes to the refund. Any payee can refund their own part of the invoice from their ID address or their wallet address.


## Reputation - _Available soon_
Documentation for reputation will be released when implemented.

Reputation is used to help users against phishing and save providers from bad payers.

The network is reputation agnostic. Anyone can create a reputation system on top of the protocol and the applications can choose which one to refer to.

The Request foundation is going to support one and make it evolve in the future.

As in every reputation system, it is hard to detect the bad actors which are rating themselves with fake accounts. However circles can be detected, more reputation can be given by those who already have a good reputation and bad reputation can act retroactively to the previous ratings.
