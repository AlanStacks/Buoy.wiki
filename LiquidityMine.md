The liquidity mine is the contract which handles Buoy staking. Through the contract, you can provide liquidity in exchange for an xBuoy NFT which will keep track of your allocation and rewards. The liquidity mine currently has 3 different tiers of liquidity locking.

**Useful functions **

`uniswapLiquidityDeposit`

Your Buoy must be approved for the liquidity mine. You must send ETH and Buoy while calling the function. Based on how much of each is sent, you will receive liquidity tokens based on whatever is worth less. Any remains are sent back. You are also crafted an NFT which corresponds to your deposit.

`balancerLiquidityDeposit`

Your Buoy must be approved for the liquidity mine. You only send Buoy while calling the function. Your Buoy will be sold to arrange the rest of your funds into the pool, meaning you only receive pool tokens back, not your original Buoy. You are crafted an NFT which corresponds to your deposit.

`getRewards`

If you have an NFT which has matured you can use this to withdraw your rewards