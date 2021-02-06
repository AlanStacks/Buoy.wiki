The governance proxy is the controller of the Buoy smart pool. It handles voting for both ERC-20 and ERC-721 tokens. All voting takes place over a 3 day period with 24 hours reserved between each new proposal. This means there can be several active proposals going concurrently, but each proposal has a 24 hour period which allows users to withdraw their delegations and revote before the next one ends. This allows a motivated user to vote on every proposal with all their Buoy should they feel so inclined, or if a series of very important proposals were to arise. 

**Useful Functions**

`castVoteERC20`

Allows you to vote with Buoy. Must include the ID for an active proposition, the vote you want to cast (0 for no, 1 for yes), and the amount of Buoy to allocate measured in wei. The contract holds the delegated tokens for you until the vote has ended


`castVoteERC721`

Allows you to vote with xBuoy. Must include the ID for an active proposition, the vote you want to cast (0 for no, 1 for yes), and the ID of the NFT you would like to vote with. The contract holds the delegated token for you until the vote has ended.


`withdrawDelegation`

If none of your tokens are allocated to an active vote, you can use this to withdraw anything you have previously delegated.


`newProposal`
Used to submit a new proposal to be voted on. There is a minimum delegation needed in order to submit a new proposal, ensuring that only Buoy holders can create or vote on proposals. The amount needed for proposal delegation can be adjusted via vote. As of now, there are 14 types proposals which can be submitted. The input for proposals are as follows:

`newProposal(uint kind, uint _value1, uint _value2, address _address1, bool _bool1, uint[] calldata _array1)`

While each of these values needs to be passed in, only the ones corresponding to the proposal type will be used. For example, proposal type 1 is for changing the minimum proposal delegation, and so only needs one uint. This means only the variables of "kind" and "_value1" will be used. since none of the other inputs matter, a proposal to change the proposal delegation to 1 Buoy token would look like this: 

`(1, 1000000000000000000, 0, 0x0000000000000000000000000000000000000000, false, [0,0])`

since only the first two values are used upon enacting, the values used would be the proposal type `(1)` and the first uint `(1000000000000000000)`. Any other values can be left as their default values

A full list of proposal types currently available are as follows

* type 1 - change minimum delegation needed to make a proposal; (kind, value1)

* type 2 - change the swap fee for the smart pool; (kind, value1)

* type 3 - change the Buoy ERC-20; (kind, address1)

* type 4 - change the Buoy ERC-721; (kind, address1) 

* type 5 - change the Balancer Smartpool; (kind, address1) 

* type 6 - change the owner of the Balancer Smartpool; (kind, address1)

* type 7 - de or re activate staking; (kind, bool1)

* type 8 - de or re activate trades in the Smartpool; (kind, bool1)

* type 9 - change the staking max for each period; (kind, array1)

* type 10 - change the share given by each period; (kind, array1)

* type 11 - change the weights of each token; (kind array1)

* type 12 - add a new token to the pool; (kind, value1, value2, address1)

* type 13 - remove the pool; (kind, address1)


`endVote`

If there is a proposal which has already been voted on, this can be used to push those changes into the contract. Each proposal must be ended regardless of outcome.