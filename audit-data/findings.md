## HIGH

### [H-1] Incorrect fee calculation in `TSwapPool::getInputAmountBasedOnOutput` causes protocol to take too many tokens from users, resulting in lost fee.

**Description** The `getInputAmountBasedOnOutput` function is intended to calculate the amount of tokens a should deposit given an amount of tokens. However, the function currently miscalculates the resulting amount. when calculating the fee, it scales the amount by 10_000 insted of 1000.

**Impact** Protocols takes more fees than expected from users.

**Rcommended Mitigations**

```diff
    function getInputAmountBasedOnOutput(
        uint256 outputAmount,
        uint256 inputReserves,
        uint256 outputReserves
    )
        public
        pure
        revertIfZero(outputAmount)
        revertIfZero(outputReserves)
        returns (uint256 inputAmount)
    {
+           ((inputReserves * outputAmount) * 1_000) / ((outputReserves - outputAmount) * 997);                   
-            ((inputReserves * outputAmount) * 10_000) / ((outputReserves - outputAmount) * 997);

    }
```

### [H-2] Lack of slippage protection in `TSwapPool::swapExactOutput` causes users to potentially recieve way fewer tokens.

**Description** The `swapExactOutput` function does not include any sort slippage protection. This function is similar to what is done in `TSwapPool::swapExactInput`. where the specifies a `minOutputAmount`, the `swapExactOutput` function should specify a `maxOutputAmount`

**Impact** If market conditions change before the transaction process, the user could get a much worse swap. 

**Proof Of Concept**
1. The price of WETh right now is 1000 USDC
2. USER inputs a `swapExactOutput` looking for a 1 WETH
    1. inputToken = USDC
    2. outputToken = WETH
    3. outputTokenAmount = 1e18
    4. deadline = whatever
3. The function does not offer a maxInput amount.
4. As the transaction is pending in the mempool, the market changes! And the moves huge -> 1 WETH now 10000 USDC. 10X more then the user expected 
5. The transaction completes, but the user to the protocol 10000 USDC instead of the expected 1000 USDC.

<details><summary>POC</summary>


</details>


**Rcommended Mitigations** We should include a `maxInputAmount` so the user only has to spend up to a specific amount, and can predict how much they will spend on the protocol.

```diff
    function swapExactOutput(
        IERC20 inputToken,
        IERC20 outputToken,
        uint256 outputAmount,
+       uint256 maxInputAmount
        uint64 deadline
    )
    .
    .
    .......

    inputAmount = getInputAmountBasedOnOutput(
            outputAmount,
            inputReserves,
            outputReserves
        );

+        if(inputAmount > maxInputAmount){
+            revert();
+        }
        _swap(inputToken, inputAmount, outputToken, outputAmount);
```

### [H-4] `TSwapPool::sellPoolToken` mismathches input and output tokens causing user to recieve incorrect amount of token.

**Description**  The `sellPoolTokens` function is intended to allow users to easily sell pool tokens and receive WETH in exchange. Users indicate how many pool tokens they're willing to sell in the poolTokenAmount parameter. However, the function currently miscalculaes the swapped amount.

This is due to the fact that the `swapExactOutput` function is called, whereas the swapExactInput function is the one that should be called. Because users specify the exact amount of input tokens, not output.

**Impact** Users will swap the wrong amount of tokens, which is a severe disruption of protcol functionality.

**Proof Of Concept**
<details><summary>POC</summary>


</details>
**Rcommended Mitigations** Consider changing the implementation to use swapExactInput instead of swapExactOutput. Note that this would also require changing the sellPoolTokens function to accept a new parameter (ie minWethToReceive to be passed to swapExactInput)

```diff
    function sellPoolTokens(
        uint256 poolTokenAmount,
+       uint256 minWethToReceive,    
        ) external returns (uint256 wethAmount) {
-        return swapExactOutput(i_poolToken, i_wethToken, poolTokenAmount, uint64(block.timestamp));
+        return swapExactInput(i_poolToken, poolTokenAmount, i_wethToken, minWethToReceive, uint64(block.timestamp));
    }
```

Additionally, it might be wise to add a deadline to the function, as there is currently no deadline. (MEV later)

### [H-5] In `TSwapPool::_swap` the extra tokens given to users after every `swapCount` breaks the protocol invariant of `x * y=k`.

**Description** The protocol follows a strict invariant `x*y = k ` . where: 
- `x`: The balance of the pool token
- `y`: The balance of WETH 
- `k`: The constant product of the 2 balances 

This means, that whenever the balances change in the protocol, the ratio b/t the 2 amounts should remains constant, hence the `k` , however, this is broken due to the extra incentive in the `_swap ` function.Meaning over the time the protocol funds will be drained. 

The follow block of code is responsible.

```javascript
        swap_count++;
        
        if (swap_count >= SWAP_COUNT_MAX) {
            swap_count = 0;
            outputToken.safeTransfer(msg.sender, 1_000_000_000_000_000_000);
        }
```

**Impact** A User could maliciously drain the protocol of funds by doing a lot of swaps and collecting  the extra incentive given out by the protocol.

Most simply put, the protocol's core invariant is broken.

**Proof Of Concept**
1. A user swaps 10 times, and collects the extra incentive of of `1e18` tokens.
2. That user continues to swap untill all the protocols funds are drained 


<details>
<summary>POC</summary>
Place the following into `TSwapPool.t.sol`:

```javascript
 function testInvariantBroken() public {
        vm.startPrank(liquidityProvider);
        weth.approve(address(pool), 100e18);
        poolToken.approve(address(pool), 100e18);
        pool.deposit(100e18, 100e18, 100e18, uint64(block.timestamp));
        vm.stopPrank();

        uint256 outputWeth = 1e17;

        int256 startingY = int256(weth.balanceOf(address(pool)));
        int256 expectedDeltaY= int256(-1) * int256(outputWeth) ;

        vm.startPrank(user);
        poolToken.mint(user, 100e18);
        poolToken.approve(address(pool),type(uint256).max);
        for (uint i = 0; i < 10; i++) {
            pool.swapExactOutput(poolToken, weth, outputWeth , uint64(block.timestamp));
        }
        vm.stopPrank(); 

        uint256 endingY = weth.balanceOf(address(pool));
        int256 actualDeltaY = int256(endingY)-startingY;

        assertEq(actualDeltaY, expectedDeltaY); 
    }
```
</details>

**Rcommended Mitigations** please remove this line of from `TSwapPool::_swap`.
```diff
-    if (swap_count >= SWAP_COUNT_MAX) {
-            swap_count = 0;
-            outputToken.safeTransfer(msg.sender, 1_000_000_000_000_000_000);
-        }
```

## MEDIUM 

### [M-1] `TSwapPool::deposit` is missing deadline check causing transaction to complete even after the deadline.

**Description** The `deposit` function accepts the parameter, which according to the documentation is "The deadline for the transaction to be completed by". However, this parameter is never used.
As a consequence, Operations that add liquidity to the pool might be executed at unexpected times, in market conditions where the deposit rate is unfavorable.

<!-- MEV Attacks -->

**Impact** Transaction could be sent when the market conditions are unfovorable to deposit, even when adding a deadline parameter.

**Proof Of Concept** The `deadline` parameter is unused.

**Rcommended Mitigations** consider the following change to the function.

```diff
    function deposit(
        uint256 wethToDeposit,
        uint256 minimumLiquidityTokensToMint, //LP tokens -> if empty, we can pick 100% (100% ==17 tokens)
        uint256 maximumPoolTokensToDeposit,
        uint64 deadline
    )

        external
+       revertIfDeadlinePassed(deadline)        
        revertIfZero(wethToDeposit)
        returns (uint256 liquidityTokensToMint)
    {
       
```
## LOW

### [L-1] `TSwapPool::LiquididtyAdded` event has parameters out of order.

**Description** When the `LiquidityAdded` event is emitted in the `TSwapPool::_addLiquidityMintAndTransfer` function, it logs values is an incorrect order.
The `poolTokensToDeposit` value should go in the third parameter position, whereas the `wethToDeposit` value should be second.  

**Impact** Event emission is incorrect, leading to off-chain functions  potentially malfunctioning.

**Rcommended Mitigations** Addin this code overthere.
```diff
    function _addLiquidityMintAndTransfer(
        uint256 wethToDeposit,
        uint256 poolTokensToDeposit,
        uint256 liquidityTokensToMint
    ) private {

        _mint(msg.sender, liquidityTokensToMint);
-        emit LiquidityAdded(msg.sender, poolTokensToDeposit, wethToDeposit);
+        emit LiquidityAdded(msg.sender, wethToDeposit, poolTokensToDeposit)

        // Interactions
        i_wethToken.safeTrans ferFrom(msg.sender, address(this), wethToDeposit);
        i_poolToken.safeTransferFrom(
            msg.sender,
            address(this),
            poolTokensToDeposit
        );
    }
```

### [L-2] Default value returned by `TSwapPool::swapExactInput` results in incorrct return value given.

**Description** The `swapExactInput` function is expected to return the actual amount of tokens bought by the caller. However, while it declares the named return value `output` it is never assigned a value nor uses an explict return statement.

**Impact** The return value always be 0, giving incorrect information to the caller. 

**Proof Of Concept**

**Rcommended Mitigations** 
```diff     
    function swapExactInput(
        IERC20 inputToken,
        uint256 inputAmount,
        IERC20 outputToken, 
        uint256 minOutputAmount,
        uint64 deadline
    )

        public
        revertIfZero(inputAmount)
        revertIfDeadlinePassed(deadline)
        returns (uint256 output)
            {
        uint256 inputReserves = inputToken.balanceOf(address(this));
        uint256 outputReserves = outputToken.balanceOf(address(this));

-        uint256 outputAmount = getOutputAmountBasedOnInput(inputAmount,inputReserves,outputReserves);
+        uint256 output = getOutputAmountBasedOnInput(inputAmount,inputReserves,outputReserves);

-         if (outputAmount < minOutputAmount) {
-            revert TSwapPool__OutputTooLow(outputAmount, minOutputAmount);
-        }

+        if (outputAmount < minOutputAmount) {
+            revert TSwapPool__OutputTooLow(outputAmount, minOutputAmount);
+        }
```


## Informationals
### [I-1] `PoolFactory::PoolFactory__PoolDoesNotExist` is not used and should be removed.

```diff
- error PoolFactory__PoolDoesNotExist(address tokenAddress);        
```

### [I-2] Lacking zero address checks `PoolFactory::contructor`

```diff
      constructor(address wethToken) {
+       if(wethToken == address(0)) {revert()};        
        i_wethToken = wethToken;
    }

```

### [I-3] Using token name instead of symbol `PoolFactory::createPool` should use `.symbol()` instead of `.name()`

```diff
    string memory liquidityTokenSymbol = string.concat(
            "ts",
-            IERC20(tokenAddress).name()
+            IERC20(tokenAddress).symbol()
        );
```

## [I-4]: Event is missing `indexed` fields

Index event fields make the field more quickly accessible to off-chain tools that parse events. However, note that each index field costs extra gas during emission, so it's not necessarily best to index the maximum allowed per event (three fields). Each event should use three indexed fields if there are three or more fields, and gas usage is not particularly of concern for the events in question. If there are fewer than three fields, all of the fields should be indexed.

<details><summary>4 Found Instances</summary>


- Found in src/PoolFactory.sol [Line: 35](src/PoolFactory.sol#L35)

    ```solidity
        event PoolCreated(address tokenAddress, address poolAddress);
    ```

- Found in src/TSwapPool.sol [Line: 52](src/TSwapPool.sol#L52)

    ```solidity
        event LiquidityAdded(
    ```

- Found in src/TSwapPool.sol [Line: 57](src/TSwapPool.sol#L57)

    ```solidity
        event LiquidityRemoved(
    ```

- Found in src/TSwapPool.sol [Line: 62](src/TSwapPool.sol#L62)

    ```solidity
        event Swap(
    ```

</details>


## more informatinal is skipped now