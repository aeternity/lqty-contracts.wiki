Total tests: 924 - Completed tests: 357
----
Percentage of completed tests: 39%
----

NOTE: In superhero-loan there are some tests over the oracle so we assume PriceFeedTest.js as completed



./test/BorrowerOperationsTest.js - 175 tests

  - [x] addColl(): reverts when top-up would leave trove with ICR < MCR
  - [x] addColl(): Increases the activePool ETH and raw ether balance by correct amount
  - [x] addColl(), active Trove: adds the correct collateral amount to the Trove
  - [x] addColl(), active Trove: Trove is in sortedList before and after
  - [x] addColl(), active Trove: updates the stake and updates the total stakes
  - [x] addColl(), active Trove: applies pending rewards and updates user's L_ETH, L_LUSDDebt snapshots
  - [x] addColl(), active Trove: adds the right corrected stake after liquidations have occured
  - [x] addColl(), reverts if trove is non-existent or closed
  - [x] addColl(): can add collateral in Recovery Mode
  - [x] withdrawColl(): reverts when withdrawal would leave trove with ICR < MCR
  - [x] withdrawColl(): reverts when calling address does not have active trove
  - [x] withdrawColl(): reverts when system is in Recovery Mode
  - [x] withdrawColl(): reverts when requested ETH withdrawal is > the trove's collateral
  - [x] withdrawColl(): reverts when withdrawal would bring the user's ICR < MCR
  - [x] withdrawColl(): reverts if system is in Recovery Mode
  - [x] withdrawColl(): doesn’t allow a user to completely withdraw all collateral from their Trove (due to gas compensation)
  - [x] withdrawColl(): leaves the Trove active when the user withdraws less than all the collateral
  - [x] withdrawColl(): reduces the Trove's collateral by the correct amount
  - [x] withdrawColl(): reduces ActivePool ETH and raw ether by correct amount
  - [x] withdrawColl(): updates the stake and updates the total stakes
  - [x] withdrawColl(): sends the correct amount of ETH to the user
  - [x] withdrawColl(): applies pending rewards and updates user's L_ETH, L_LUSDDebt snapshots
  - [x] withdrawLUSD(): reverts when withdrawal would leave trove with ICR < MCR
  - [x] withdrawLUSD(): decays a non-zero base rate
  - [x] withdrawLUSD(): reverts if max fee > 100%
  - [x] withdrawLUSD(): reverts if max fee < 0.5% in Normal mode
  - [x] withdrawLUSD(): reverts if fee exceeds max fee percentage
  - [x] withdrawLUSD(): succeeds when fee is less than max fee percentage
  - [x] withdrawLUSD(): doesn't change base rate if it is already zero
  - [x] withdrawLUSD(): lastFeeOpTime doesn't update if less time than decay interval has passed since the last fee operation
  - [x] withdrawLUSD(): borrower can't grief the baseRate and stop it decaying by issuing debt at higher frequency than the decay granularity
  - [x] withdrawLUSD(): borrowing at non-zero base rate sends LUSD fee to LQTY staking contract
  - [x] withdrawLUSD(): borrowing at non-zero base records the (drawn debt + fee) on the Trove struct
  - [x] withdrawLUSD(): Borrowing at non-zero base rate increases the LQTY staking contract LUSD fees-per-unit-staked
  - [x] withdrawLUSD(): Borrowing at non-zero base rate sends requested amount to the user
  - [x] withdrawLUSD(): Borrowing at zero base rate changes LUSD fees-per-unit-staked
  - [x] withdrawLUSD(): Borrowing at zero base rate sends debt request to user
  - [x] withdrawLUSD(): reverts when calling address does not have active trove
  - [x] withdrawLUSD(): reverts when requested withdrawal amount is zero LUSD
  - [x] withdrawLUSD(): reverts when system is in Recovery Mode
  - [x] withdrawLUSD(): reverts when withdrawal would bring the trove's ICR < MCR
  - [x] withdrawLUSD(): reverts when a withdrawal would cause the TCR of the system to fall below the CCR
  - [x] withdrawLUSD(): reverts if system is in Recovery Mode
  - [x] withdrawLUSD(): increases the Trove's LUSD debt by the correct amount
  - [x] withdrawLUSD(): increases LUSD debt in ActivePool by correct amount
  - [x] withdrawLUSD(): increases user LUSDToken balance by correct amount
  - [x] repayLUSD(): reverts when repayment would leave trove with ICR < MCR
  - [x] repayLUSD(): Succeeds when it would leave trove with net debt >= minimum net debt
  - [x] repayLUSD(): reverts when it would leave trove with net debt < minimum net debt
  - [x] adjustTrove(): Reverts if repaid amount is greater than current debt
  - [x] repayLUSD(): reverts when calling address does not have active trove
  - [x] repayLUSD(): reverts when attempted repayment is > the debt of the trove
  - [x] repayLUSD(): reduces the Trove's LUSD debt by the correct amount
  - [x] repayLUSD(): decreases LUSD debt in ActivePool by correct amount
  - [x] repayLUSD(): decreases user LUSDToken balance by correct amount
  - [x] repayLUSD(): can repay debt in Recovery Mode
  - [x] repayLUSD(): Reverts if borrower has insufficient LUSD balance to cover his debt repayment
  - [x] adjustTrove(): reverts when adjustment would leave trove with ICR < MCR
  - [x] adjustTrove(): reverts if max fee < 0.5% in Normal mode
  - [x] adjustTrove(): allows max fee < 0.5% in Recovery mode
  - [x] adjustTrove(): decays a non-zero base rate
  - [x] adjustTrove(): doesn't decay a non-zero base rate when user issues 0 debt
  - [x] adjustTrove(): doesn't change base rate if it is already zero
  - [x] adjustTrove(): lastFeeOpTime doesn't update if less time than decay interval has passed since the last fee operation
  - [x] adjustTrove(): borrower can't grief the baseRate and stop it decaying by issuing debt at higher frequency than the decay granularity
  - [x] adjustTrove(): borrowing at non-zero base rate sends LUSD fee to LQTY staking contract
  - [x] adjustTrove(): borrowing at non-zero base records the (drawn debt + fee) on the Trove struct
  - [x] adjustTrove(): Borrowing at non-zero base rate increases the LQTY staking contract LUSD fees-per-unit-staked
  - [x] adjustTrove(): Borrowing at non-zero base rate sends requested amount to the user
  - [x] adjustTrove(): Borrowing at zero base rate changes LUSD balance of LQTY staking contract
  - [x] adjustTrove(): Borrowing at zero base rate changes LQTY staking contract LUSD fees-per-unit-staked
  - [x] adjustTrove(): Borrowing at zero base rate sends total requested LUSD to the user
  - [x] adjustTrove(): reverts when calling address has no active trove
  - [x] adjustTrove(): reverts in Recovery Mode when the adjustment would reduce the TCR
  - [x] adjustTrove(): collateral withdrawal reverts in Recovery Mode
  - [x] adjustTrove(): debt increase that would leave ICR < 150% reverts in Recovery Mode
  - [x] adjustTrove(): debt increase that would reduce the ICR reverts in Recovery Mode
  - [x] adjustTrove(): A trove with ICR < CCR in Recovery Mode can adjust their trove to ICR > CCR
  - [x] adjustTrove(): A trove with ICR > CCR in Recovery Mode can improve their ICR
  - [x] adjustTrove(): debt increase in Recovery Mode charges no fee
  - [x] adjustTrove(): reverts when change would cause the TCR of the system to fall below the CCR
  - [x] adjustTrove(): reverts when LUSD repaid is > debt of the trove
  - [x] adjustTrove(): reverts when attempted ETH withdrawal is >= the trove's collateral
  - [x] adjustTrove(): reverts when change would cause the ICR of the trove to fall below the MCR
  - [x] adjustTrove(): With 0 coll change, doesnt change borrower's coll or ActivePool coll
  - [x] adjustTrove(): With 0 debt change, doesnt change borrower's debt or ActivePool debt
  - [x] adjustTrove(): updates borrower's debt and coll with an increase in both
  - [x] adjustTrove(): updates borrower's debt and coll with a decrease in both
  - [x] adjustTrove(): updates borrower's  debt and coll with coll increase, debt decrease
  - [x] adjustTrove(): updates borrower's debt and coll with coll decrease, debt increase
  - [x] adjustTrove(): updates borrower's stake and totalStakes with a coll increase
  - [x] adjustTrove(): updates borrower's stake and totalStakes with a coll decrease
  - [x] adjustTrove(): changes LUSDToken balance by the requested decrease
  - [x] adjustTrove(): changes LUSDToken balance by the requested increase
  - [x] adjustTrove(): Changes the activePool ETH and raw ether balance by the requested decrease
  - [x] adjustTrove(): Changes the activePool ETH and raw ether balance by the amount of ETH sent
  - [x] adjustTrove(): Changes the LUSD debt in ActivePool by requested decrease
  - [x] adjustTrove(): Changes the LUSD debt in ActivePool by requested increase
  - [x] adjustTrove(): new coll = 0 and new debt = 0 is not allowed, as gas compensation still counts toward ICR
  - [x] adjustTrove(): Reverts if requested debt increase and amount is zero
  - [x] adjustTrove(): Reverts if requested coll withdrawal and ether is sent
  - [x] adjustTrove(): Reverts if it’s zero adjustment
  - [x] adjustTrove(): Reverts if requested coll withdrawal is greater than trove's collateral
  - [x] adjustTrove(): Reverts if borrower has insufficient LUSD balance to cover his debt repayment
  - [x] Internal _adjustTrove(): reverts when op is a withdrawal and _borrower param is not the msg.sender
  - [x] closeTrove(): reverts when it would lower the TCR below CCR
  - [x] closeTrove(): reverts when calling address does not have active trove
  - [x] closeTrove(): reverts when system is in Recovery Mode
  - [x] closeTrove(): reverts when trove is the only one in the system
  - [x] closeTrove(): reduces a Trove's collateral to zero
  - [x] closeTrove(): reduces a Trove's debt to zero
  - [x] closeTrove(): sets Trove's stake to zero
  - [x] closeTrove(): zero's the troves reward snapshots
  - [x] closeTrove(): sets trove's status to closed and removes it from sorted troves list
  - [x] closeTrove(): reduces ActivePool ETH and raw ether by correct amount
  - [x] closeTrove(): reduces ActivePool debt by correct amount
  - [x] closeTrove(): updates the the total stakes
  - [x] closeTrove(): sends the correct amount of ETH to the user
  - [x] closeTrove(): subtracts the debt of the closed Trove from the Borrower's LUSDToken balance
  - [x] closeTrove(): applies pending rewards
  - [x] closeTrove(): reverts if borrower has insufficient LUSD balance to repay his entire debt
  - [x] openTrove(): emits a TroveUpdated event with the correct collateral and debt
  - [x] openTrove(): Opens a trove with net debt >= minimum net debt
  - [x] openTrove(): reverts if net debt < minimum net debt
  - [x] openTrove(): decays a non-zero base rate
  - [x] openTrove(): doesn't change base rate if it is already zero
  - [x] openTrove(): lastFeeOpTime doesn't update if less time than decay interval has passed since the last fee operation
  - [x] openTrove(): reverts if max fee > 100%
  - [x] openTrove(): reverts if max fee < 0.5% in Normal mode
  - [x] openTrove(): allows max fee < 0.5% in Recovery Mode
  - [x] openTrove(): reverts if fee exceeds max fee percentage
  - [x] openTrove(): succeeds when fee is less than max fee percentage
  - [x] openTrove(): borrower can't grief the baseRate and stop it decaying by issuing debt at higher frequency than the decay granularity
  - [x] openTrove(): borrowing at non-zero base rate sends LUSD fee to LQTY staking contract
  - [x] openTrove(): borrowing at non-zero base records the (drawn debt + fee  + liq. reserve) on the Trove struct
  - [x] openTrove(): Borrowing at non-zero base rate increases the LQTY staking contract LUSD fees-per-unit-staked
  - [x] openTrove(): Borrowing at non-zero base rate sends requested amount to the user
  - [x] openTrove(): Borrowing at zero base rate changes the LQTY staking contract LUSD fees-per-unit-staked
  - [x] openTrove(): Borrowing at zero base rate charges minimum fee
  - [x] openTrove(): reverts when system is in Recovery Mode and ICR < CCR
  - [x] openTrove(): reverts when trove ICR < MCR
  - [x] openTrove(): reverts when opening the trove would cause the TCR of the system to fall below the CCR
  - [x] openTrove(): reverts if trove is already active
  - [x] openTrove(): Can open a trove with ICR >= CCR when system is in Recovery Mode
  - [x] openTrove(): Reverts opening a trove with min debt when system is in Recovery Mode
  - [x] openTrove(): creates a new Trove and assigns the correct collateral and debt amount
  - [x] openTrove(): adds Trove owner to TroveOwners array
  - [x] openTrove(): creates a stake and adds it to total stakes
  - [x] openTrove(): inserts Trove to Sorted Troves list
  - [x] openTrove(): Increases the activePool ETH and raw ether balance by correct amount
  - [x] openTrove(): records up-to-date initial snapshots of L_ETH and L_LUSDDebt
  - [x] openTrove(): allows a user to open a Trove, then close it, then re-open it
  - [x] openTrove(): increases the Trove's LUSD debt by the correct amount
  - [x] openTrove(): increases LUSD debt in ActivePool by the debt of the trove
  - [x] openTrove(): increases user LUSDToken balance by correct amount
  - [x] collChange = 0, debtChange = 0
  - [x] collChange = 0, debtChange is positive
  - [x] collChange = 0, debtChange is negative
  - [x] collChange is positive, debtChange is 0
  - [x] collChange is negative, debtChange is 0
  - [x] collChange is negative, debtChange is negative
  - [x] collChange is positive, debtChange is positive
  - [x] collChange is positive, debtChange is negative
  - [x] collChange is negative, debtChange is positive
  - [x] getCompositeDebt(): returns debt + gas comp
  - [x] collChange = 0, debtChange = 0
  - [x] collChange = 0, debtChange is positive
  - [x] collChange = 0, debtChange is negative
  - [x] collChange is positive, debtChange is 0
  - [x] collChange is negative, debtChange is 0
  - [x] collChange is negative, debtChange is negative
  - [x] collChange is positive, debtChange is positive
  - [x] collChange is positive, debtChange is negative
  - [x] collChange is negative, debtChange is positive
  - [x] closeTrove(): fails if owner cannot receive ETH
*************************************************************

./test/FeeArithmeticTest.js - 21 tests

  - [x] minutesPassedSinceLastFeeOp(): returns minutes passed for no time increase
  - [x] minutesPassedSinceLastFeeOp(): returns minutes passed between time of last fee operation and current block.timestamp, rounded down to nearest minutes
  - [x] decayBaseRateFromBorrowing(): returns the initial base rate for no time increase
  - [x] decayBaseRateFromBorrowing(): returns the initial base rate for less than one minute passed 
  - [x] decayBaseRateFromBorrowing(): returns correctly decayed base rate, for various durations. Initial baseRate = 0.01
  - [x] decayBaseRateFromBorrowing(): returns correctly decayed base rate, for various durations. Initial baseRate = 0.1
  - [x] decayBaseRateFromBorrowing(): returns correctly decayed base rate, for various durations. Initial baseRate = 0.34539284
  - [x] decayBaseRateFromBorrowing(): returns correctly decayed base rate, for various durations. Initial baseRate = 0.9976
  - [x] decPow(): for exponent = 0, returns 1, regardless of base
  - [x] decPow(): for exponent = 1, returns base, regardless of base
  - [x] decPow(): for base = 0, returns 0 for any exponent other than 0
  - [x] decPow(): for base = 1, returns 1 for any exponent
  - [x] decPow(): for exponent = 2, returns the square of the base
  - [x] decPow(): correct output for various bases and exponents
  - [x] decPow(): abs. error < 1e-9 for exponent = 7776000 (seconds in three months)
  - [x] decPow(): abs. error < 1e-9 for exponent = 2592000 (seconds in one month)
  - [x] decPow(): abs. error < 1e-9 for exponent = 43200 (minutes in one month)
  - [x] decPow(): abs. error < 1e-9 for exponent = 525600 (minutes in one year)
  - [x] decPow(): abs. error < 1e-9 for exponent = 2628000 (minutes in five years)
  - [x] decPow(): abs. error < 1e-9 for exponent = minutes in ten years
  - [x] decPow(): abs. error < 1e-9 for exponent = minutes in one hundred years
*************************************************************

./test/LUSDTokenTest.js - 29 tests

  - [x] balanceOf(): gets the balance of the account
  - [x] totalSupply(): gets the total supply
  - [x] name(): returns the token's name
  - [x] symbol(): returns the token's symbol
  - [x] decimal(): returns the number of decimal digits used
  - [x] allowance(): returns an account's spending allowance for another account's balance
  - [x] approve(): approves an account to spend the specified amount
  - [x] approve(): reverts when spender param is address(0)
  - [x] approve(): reverts when owner param is address(0)
  - [x] transferFrom(): successfully transfers from an account which is it approved to transfer from
  - [x] transfer(): increases the recipient's balance by the correct amount
  - [x] transfer(): reverts if amount exceeds sender's balance
  - [x] transfer(): transferring to a blacklisted address reverts
  - [x] increaseAllowance(): increases an account's allowance by the correct amount
  - [x] mint(): issues correct amount of tokens to the given address
  - [x] burn(): burns correct amount of tokens from the given address
  - [x] sendToPool(): changes balances of Stability pool and user by the correct amounts
  - [x] returnFromPool(): changes balances of Stability pool and user by the correct amounts
  - [x] transfer(): transferring to a blacklisted address reverts
  - [x] decreaseAllowance(): decreases allowance by the expected amount
  - [x] decreaseAllowance(): fails trying to decrease more than previously allowed
  - [x] version(): returns the token contract's version
  - [x] Initializes PERMIT_TYPEHASH correctly
  - [x] Initializes DOMAIN_SEPARATOR correctly
  - [x] Initial nonce for a given address is 0
  - [x] permits and emits an Approval event (replay protected)
  - [x] 0x0000000000000000000000000000000000000000
  - [x] permits(): fails with expired deadline
  - [x] permits(): fails with the wrong signature
*************************************************************

./test/PriceFeedTest.js - 114 tests

  - [x] fetchPrice before setPrice should return the default price
  - [x] should be able to fetchPrice after setPrice, output of former matching input of latter
  - [x] fetchPrice should fail on contract with no chainlink address set
  - [x] fetchPrice should fail on contract with no tellor address set
  - [x] setAddresses should fail whe called by nonOwner
  - [x] setAddresses should fail after address has already been set
  - [x] C1 Chainlink working: fetchPrice should return the correct price, taking into account the number of decimal digits on the aggregator
  - [x] C1 Chainlink breaks, Tellor working: fetchPrice should return the correct Tellor price, taking into account Tellor's 6-digit granularity
  - [x] C1 chainlinkWorking: Chainlink broken by zero latest roundId, Tellor working: switch to usingChainlinkTellorUntrusted
  - [x] C1 chainlinkWorking: Chainlink broken by zero latest roundId, Tellor working: use Tellor price
  - [x] C1 chainlinkWorking: Chainlink broken by zero timestamp, Tellor working, switch to usingChainlinkTellorUntrusted
  - [x] C1 chainlinkWorking:  Chainlink broken by zero timestamp, Tellor working, return Tellor price
  - [x] C1 chainlinkWorking: Chainlink broken by future timestamp, Tellor working, switch to usingChainlinkTellorUntrusted
  - [x] C1 chainlinkWorking: Chainlink broken by future timestamp, Tellor working, return Tellor price
  - [x] C1 chainlinkWorking: Chainlink broken by negative price, Tellor working,  switch to usingChainlinkTellorUntrusted
  - [x] C1 chainlinkWorking: Chainlink broken by negative price, Tellor working, return Tellor price
  - [x] C1 chainlinkWorking: Chainlink broken - decimals call reverted, Tellor working, switch to usingChainlinkTellorUntrusted
  - [x] C1 chainlinkWorking: Chainlink broken - decimals call reverted, Tellor working, return Tellor price
  - [x] C1 chainlinkWorking: Chainlink broken - latest round call reverted, Tellor working, switch to usingChainlinkTellorUntrusted
  - [x] C1 chainlinkWorking: latest round call reverted, Tellor working, return the Tellor price
  - [x] C1 chainlinkWorking: previous round call reverted, Tellor working, switch to usingChainlinkTellorUntrusted
  - [x] C1 chainlinkWorking: previous round call reverted, Tellor working, return Tellor Price
  - [x] C1 chainlinkWorking: Chainlink frozen, Tellor working: switch to usingTellorChainlinkFrozen
  - [x] C1 chainlinkWorking: Chainlink frozen, Tellor working: return Tellor price
  - [x] C1 chainlinkWorking: Chainlink frozen, Tellor frozen: switch to usingTellorChainlinkFrozen
  - [x] C1 chainlinkWorking: Chainlink frozen, Tellor frozen: return last good price
  - [x] C1 chainlinkWorking: Chainlink times out, Tellor broken by 0 price: switch to usingChainlinkTellorUntrusted
  - [x] C1 chainlinkWorking: Chainlink times out, Tellor broken by 0 price: return last good price
  - [x] C1 chainlinkWorking: Chainlink is out of date by <3hrs: remain chainlinkWorking
  - [x] C1 chainlinkWorking: Chainlink is out of date by <3hrs: return Chainklink price
  - [x] C1 chainlinkWorking: Chainlink price drop of >50%, switch to usingChainlinkTellorUntrusted
  - [x] C1 chainlinkWorking: Chainlink price drop of >50%, return the Tellor price
  - [x] C1 chainlinkWorking: Chainlink price drop of 50%, remain chainlinkWorking
  - [x] C1 chainlinkWorking: Chainlink price drop of 50%, return the Chainlink price
  - [x] C1 chainlinkWorking: Chainlink price drop of <50%, remain chainlinkWorking
  - [x] C1 chainlinkWorking: Chainlink price drop of <50%, return Chainlink price
  - [x] C1 chainlinkWorking: Chainlink price increase of >100%, switch to usingChainlinkTellorUntrusted
  - [x] C1 chainlinkWorking: Chainlink price increase of >100%, return Tellor price
  - [x] C1 chainlinkWorking: Chainlink price increase of 100%, remain chainlinkWorking
  - [x] C1 chainlinkWorking: Chainlink price increase of 100%, return Chainlink price
  - [x] C1 chainlinkWorking: Chainlink price increase of <100%, remain chainlinkWorking
  - [x] C1 chainlinkWorking: Chainlink price increase of <100%,  return Chainlink price
  - [x] C1 chainlinkWorking: Chainlink price drop of >50% and Tellor price matches: remain chainlinkWorking
  - [x] C1 chainlinkWorking: Chainlink price drop of >50% and Tellor price matches: return Chainlink price
  - [x] C1 chainlinkWorking: Chainlink price drop of >50% and Tellor price within 5% of Chainlink: remain chainlinkWorking
  - [x] C1 chainlinkWorking: Chainlink price drop of >50% and Tellor price within 5% of Chainlink: return Chainlink price
  - [x] C1 chainlinkWorking: Chainlink price drop of >50% and Tellor live but not within 5% of Chainlink: switch to usingChainlinkTellorUntrusted
  - [x] C1 chainlinkWorking: Chainlink price drop of >50% and Tellor live but not within 5% of Chainlink: return Tellor price
  - [x] C1 chainlinkWorking: Chainlink price drop of >50% and Tellor frozen: switch to usingChainlinkTellorUntrusted
  - [x] C1 chainlinkWorking: Chainlink price drop of >50% and Tellor frozen: return last good price
  - [x] C1 chainlinkWorking: Chainlink price drop of >50% and Tellor is broken by 0 price: switch to bothOracleSuspect
  - [x] C1 chainlinkWorking: Chainlink price drop of >50% and Tellor is broken by 0 price: return last good price
  - [x] C1 chainlinkWorking: Chainlink price drop of >50% and Tellor is broken by 0 timestamp: switch to bothOracleSuspect
  - [x] C1 chainlinkWorking: Chainlink price drop of >50% and Tellor is broken by 0 timestamp: return last good price
  - [x] C1 chainlinkWorking: Chainlink price drop of >50% and Tellor is broken by future timestamp: Pricefeed switches to bothOracleSuspect
  - [x] C1 chainlinkWorking: Chainlink price drop of >50% and Tellor is broken by future timestamp: return last good price
  - [x] C1 chainlinkWorking: Chainlink is working and Tellor is working - remain on chainlinkWorking
  - [x] C1 chainlinkWorking: Chainlink is working and Tellor is working - return Chainlink price
  - [x] C1 chainlinkWorking: Chainlink is working and Tellor freezes - remain on chainlinkWorking
  - [x] C1 chainlinkWorking: Chainlink is working and Tellor freezes - return Chainlink price
  - [x] C1 chainlinkWorking: Chainlink is working and Tellor breaks: switch to usingChainlinkTellorUntrusted
  - [x] C1 chainlinkWorking: Chainlink is working and Tellor breaks: return Chainlink price
  - [x] C2 usingTellorChainlinkUntrusted: Tellor breaks by zero price: switch to bothOraclesSuspect
  - [x] C2 usingTellorChainlinkUntrusted: Tellor breaks by zero price: return last good price
  - [x] C2 usingTellorChainlinkUntrusted: Tellor breaks by call reverted: switch to bothOraclesSuspect
  - [x] C2 usingTellorChainlinkUntrusted: Tellor breaks by call reverted: return last good price
  - [x] C2 usingTellorChainlinkUntrusted: Tellor breaks by zero timestamp: switch to bothOraclesSuspect
  - [x] C2 usingTellorChainlinkUntrusted: Tellor breaks by zero timestamp: return last good price
  - [x] C2 usingTellorChainlinkUntrusted: Tellor freezes - remain usingChainlinkTellorUntrusted
  - [x] C2 usingTellorChainlinkUntrusted: Tellor freezes - return last good price
  - [x] C2 usingTellorChainlinkUntrusted: both Tellor and Chainlink are live and <= 5% price difference - switch to chainlinkWorking
  - [x] C2 usingTellorChainlinkUntrusted: both Tellor and Chainlink are live and <= 5% price difference - return Chainlink price
  - [x] C2 usingTellorChainlinkUntrusted: both Tellor and Chainlink are live and > 5% price difference - remain usingChainlinkTellorUntrusted
  - [x] C2 usingTellorChainlinkUntrusted: both Tellor and Chainlink are live and > 5% price difference - return Tellor price
  - [x] C3 bothOraclesUntrusted: both Tellor and Chainlink are live and > 5% price difference remain bothOraclesSuspect
  - [x] C3 bothOraclesUntrusted: both Tellor and Chainlink are live and > 5% price difference, return last good price
  - [x] C3 bothOraclesUntrusted: both Tellor and Chainlink are live and <= 5% price difference, switch to chainlinkWorking
  - [x] C3 bothOraclesUntrusted: both Tellor and Chainlink are live and <= 5% price difference, return Chainlink price
  - [x] C4 usingTellorChainlinkFrozen: when both Chainlink and Tellor break, switch to bothOraclesSuspect
  - [x] C4 usingTellorChainlinkFrozen: when both Chainlink and Tellor break, return last good price
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink breaks and Tellor freezes, switch to usingChainlinkTellorUntrusted
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink breaks and Tellor freezes, return last good price
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink breaks and Tellor live, switch to usingChainlinkTellorUntrusted
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink breaks and Tellor live, return Tellor price
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink is live and Tellor is live with <5% price difference, switch back to chainlinkWorking
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink is live and Tellor is live with <5% price difference, return Chainlink current price
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink is live and Tellor is live with >5% price difference, switch back to usingChainlinkTellorUntrusted
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink is live and Tellor is live with >5% price difference, return Chainlink current price
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink is live and Tellor is live with similar price, switch back to chainlinkWorking
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink is live and Tellor is live with similar price, return Chainlink current price
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink is live and Tellor breaks, switch to usingChainlinkTellorUntrusted
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink is live and Tellor breaks, return Chainlink current price
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink still frozen and Tellor breaks, switch to usingChainlinkTellorUntrusted
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink still frozen and Tellor broken, return last good price
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink still frozen and Tellor live, remain usingTellorChainlinkFrozen
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink still frozen and Tellor live, return Tellor price
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink still frozen and Tellor freezes, remain usingTellorChainlinkFrozen
  - [x] C4 usingTellorChainlinkFrozen: when Chainlink still frozen and Tellor freezes, return last good price
  - [x] C5 usingChainlinkTellorUntrusted: when Chainlink is live and Tellor price >5% - no status change
  - [x] C5 usingChainlinkTellorUntrusted: when Chainlink is live and Tellor price >5% - return Chainlink price
  - [x] C5 usingChainlinkTellorUntrusted: when Chainlink is live and Tellor price within <5%, switch to chainlinkWorking
  - [x] C5 usingChainlinkTellorUntrusted: when Chainlink is live, Tellor price not within 5%, return Chainlink price
  - [x] C5 usingChainlinkTellorUntrusted: when Chainlink is live, <50% price deviation from previous, Tellor price not within 5%, remain on usingChainlinkTellorUntrusted
  - [x] C5 usingChainlinkTellorUntrusted: when Chainlink is live, <50% price deviation from previous, Tellor price not within 5%, return Chainlink price
  - [x] C5 usingChainlinkTellorUntrusted: when Chainlink is live, >50% price deviation from previous, Tellor price not within 5%, remain on usingChainlinkTellorUntrusted
  - [x] C5 usingChainlinkTellorUntrusted: when Chainlink is live, >50% price deviation from previous,  Tellor price not within 5%, return Chainlink price
  - [x] C5 usingChainlinkTellorUntrusted: when Chainlink is live, <50% price deviation from previous, and Tellor is frozen, remain on usingChainlinkTellorUntrusted
  - [x] C5 usingChainlinkTellorUntrusted: when Chainlink is live, <50% price deviation from previous, Tellor is frozen, return Chainlink price
  - [x] C5 usingChainlinkTellorUntrusted: when Chainlink is live, >50% price deviation from previous, Tellor is frozen, remain on usingChainlinkTellorUntrusted
  - [x] C5 usingChainlinkTellorUntrusted: when Chainlink is live, >50% price deviation from previous, Tellor is frozen, return Chainlink price
  - [x] C5 usingChainlinkTellorUntrusted: when Chainlink frozen, remain on usingChainlinkTellorUntrusted
  - [x] C5 usingChainlinkTellorUntrusted: when Chainlink frozen, return last good price
  - [x] C5 usingChainlinkTellorUntrusted: when Chainlink breaks too, switch to bothOraclesSuspect
  - [x] C5 usingChainlinkTellorUntrusted: Chainlink breaks too, return last good price
*************************************************************

./test/SortedTrovesTest.js - 18 tests

  - [x] contains(): returns true for addresses that have opened troves
  - [x] contains(): returns false for addresses that have not opened troves
  - [x] contains(): returns false for addresses that opened and then closed a trove
  - [x] contains(): returns true for addresses that opened, closed and then re-opened a trove
  - [x] contains(): returns false when there are no troves in the system
  - [x] contains(): true when list size is 1 and the trove the only one in system
  - [x] contains(): false when list size is 1 and trove is not in the system
  - [x] getMaxSize(): Returns the maximum list size
  - [x] Finds the correct insert position given two addresses that loosely bound the correct position
  - [x] setParams(): reverts if size is zero
  - [x] insert(): fails if list is full
  - [x] insert(): fails if list already contains the node
  - [x] insert(): fails if id is zero
  - [x] insert(): fails if NICR is zero
  - [x] remove(): fails if id is not in the list
  - [x] reInsert(): fails if list doesn’t contain the node
  - [x] reInsert(): fails if new NICR is zero
  - [x] findInsertPosition(): No prevId for hint - ascend list starting from nextId, result is after the tail
*************************************************************

./test/AccessControlTest.js - 34 tests

  - [ ] moveETHGainToTrove(): reverts when called by an account that is not StabilityPool
  - [ ] applyPendingRewards(): reverts when called by an account that is not BorrowerOperations
  - [ ] updateRewardSnapshots(): reverts when called by an account that is not BorrowerOperations
  - [ ] removeStake(): reverts when called by an account that is not BorrowerOperations
  - [ ] updateStakeAndTotalStakes(): reverts when called by an account that is not BorrowerOperations
  - [ ] closeTrove(): reverts when called by an account that is not BorrowerOperations
  - [ ] addTroveOwnerToArray(): reverts when called by an account that is not BorrowerOperations
  - [ ] setTroveStatus(): reverts when called by an account that is not BorrowerOperations
  - [ ] increaseTroveColl(): reverts when called by an account that is not BorrowerOperations
  - [ ] decreaseTroveColl(): reverts when called by an account that is not BorrowerOperations
  - [ ] increaseTroveDebt(): reverts when called by an account that is not BorrowerOperations
  - [ ] decreaseTroveDebt(): reverts when called by an account that is not BorrowerOperations
  - [ ] sendETH(): reverts when called by an account that is not BO nor TroveM nor SP
  - [ ] increaseLUSDDebt(): reverts when called by an account that is not BO nor TroveM
  - [ ] decreaseLUSDDebt(): reverts when called by an account that is not BO nor TroveM nor SP
  - [ ] fallback(): reverts when called by an account that is not Borrower Operations nor Default Pool
  - [ ] sendETHToActivePool(): reverts when called by an account that is not TroveManager
  - [ ] increaseLUSDDebt(): reverts when called by an account that is not TroveManager
  - [ ] decreaseLUSD(): reverts when called by an account that is not TroveManager
  - [ ] fallback(): reverts when called by an account that is not the Active Pool
  - [ ] offset(): reverts when called by an account that is not TroveManager
  - [ ] fallback(): reverts when called by an account that is not the Active Pool
  - [ ] mint(): reverts when called by an account that is not BorrowerOperations
  - [ ] burn(): reverts when called by an account that is not BO nor TroveM nor SP
  - [ ] sendToPool(): reverts when called by an account that is not StabilityPool
  - [ ] returnFromPool(): reverts when called by an account that is not TroveManager nor StabilityPool
  - [ ] insert(): reverts when called by an account that is not BorrowerOps or TroveM
  - [ ] remove(): reverts when called by an account that is not TroveManager
  - [ ] reinsert(): reverts when called by an account that is neither BorrowerOps nor TroveManager
  - [ ] withdrawLQTY(): reverts when caller is not beneficiary
  - [ ] increaseF_LUSD(): reverts when caller is not TroveManager
  - [ ] sendToLQTYStaking(): reverts when caller is not the LQTYSstaking
  - [ ] sendLQTY(): reverts when caller is not the StabilityPool
  - [ ] issueLQTY(): reverts when caller is not the StabilityPool
*************************************************************

./test/CollSurplusPool.js - 6 tests

  - [ ] CollSurplusPool::getETH(): Returns the ETH balance of the CollSurplusPool after redemption
  - [ ] CollSurplusPool: claimColl(): Reverts if caller is not Borrower Operations
  - [ ] CollSurplusPool: claimColl(): Reverts if nothing to claim
  - [ ] CollSurplusPool: claimColl(): Reverts if owner cannot receive ETH surplus
  - [ ] CollSurplusPool: reverts trying to send ETH to it
  - [ ] CollSurplusPool: accountSurplus: reverts if caller is not Trove Manager
*************************************************************

./test/ConnectContractsTest.js - 37 tests

  - [ ] Sets the correct PriceFeed address in TroveManager
  - [ ] Sets the correct LUSDToken address in TroveManager
  - [ ] Sets the correct SortedTroves address in TroveManager
  - [ ] Sets the correct BorrowerOperations address in TroveManager
  - [ ] Sets the correct ActivePool address in TroveManager
  - [ ] Sets the correct DefaultPool address in TroveManager
  - [ ] Sets the correct StabilityPool address in TroveManager
  - [ ] Sets the correct LQTYStaking address in TroveManager
  - [ ] Sets the correct StabilityPool address in ActivePool
  - [ ] Sets the correct DefaultPool address in ActivePool
  - [ ] Sets the correct BorrowerOperations address in ActivePool
  - [ ] Sets the correct TroveManager address in ActivePool
  - [ ] Sets the correct ActivePool address in StabilityPool
  - [ ] Sets the correct BorrowerOperations address in StabilityPool
  - [ ] Sets the correct LUSDToken address in StabilityPool
  - [ ] Sets the correct TroveManager address in StabilityPool
  - [ ] Sets the correct TroveManager address in DefaultPool
  - [ ] Sets the correct ActivePool address in DefaultPool
  - [ ] Sets the correct TroveManager address in SortedTroves
  - [ ] Sets the correct BorrowerOperations address in SortedTroves
  - [ ] Sets the correct TroveManager address in BorrowerOperations
  - [ ] Sets the correct PriceFeed address in BorrowerOperations
  - [ ] Sets the correct SortedTroves address in BorrowerOperations
  - [ ] Sets the correct ActivePool address in BorrowerOperations
  - [ ] Sets the correct DefaultPool address in BorrowerOperations
  - [ ] Sets the correct LQTYStaking address in BorrowerOperations
  - [ ] Sets the correct LQTYToken address in LQTYStaking
  - [ ] Sets the correct ActivePool address in LQTYStaking
  - [ ] Sets the correct ActivePool address in LQTYStaking
  - [ ] Sets the correct ActivePool address in LQTYStaking
  - [ ] Sets the correct BorrowerOperations address in LQTYStaking
  - [ ] Sets the correct CommunityIssuance address in LQTYToken
  - [ ] Sets the correct LQTYStaking address in LQTYToken
  - [ ] Sets the correct LockupContractFactory address in LQTYToken
  - [ ] Sets the correct LQTYToken address in LockupContractFactory
  - [ ] Sets the correct LQTYToken address in CommunityIssuance
  - [ ] Sets the correct StabilityPool address in CommunityIssuance
*************************************************************

./test/DefaultPoolTest.js - 1 tests

  - [ ] sendETHToActivePool(): fails if receiver cannot receive ETH
*************************************************************

./test/GasCompensationTest.js - 21 tests

  - [ ] _getCollGasCompensation(): returns the 0.5% of collaterall if it is < $10 in value
  - [ ] _getCollGasCompensation(): returns 0.5% of collaterall when 0.5% of collateral < $10 in value
  - [ ] getCollGasCompensation(): returns 0.5% of collaterall when 0.5% of collateral = $10 in value
  - [ ] getCollGasCompensation(): returns 0.5% of collaterall when 0.5% of collateral = $10 in value
  - [ ] _getCompositeDebt(): returns (debt + 50) when collateral < $10 in value
  - [ ] getCompositeDebt(): returns (debt + 50) collateral = $10 in value
  - [ ] getCompositeDebt(): returns (debt + 50) when 0.5% of collateral > $10 in value
  - [ ] getCurrentICR(): Incorporates virtual debt, and returns the correct ICR for new troves
  - [ ] Gas compensation from pool-offset liquidations. All collateral paid as compensation
  - [ ] gas compensation from pool-offset liquidations: 0.5% collateral < $10 in value. Compensates $10 worth of collateral, liquidates the remainder
  - [ ] gas compensation from pool-offset liquidations: 0.5% collateral > $10 in value. Compensates 0.5% of  collateral, liquidates the remainder
  - [ ] Gas compensation from pool-offset liquidations. Liquidation event emits the correct gas compensation and total liquidated coll and debt
  - [ ] gas compensation from pool-offset liquidations. Liquidation event emits the correct gas compensation and total liquidated coll and debt
  - [ ] gas compensation from pool-offset liquidations: 0.5% collateral > $10 in value. Liquidation event emits the correct gas compensation and total liquidated coll and debt
  - [ ] liquidateTroves(): full offset.  Compensates the correct amount, and liquidates the remainder
  - [ ] liquidateTroves(): full redistribution. Compensates the correct amount, and liquidates the remainder
  - [ ] liquidateTroves(): full offset. Liquidation event emits the correct gas compensation and total liquidated coll and debt
  - [ ] liquidateTroves(): full redistribution. Liquidation event emits the correct gas compensation and total liquidated coll and debt
  - [ ] Trove ordering: same collateral, decreasing debt. Price successively increases. Troves should maintain ordering by ICR
  - [ ] Trove ordering: increasing collateral, constant debt. Price successively increases. Troves should maintain ordering by ICR
  - [ ] Trove ordering: Constant raw collateral ratio (excluding virtual debt). Price successively increases. Troves should maintain ordering by ICR
*************************************************************

./test/GrowthTokenTest.js - 27 tests

  - [ ] balanceOf(): gets the balance of the account
  - [ ] totalSupply(): gets the total supply
  - [ ] name(): returns the token's name
  - [ ] symbol(): returns the token's symbol
  - [ ] version(): returns the token contract's version
  - [ ] decimal(): returns the number of decimal digits used
  - [ ] allowance(): returns an account's spending allowance for another account's balance
  - [ ] approve(): approves an account to spend the specified ammount
  - [ ] approve(): reverts when spender param is address(0)
  - [ ] approve(): reverts when owner param is address(0)
  - [ ] transferFrom(): successfully transfers from an account which it is approved to transfer from
  - [ ] transfer(): increases the recipient's balance by the correct amount
  - [ ] transfer(): reverts when amount exceeds sender's balance
  - [ ] transfer(): transfer to a blacklisted address reverts
  - [ ] transfer(): transfer to or from the zero-address reverts
  - [ ] mint(): issues correct amount of tokens to the given address
  - [ ] mint(): reverts when beneficiary is address(0)
  - [ ] increaseAllowance(): increases an account's allowance by the correct amount
  - [ ] decreaseAllowance(): decreases an account's allowance by the correct amount
  - [ ] sendToLQTYStaking(): changes balances of LQTYStaking and calling account by the correct amounts
  - [ ] Initializes PERMIT_TYPEHASH correctly
  - [ ] Initializes DOMAIN_SEPARATOR correctly
  - [ ] Initial nonce for a given address is 0
  - [ ] permit(): permits and emits an Approval event (replay protected)
  - [ ] 0x0000000000000000000000000000000000000000
  - [ ] permit(): fails with expired deadline
  - [ ] permit(): fails with the wrong signature
*************************************************************

./test/HintHelpers_getApproxHintTest.js - 6 tests

  - [ ] setup: makes accounts with nominal ICRs increasing by 1% consecutively
  - [ ] getApproxHint(): returns the address of a Trove within sqrt(length) positions of the correct insert position
  - [ ] getApproxHint(): for 100 random CRs, returns the address of a Trove within sqrt(length) positions of the correct insert position
  - [ ] getApproxHint(): returns the head of the list if the CR is the max uint256 value
  - [ ] getApproxHint(): returns the tail of the list if the CR is lower than ICR of any Trove
  - [ ] computeNominalCR()
*************************************************************

./test/LiquityMathTest.js - 3 tests

  - [ ] max works if a > b
  - [ ] max works if a = b
  - [ ] max works if a < b
*************************************************************

./test/LiquitySafeMath128Test.js - 2 tests

  - [ ] add(): reverts if overflows
  - [ ] sub(): reverts if underflows
*************************************************************

./test/LQTYIssuanceArithmeticTest.js - 29 tests

  - [ ] getCumulativeIssuanceFraction(): fraction doesn't increase if less than a minute has passed
  - [ ] Cumulative issuance fraction is 0.0000013 after a minute
  - [ ] Cumulative issuance fraction is 0.000079 after an hour
  - [ ] Cumulative issuance fraction is 0.0019 after a day
  - [ ] Cumulative issuance fraction is 0.013 after a week
  - [ ] Cumulative issuance fraction is 0.055 after a month
  - [ ] Cumulative issuance fraction is 0.16 after 3 months
  - [ ] Cumulative issuance fraction is 0.29 after 6 months
  - [ ] Cumulative issuance fraction is 0.5 after a year
  - [ ] Cumulative issuance fraction is 0.75 after 2 years
  - [ ] Cumulative issuance fraction is 0.875 after 3 years
  - [ ] Cumulative issuance fraction is 0.9375 after 4 years
  - [ ] Cumulative issuance fraction is 0.999 after 10 years
  - [ ] Cumulative issuance fraction is 0.999999 after 20 years
  - [ ] Cumulative issuance fraction is 0.999999999 after 30 years
  - [ ] Total LQTY tokens issued is 42.20 after a minute
  - [ ] Total LQTY tokens issued is 2,531.94 after an hour
  - [ ] Total LQTY tokens issued is 60,711.40 after a day
  - [ ] Total LQTY tokens issued is 422,568.60 after a week
  - [ ] Total LQTY tokens issued is 1,772,113.21 after a month
  - [ ] Total LQTY tokens issued is 5,027,363.22 after 3 months
  - [ ] Total LQTY tokens issued is 9,264,902.04 after 6 months
  - [ ] Total LQTY tokens issued is 16,000,000 after a year
  - [ ] Total LQTY tokens issued is 24,000,000 after 2 years
  - [ ] Total LQTY tokens issued is 28,000,000 after 3 years
  - [ ] Total LQTY tokens issued is 30,000,000 after 4 years
  - [ ] Total LQTY tokens issued is 31,968,750 after 10 years
  - [ ] Total LQTY tokens issued is 31,999,969.48 after 20 years
  - [ ] Total LQTY tokens issued is 31,999,999.97 after 30 years
*************************************************************

./test/LQTYStakingFeeRewardsTest.js - 14 tests

  - [ ] stake(): reverts if amount is zero
  - [ ] ETH fee per LQTY staked increases when a redemption fee is triggered and totalStakes > 0
  - [ ] ETH fee per LQTY staked doesn't change when a redemption fee is triggered and totalStakes == 0
  - [ ] LUSD fee per LQTY staked increases when a redemption fee is triggered and totalStakes > 0
  - [ ] LUSD fee per LQTY staked doesn't change when a redemption fee is triggered and totalStakes == 0
  - [ ] LQTY Staking: A single staker earns all ETH and LQTY fees that occur
  - [ ] stake(): Top-up sends out all accumulated ETH and LUSD gains to the staker
  - [ ] getPendingETHGain(): Returns the staker's correct pending ETH gain
  - [ ] getPendingLUSDGain(): Returns the staker's correct pending LUSD gain
  - [ ] LQTY Staking: Multiple stakers earn the correct share of all ETH and LQTY fees, based on their stake size
  - [ ] unstake(): reverts if caller has ETH gains and can't receive ETH
  - [ ] receive(): reverts when it receives ETH from an address that is not the Active Pool
  - [ ] unstake(): reverts if user has no stake
  - [ ] Test requireCallerIsTroveManager
*************************************************************

./test/OwnershipTest.js - 9 tests

  - [ ] setAddresses(): reverts when called by non-owner, with wrong addresses, or twice
  - [ ] setAddresses(): reverts when called by non-owner, with wrong addresses, or twice
  - [ ] setAddresses(): reverts when called by non-owner, with wrong addresses, or twice
  - [ ] setAddresses(): reverts when called by non-owner, with wrong addresses, or twice
  - [ ] setAddresses(): reverts when called by non-owner, with wrong addresses, or twice
  - [ ] setParams(): reverts when called by non-owner, with wrong addresses, or twice
  - [ ] setAddresses(): reverts when called by non-owner, with wrong addresses, or twice
  - [ ] setAddresses(): reverts when called by non-owner, with wrong addresses, or twice
  - [ ] setLQTYAddress(): reverts when called by non-owner, with wrong address, or twice
*************************************************************

./test/PoolsTest.js - 12 tests

  - [ ] getETH(): gets the recorded ETH balance
  - [ ] getTotalLUSDDeposits(): gets the recorded LUSD balance
  - [ ] getETH(): gets the recorded ETH balance
  - [ ] getLUSDDebt(): gets the recorded LUSD balance
  - [ ] increaseLUSD(): increases the recorded LUSD balance by the correct amount
  - [ ] decreaseLUSD(): decreases the recorded LUSD balance by the correct amount
  - [ ] sendETH(): decreases the recorded ETH balance by the correct amount
  - [ ] getETH(): gets the recorded LUSD balance
  - [ ] getLUSDDebt(): gets the recorded LUSD balance
  - [ ] increaseLUSD(): increases the recorded LUSD balance by the correct amount
  - [ ] decreaseLUSD(): decreases the recorded LUSD balance by the correct amount
  - [ ] sendETHToActivePool(): decreases the recorded ETH balance by the correct amount
*************************************************************

./test/ProxyBorrowerWrappersScript.js - 12 tests

  - [ ] proxy owner can recover ETH
  - [ ] non proxy owner cannot recover ETH
  - [ ] claimCollateralAndOpenTrove(): reverts if nothing to claim
  - [ ] claimCollateralAndOpenTrove(): without sending any value
  - [ ] claimCollateralAndOpenTrove(): sending value in the transaction
  - [ ] claimSPRewardsAndRecycle(): only owner can call it
  - [ ] claimSPRewardsAndRecycle():
  - [ ] claimStakingGainsAndRecycle(): only owner can call it
  - [ ] claimStakingGainsAndRecycle(): reverts if user has no trove
  - [ ] claimStakingGainsAndRecycle(): with only ETH gain
  - [ ] claimStakingGainsAndRecycle(): with only LUSD gain
  - [ ] claimStakingGainsAndRecycle(): with both ETH and LUSD gains
*************************************************************

./test/StabilityPool_LQTYIssuanceTest.js - 11 tests

  - [ ] liquidation < 1 minute after a deposit does not change totalLQTYIssued
  - [ ] withdrawFromSP(): reward term G does not update when no LQTY is issued
  - [ ] withdrawFromSP(): Depositors with equal initial deposit withdraw correct LQTY gain. No liquidations. No front end.
  - [ ] withdrawFromSP(): Depositors with varying initial deposit withdraw correct LQTY gain. No liquidations. No front end.
  - [ ] withdrawFromSP(): Depositors with varying initial deposit withdraw correct LQTY gain. No liquidations. No front end.
  - [ ] withdrawFromSP(): Depositor withdraws correct LQTY gain after serial pool-emptying liquidations. No front-ends.
  - [ ] LQTY issuance for a given period is not obtainable if the SP was empty during the period
  - [ ] withdrawFromSP(): Several deposits of 100 LUSD span one scale factor change. Depositors withdraw correct LQTY gains
  - [ ] withdrawFromSP(): Depositors with equal initial deposit withdraw correct LQTY gain. No liquidations. Front ends and kickback rates.
  - [ ] withdrawFromSP(): Depositors with varying initial deposit withdraw correct LQTY gain. Front ends and kickback rates
  - [ ] withdrawFromSP(): Several deposits of 10k LUSD span one scale factor change. Depositors withdraw correct LQTY gains
*************************************************************

./test/StabilityPool_SPWithdrawalTest.js - 29 tests

  - [ ] withdrawFromSP(): Depositors with equal initial deposit withdraw correct compounded deposit and ETH Gain after one liquidation
  - [ ] withdrawFromSP(): Depositors with equal initial deposit withdraw correct compounded deposit and ETH Gain after two identical liquidations
  - [ ] withdrawFromSP():  Depositors with equal initial deposit withdraw correct compounded deposit and ETH Gain after three identical liquidations
  - [ ] withdrawFromSP(): Depositors with equal initial deposit withdraw correct compounded deposit and ETH Gain after two liquidations of increasing LUSD
  - [ ] withdrawFromSP(): Depositors with equal initial deposit withdraw correct compounded deposit and ETH Gain after three liquidations of increasing LUSD
  - [ ] withdrawFromSP(): Depositors with varying deposits withdraw correct compounded deposit and ETH Gain after two identical liquidations
  - [ ] withdrawFromSP(): Depositors with varying deposits withdraw correct compounded deposit and ETH Gain after three identical liquidations
  - [ ] withdrawFromSP(): Depositors with varying deposits withdraw correct compounded deposit and ETH Gain after three varying liquidations
  - [ ] withdrawFromSP(): A, B, C Deposit -> 2 liquidations -> D deposits -> 1 liquidation. All deposits and liquidations = 100 LUSD.  A, B, C, D withdraw correct LUSD deposit and ETH Gain
  - [ ] withdrawFromSP(): A, B, C Deposit -> 2 liquidations -> D deposits -> 2 liquidations. All deposits and liquidations = 100 LUSD.  A, B, C, D withdraw correct LUSD deposit and ETH Gain
  - [ ] withdrawFromSP(): A, B, C Deposit -> 2 liquidations -> D deposits -> 2 liquidations. Various deposit and liquidation vals.  A, B, C, D withdraw correct LUSD deposit and ETH Gain
  - [ ] withdrawFromSP(): A, B, C, D deposit -> 2 liquidations -> D withdraws -> 2 liquidations. All deposits and liquidations = 100 LUSD.  A, B, C, D withdraw correct LUSD deposit and ETH Gain
  - [ ] withdrawFromSP(): A, B, C, D deposit -> 2 liquidations -> D withdraws -> 2 liquidations. Various deposit and liquidation vals. A, B, C, D withdraw correct LUSD deposit and ETH Gain
  - [ ] withdrawFromSP(): A, B, D deposit -> 2 liquidations -> C makes deposit -> 1 liquidation -> D withdraws -> 1 liquidation. All deposits: 100 LUSD. Liquidations: 100,100,100,50.  A, B, C, D withdraw correct LUSD deposit and ETH Gain
  - [ ] withdrawFromSP(): Depositor withdraws correct compounded deposit after liquidation empties the pool
  - [ ] withdrawFromSP(): Pool-emptying liquidation increases epoch by one, resets scaleFactor to 0, and resets P to 1e18
  - [ ] withdrawFromSP(): Depositors withdraw correct compounded deposit after liquidation empties the pool
  - [ ] withdrawFromSP(): single deposit fully offset. After subsequent liquidations, depositor withdraws 0 deposit and *only* the ETH Gain from one liquidation
  - [ ] withdrawFromSP(): Depositor withdraws correct compounded deposit after liquidation empties the pool
  - [ ] withdrawFromSP(): deposit spans one scale factor change: Single depositor withdraws correct compounded deposit and ETH Gain after one liquidation
  - [ ] withdrawFromSP(): Several deposits of varying amounts span one scale factor change. Depositors withdraw correct compounded deposit and ETH Gain after one liquidation
  - [ ] withdrawFromSP(): deposit spans one scale factor change: Single depositor withdraws correct compounded deposit and ETH Gain after one liquidation
  - [ ] withdrawFromSP(): Several deposits of varying amounts span one scale factor change. Depositors withdraws correct compounded deposit and ETH Gain after one liquidation
  - [ ] withdrawFromSP(): Deposit that decreases to less than 1e-9 of it's original value is reduced to 0
  - [ ] withdrawFromSP(): Several deposits of 10000 LUSD span one scale factor change. Depositors withdraws correct compounded deposit and ETH Gain after one liquidation
  - [ ] withdrawFromSP(): 2 depositors can withdraw after each receiving half of a pool-emptying liquidation
  - [ ] withdrawFromSP(): Depositor's ETH gain stops increasing after two scale changes
  - [ ] withdrawFromSP(): Large liquidated coll/debt, deposits and ETH price
  - [ ] withdrawFromSP(): Small liquidated coll/debt, large deposits and ETH price
*************************************************************

./test/StabilityPool_SPWithdrawalToCDPTest.js - 28 tests

  - [ ] withdrawETHGainToTrove(): Depositors with equal initial deposit withdraw correct compounded deposit and ETH Gain after one liquidation
  - [ ] withdrawETHGainToTrove(): Depositors with equal initial deposit withdraw correct compounded deposit and ETH Gain after two identical liquidations
  - [ ] withdrawETHGainToTrove():  Depositors with equal initial deposit withdraw correct compounded deposit and ETH Gain after three identical liquidations
  - [ ] withdrawETHGainToTrove(): Depositors with equal initial deposit withdraw correct compounded deposit and ETH Gain after two liquidations of increasing LUSD
  - [ ] withdrawETHGainToTrove(): Depositors with equal initial deposit withdraw correct compounded deposit and ETH Gain after three liquidations of increasing LUSD
  - [ ] withdrawETHGainToTrove(): Depositors with varying deposits withdraw correct compounded deposit and ETH Gain after two identical liquidations
  - [ ] withdrawETHGainToTrove(): Depositors with varying deposits withdraw correct compounded deposit and ETH Gain after three identical liquidations
  - [ ] withdrawETHGainToTrove(): Depositors with varying deposits withdraw correct compounded deposit and ETH Gain after three varying liquidations
  - [ ] withdrawETHGainToTrove(): A, B, C Deposit -> 2 liquidations -> D deposits -> 1 liquidation. All deposits and liquidations = 100 LUSD.  A, B, C, D withdraw correct LUSD deposit and ETH Gain
  - [ ] withdrawETHGainToTrove(): A, B, C Deposit -> 2 liquidations -> D deposits -> 2 liquidations. All deposits and liquidations = 100 LUSD.  A, B, C, D withdraw correct LUSD deposit and ETH Gain
  - [ ] withdrawETHGainToTrove(): A, B, C Deposit -> 2 liquidations -> D deposits -> 2 liquidations. Various deposit and liquidation vals.  A, B, C, D withdraw correct LUSD deposit and ETH Gain
  - [ ] withdrawETHGainToTrove(): A, B, C, D deposit -> 2 liquidations -> D withdraws -> 2 liquidations. All deposits and liquidations = 100 LUSD.  A, B, C, D withdraw correct LUSD deposit and ETH Gain
  - [ ] withdrawETHGainToTrove(): A, B, C, D deposit -> 2 liquidations -> D withdraws -> 2 liquidations. Various deposit and liquidation vals. A, B, C, D withdraw correct LUSD deposit and ETH Gain
  - [ ] withdrawETHGainToTrove(): A, B, D deposit -> 2 liquidations -> C makes deposit -> 1 liquidation -> D withdraws -> 1 liquidation. All deposits: 100 LUSD. Liquidations: 100,100,100,50.  A, B, C, D withdraw correct LUSD deposit and ETH Gain
  - [ ] withdrawETHGainToTrove(): Depositor withdraws correct compounded deposit after liquidation empties the pool
  - [ ] withdrawETHGainToTrove(): Pool-emptying liquidation increases epoch by one, resets scaleFactor to 0, and resets P to 1e18
  - [ ] withdrawETHGainToTrove(): Depositors withdraw correct compounded deposit after liquidation empties the pool
  - [ ] withdrawETHGainToTrove(): single deposit fully offset. After subsequent liquidations, depositor withdraws 0 deposit and *only* the ETH Gain from one liquidation
  - [ ] withdrawETHGainToTrove(): Depositor withdraws correct compounded deposit after liquidation empties the pool
  - [ ] withdrawETHGainToTrove(): deposit spans one scale factor change: Single depositor withdraws correct compounded deposit and ETH Gain after one liquidation
  - [ ] withdrawETHGainToTrove(): Several deposits of varying amounts span one scale factor change. Depositors withdraw correct compounded deposit and ETH Gain after one liquidation
  - [ ] withdrawETHGainToTrove(): deposit spans one scale factor change: Single depositor withdraws correct compounded deposit and ETH Gain after one liquidation
  - [ ] withdrawETHGainToTrove(): Several deposits of varying amounts span one scale factor change. Depositors withdraws correct compounded deposit and ETH Gain after one liquidation
  - [ ] withdrawETHGainToTrove(): Deposit that decreases to less than 1e-9 of it's original value is reduced to 0
  - [ ] withdrawETHGainToTrove(): Several deposits of 10000 LUSD span one scale factor change. Depositors withdraws correct compounded deposit and ETH Gain after one liquidation
  - [ ] withdrawETHGainToTrove(): 2 depositors can withdraw after each receiving half of a pool-emptying liquidation
  - [ ] withdrawETHGainToTrove(): Large liquidated coll/debt, deposits and ETH price
  - [ ] withdrawETHGainToTrove(): Small liquidated coll/debt, large deposits and ETH price
*************************************************************

./test/StabilityPoolTest.js - 83 tests

  - [ ] provideToSP(): increases the Stability Pool LUSD balance
  - [ ] provideToSP(): updates the user's deposit record in StabilityPool
  - [ ] provideToSP(): reduces the user's LUSD balance by the correct amount
  - [ ] provideToSP(): increases totalLUSDDeposits by correct amount
  - [ ] provideToSP(): Correctly updates user snapshots of accumulated rewards per unit staked
  - [ ] provideToSP(), multiple deposits: updates user's deposit and snapshots
  - [ ] provideToSP(): reverts if user tries to provide more than their LUSD balance
  - [ ] provideToSP(): reverts if user tries to provide 2^256-1 LUSD, which exceeds their balance
  - [ ] provideToSP(): reverts if cannot receive ETH Gain
  - [ ] provideToSP(): doesn't impact other users' deposits or ETH gains
  - [ ] provideToSP(): doesn't impact system debt, collateral or TCR
  - [ ] provideToSP(): doesn't impact any troves, including the caller's trove
  - [ ] provideToSP(): doesn't protect the depositor's trove from liquidation
  - [ ] provideToSP(): providing 0 LUSD reverts
  - [ ] provideToSP(), new deposit: when SP > 0, triggers LQTY reward event - increases the sum G
  - [ ] provideToSP(), new deposit: when SP is empty, doesn't update G
  - [ ] provideToSP(), new deposit: sets the correct front end tag
  - [ ] provideToSP(), new deposit: depositor does not receive any LQTY rewards
  - [ ] provideToSP(), new deposit after past full withdrawal: depositor does not receive any LQTY rewards
  - [ ] provideToSP(), new eligible deposit: tagged front end receives LQTY rewards
  - [ ] provideToSP(), new eligible deposit: tagged front end's stake increases
  - [ ] provideToSP(), new eligible deposit: tagged front end's snapshots update
  - [ ] provideToSP(), new deposit: depositor does not receive ETH gains
  - [ ] provideToSP(), new deposit after past full withdrawal: depositor does not receive ETH gains
  - [ ] provideToSP(), topup: triggers LQTY reward event - increases the sum G
  - [ ] provideToSP(), topup from different front end: doesn't change the front end tag
  - [ ] provideToSP(), topup: depositor receives LQTY rewards
  - [ ] provideToSP(), topup: tagged front end receives LQTY rewards
  - [ ] provideToSP(), topup: tagged front end's stake increases
  - [ ] provideToSP(), topup: tagged front end's snapshots update
  - [ ] provideToSP(): reverts when amount is zero
  - [ ] provideToSP(): reverts if user is a registered front end
  - [ ] provideToSP(): reverts if provided tag is not a registered front end
  - [ ] withdrawFromSP(): reverts when user has no active deposit
  - [ ] withdrawFromSP(): reverts when amount > 0 and system has an undercollateralized trove
  - [ ] withdrawFromSP(): partial retrieval - retrieves correct LUSD amount and the entire ETH Gain, and updates deposit
  - [ ] withdrawFromSP(): partial retrieval - leaves the correct amount of LUSD in the Stability Pool
  - [ ] withdrawFromSP(): full retrieval - leaves the correct amount of LUSD in the Stability Pool
  - [ ] withdrawFromSP(): Subsequent deposit and withdrawal attempt from same account, with no intermediate liquidations, withdraws zero ETH
  - [ ] withdrawFromSP(): it correctly updates the user's LUSD and ETH snapshots of entitled reward per unit staked
  - [ ] withdrawFromSP(): decreases StabilityPool ETH
  - [ ] withdrawFromSP(): All depositors are able to withdraw from the SP to their account
  - [ ] withdrawFromSP(): increases depositor's LUSD token balance by the expected amount
  - [ ] withdrawFromSP(): doesn't impact other users Stability deposits or ETH gains
  - [ ] withdrawFromSP(): doesn't impact system debt, collateral or TCR 
  - [ ] withdrawFromSP(): doesn't impact any troves, including the caller's trove
  - [ ] withdrawFromSP(): succeeds when amount is 0 and system has an undercollateralized trove
  - [ ] withdrawFromSP(): withdrawing 0 LUSD doesn't alter the caller's deposit or the total LUSD in the Stability Pool
  - [ ] withdrawFromSP(): withdrawing 0 ETH Gain does not alter the caller's ETH balance, their trove collateral, or the ETH  in the Stability Pool
  - [ ] withdrawFromSP(): Request to withdraw > caller's deposit only withdraws the caller's compounded deposit
  - [ ] withdrawFromSP(): Request to withdraw 2^256-1 LUSD only withdraws the caller's compounded deposit
  - [ ] withdrawFromSP(): caller can withdraw full deposit and ETH gain during Recovery Mode
  - [ ] getDepositorETHGain(): depositor does not earn further ETH gains from liquidations while their compounded deposit == 0: 
  - [ ] withdrawFromSP(): triggers LQTY reward event - increases the sum G
  - [ ] withdrawFromSP(), partial withdrawal: doesn't change the front end tag
  - [ ] withdrawFromSP(), partial withdrawal: depositor receives LQTY rewards
  - [ ] withdrawFromSP(), partial withdrawal: tagged front end receives LQTY rewards
  - [ ] withdrawFromSP(), partial withdrawal: tagged front end's stake decreases
  - [ ] withdrawFromSP(), partial withdrawal: tagged front end's snapshots update
  - [ ] withdrawFromSP(), full withdrawal: removes deposit's front end tag
  - [ ] withdrawFromSP(), full withdrawal: zero's depositor's snapshots
  - [ ] withdrawFromSP(), full withdrawal that reduces front end stake to 0: zero’s the front end’s snapshots
  - [ ] withdrawFromSP(), reverts when initial deposit value is 0
  - [ ] withdrawETHGainToTrove(): reverts when user has no active deposit
  - [ ] withdrawETHGainToTrove(): Applies LUSDLoss to user's deposit, and redirects ETH reward to user's Trove
  - [ ] withdrawETHGainToTrove(): reverts if it would leave trove with ICR < MCR
  - [ ] withdrawETHGainToTrove(): Subsequent deposit and withdrawal attempt from same account, with no intermediate liquidations, withdraws zero ETH
  - [ ] withdrawETHGainToTrove(): decreases StabilityPool ETH and increases activePool ETH
  - [ ] withdrawETHGainToTrove(): All depositors are able to withdraw their ETH gain from the SP to their Trove
  - [ ] withdrawETHGainToTrove(): All depositors withdraw, each withdraw their correct ETH gain
  - [ ] withdrawETHGainToTrove(): caller can withdraw full deposit and ETH gain to their trove during Recovery Mode
  - [ ] withdrawETHGainToTrove(): reverts if user has no trove
  - [ ] withdrawETHGainToTrove(): triggers LQTY reward event - increases the sum G
  - [ ] withdrawETHGainToTrove(), partial withdrawal: doesn't change the front end tag
  - [ ] withdrawETHGainToTrove(), eligible deposit: depositor receives LQTY rewards
  - [ ] withdrawETHGainToTrove(), eligible deposit: tagged front end receives LQTY rewards
  - [ ] withdrawETHGainToTrove(), eligible deposit: tagged front end's stake decreases
  - [ ] withdrawETHGainToTrove(), eligible deposit: tagged front end's snapshots update
  - [ ] withdrawETHGainToTrove(): reverts when depositor has no ETH gain
  - [ ] registerFrontEnd(): registers the front end and chosen kickback rate
  - [ ] registerFrontEnd(): reverts if the front end is already registered
  - [ ] registerFrontEnd(): reverts if the kickback rate >1
  - [ ] registerFrontEnd(): reverts if address has a non-zero deposit already
*************************************************************

./test/stakeDeclineTest.js - 1 tests

  - [ ] A given trove's stake decline is negligible with adjustments and tiny liquidations
*************************************************************

./test/TroveManager_LiquidationRewardsTest.js - 15 tests

  - [ ] redistribution: A, B Open. B Liquidated. C, D Open. D Liquidated. Distributes correct rewards
  - [ ] redistribution: A, B, C Open. C Liquidated. D, E, F Open. F Liquidated. Distributes correct rewards
  - [ ] redistribution: Sequence of alternate opening/liquidation: final surviving trove has ETH from all previously liquidated troves
  - [ ] redistribution: A,B,C,D,E open. Liq(A). B adds coll. Liq(C). B and D have correct coll and debt
  - [ ] redistribution: A,B,C,D open. Liq(A). B adds coll. Liq(C). B and D have correct coll and debt
  - [ ] redistribution: A,B,C Open. Liq(C). B adds coll. Liq(A). B acquires all coll and debt
  - [ ] redistribution: A,B,C Open. Liq(C). B tops up coll. D Opens. Liq(D). Distributes correct rewards.
  - [ ] redistribution: Trove with the majority stake tops up. A,B,C, D open. Liq(D). C tops up. E Enters, Liq(E). Distributes correct rewards
  - [ ] redistribution: Trove with the majority stake tops up. A,B,C, D open. Liq(D). A, B, C top up. E Enters, Liq(E). Distributes correct rewards
  - [ ] redistribution: A,B,C Open. Liq(C). B withdraws coll. Liq(A). B acquires all coll and debt
  - [ ] redistribution: A,B,C Open. Liq(C). B withdraws coll. D Opens. Liq(D). Distributes correct rewards.
  - [ ] redistribution: Trove with the majority stake withdraws. A,B,C,D open. Liq(D). C withdraws some coll. E Enters, Liq(E). Distributes correct rewards
  - [ ] redistribution: Trove with the majority stake withdraws. A,B,C,D open. Liq(D). A, B, C withdraw. E Enters, Liq(E). Distributes correct rewards
  - [ ] redistribution, all operations: A,B,C open. Liq(A). D opens. B adds, C withdraws. Liq(B). E & F open. D adds. Liq(F). Distributes correct rewards
  - [ ] redistribution, all operations: A,B,C open. Liq(A). D opens. B adds, C withdraws. Liq(B). E & F open. D adds. Liq(F). Varying coll. Distributes correct rewards
*************************************************************

./test/TroveManager_RecoveryMode_Batch_Liqudation_Test.js - 6 tests

  - [ ] First trove only doesn’t get out of Recovery Mode
  - [ ] Two troves over MCR are liquidated
  - [ ] Stability Pool profit matches
  - [ ] A trove over TCR is not liquidated
  - [ ] First trove only doesn’t get out of Recovery Mode
  - [ ] Two troves over MCR are liquidated
*************************************************************

./test/TroveManager_RecoveryModeTest.js - 73 tests

  - [ ] checkRecoveryMode(): Returns true if TCR falls below CCR
  - [ ] checkRecoveryMode(): Returns true if TCR stays less than CCR
  - [ ] checkRecoveryMode(): returns false if TCR stays above CCR
  - [ ] checkRecoveryMode(): returns false if TCR rises above CCR
  - [ ] liquidate(), with ICR < 100%: removes stake and updates totalStakes
  - [ ] liquidate(), with ICR < 100%: updates system snapshots correctly
  - [ ] liquidate(), with ICR < 100%: closes the Trove and removes it from the Trove array
  - [ ] liquidate(), with ICR < 100%: only redistributes to active Troves - no offset to Stability Pool
  - [ ] liquidate(), with 100 < ICR < 110%: removes stake and updates totalStakes
  - [ ] liquidate(), with 100% < ICR < 110%: updates system snapshots correctly
  - [ ] liquidate(), with 100% < ICR < 110%: closes the Trove and removes it from the Trove array
  - [ ] liquidate(), with 100% < ICR < 110%: offsets as much debt as possible with the Stability Pool, then redistributes the remainder coll and debt
  - [ ] liquidate(), with ICR > 110%, trove has lowest ICR, and StabilityPool is empty: does nothing
  - [ ] liquidate(), with 110% < ICR < TCR, and StabilityPool LUSD > debt to liquidate: offsets the trove entirely with the pool
  - [ ] liquidate(), with ICR% = 110 < TCR, and StabilityPool LUSD > debt to liquidate: offsets the trove entirely with the pool, there’s no collateral surplus
  - [ ] liquidate(), with  110% < ICR < TCR, and StabilityPool LUSD > debt to liquidate: removes stake and updates totalStakes
  - [ ] liquidate(), with  110% < ICR < TCR, and StabilityPool LUSD > debt to liquidate: updates system snapshots
  - [ ] liquidate(), with 110% < ICR < TCR, and StabilityPool LUSD > debt to liquidate: closes the Trove
  - [ ] liquidate(), with 110% < ICR < TCR, and StabilityPool LUSD > debt to liquidate: can liquidate troves out of order
  - [ ] liquidate(), with ICR > 110%, and StabilityPool LUSD < liquidated debt: Trove remains active
  - [ ] liquidate(), with ICR > 110%, and StabilityPool LUSD < liquidated debt: Trove remains in TroveOwners array
  - [ ] liquidate(), with ICR > 110%, and StabilityPool LUSD < liquidated debt: nothing happens
  - [ ] liquidate(), with ICR > 110%, and StabilityPool LUSD < liquidated debt: updates system shapshots
  - [ ] liquidate(), with ICR > 110%, and StabilityPool LUSD < liquidated debt: causes correct Pool offset and ETH gain, and doesn't redistribute to active troves
  - [ ] liquidate(), with ICR > 110%, and StabilityPool LUSD < liquidated debt: ICR of non liquidated trove does not change
  - [ ] liquidate() with ICR > 110%, and StabilityPool LUSD < liquidated debt: total liquidated coll and debt is correct
  - [ ] liquidate(): Doesn't liquidate undercollateralized trove if it is the only trove in the system
  - [ ] liquidate(): Liquidates undercollateralized trove if there are two troves in the system
  - [ ] liquidate(): does nothing if trove has >= 110% ICR and the Stability Pool is empty
  - [ ] liquidate(): does nothing if trove ICR >= TCR, and SP covers trove's debt
  - [ ] liquidate(): reverts if trove is non-existent
  - [ ] liquidate(): reverts if trove has been closed
  - [ ] liquidate(): liquidates based on entire/collateral debt (including pending rewards), not raw collateral/debt
  - [ ] liquidate(): does not affect the SP deposit or ETH gain when called on an SP depositor's address that has no trove
  - [ ] liquidate(): does not alter the liquidated user's token balance
  - [ ] liquidate(), with 110% < ICR < TCR, can claim collateral, re-open, be reedemed and claim again
  - [ ] liquidate(), with 110% < ICR < TCR, can claim collateral, after another claim from a redemption
  - [ ] liquidateTroves(): With all ICRs > 110%, Liquidates Troves until system leaves recovery mode
  - [ ] liquidateTroves(): Liquidates Troves until 1) system has left recovery mode AND 2) it reaches a Trove with ICR >= 110%
  - [ ] liquidateTroves(): liquidates only up to the requested number of undercollateralized troves
  - [ ] liquidateTroves(): does nothing if n = 0
  - [ ] liquidateTroves(): closes every Trove with ICR < MCR, when n > number of undercollateralized troves
  - [ ] liquidateTroves(): a liquidation sequence containing Pool offsets increases the TCR
  - [ ] liquidateTroves(): A liquidation sequence of pure redistributions decreases the TCR, due to gas compensation, but up to 0.5%
  - [ ] liquidateTroves(): liquidates based on entire/collateral debt (including pending rewards), not raw collateral/debt
  - [ ] liquidateTroves(): does nothing if all troves have ICR > 110% and Stability Pool is empty
  - [ ] liquidateTroves(): emits liquidation event with correct values when all troves have ICR > 110% and Stability Pool covers a subset of troves
  - [ ] liquidateTroves():  emits liquidation event with correct values when all troves have ICR > 110% and Stability Pool covers a subset of troves, including a partial
  - [ ] liquidateTroves(): does not affect the liquidated user's token balances
  - [ ] liquidateTroves(): Liquidating troves at 100 < ICR < 110 with SP deposits correctly impacts their SP deposit and ETH gain
  - [ ] liquidateTroves(): Liquidating troves at ICR <=100% with SP deposits does not alter their deposit or ETH gain
  - [ ] liquidateTroves() with a non fullfilled liquidation: non liquidated trove remains active
  - [ ] liquidateTroves() with a non fullfilled liquidation: non liquidated trove remains in TroveOwners Array
  - [ ] liquidateTroves() with a non fullfilled liquidation: still can liquidate further troves after the non-liquidated, emptied pool
  - [ ] liquidateTroves() with a non fullfilled liquidation: still can liquidate further troves after the non-liquidated, non emptied pool
  - [ ] liquidateTroves() with a non fullfilled liquidation: total liquidated coll and debt is correct
  - [ ] liquidateTroves() with a non fullfilled liquidation: emits correct liquidation event values
  - [ ] liquidateTroves() with a non fullfilled liquidation: ICR of non liquidated trove does not change
  - [ ] batchLiquidateTroves(): Liquidates all troves with ICR < 110%, transitioning Normal -> Recovery Mode
  - [ ] batchLiquidateTroves(): Liquidates all troves with ICR < 110%, transitioning Recovery -> Normal Mode
  - [ ] batchLiquidateTroves(): Liquidates all troves with ICR < 110%, transitioning Normal -> Recovery Mode
  - [ ] batchLiquidateTroves() with a non fullfilled liquidation: non liquidated trove remains active
  - [ ] batchLiquidateTroves() with a non fullfilled liquidation: non liquidated trove remains in Trove Owners array
  - [ ] batchLiquidateTroves() with a non fullfilled liquidation: still can liquidate further troves after the non-liquidated, emptied pool
  - [ ] batchLiquidateTroves() with a non fullfilled liquidation: still can liquidate further troves after the non-liquidated, non emptied pool
  - [ ] batchLiquidateTroves() with a non fullfilled liquidation: total liquidated coll and debt is correct
  - [ ] batchLiquidateTroves() with a non fullfilled liquidation: emits correct liquidation event values
  - [ ] batchLiquidateTroves() with a non fullfilled liquidation: ICR of non liquidated trove does not change
  - [ ] batchLiquidateTroves(), with 110% < ICR < TCR, and StabilityPool LUSD > debt to liquidate: can liquidate troves out of order
  - [ ] batchLiquidateTroves(), with 110% < ICR < TCR, and StabilityPool empty: doesn't liquidate any troves
  - [ ] batchLiquidateTroves(): skips liquidation of troves with ICR > TCR, regardless of Stability Pool size
  - [ ] batchLiquidateTroves(): emits liquidation event with correct values when all troves have ICR > 110% and Stability Pool covers a subset of troves
  - [ ] batchLiquidateTroves(): emits liquidation event with correct values when all troves have ICR > 110% and Stability Pool covers a subset of troves, including a partial
*************************************************************

./test/TroveManagerTest.js - 98 tests

  - [ ] liquidate(): closes a Trove that has ICR < MCR
  - [ ] liquidate(): decreases ActivePool ETH and LUSDDebt by correct amounts
  - [ ] liquidate(): increases DefaultPool ETH and LUSD debt by correct amounts
  - [ ] liquidate(): removes the Trove's stake from the total stakes
  - [ ] liquidate(): Removes the correct trove from the TroveOwners array, and moves the last array element to the new empty slot
  - [ ] liquidate(): updates the snapshots of total stakes and total collateral
  - [ ] liquidate(): updates the L_ETH and L_LUSDDebt reward-per-unit-staked totals
  - [ ] liquidate(): Liquidates undercollateralized trove if there are two troves in the system
  - [ ] liquidate(): reverts if trove is non-existent
  - [ ] liquidate(): reverts if trove has been closed
  - [ ] liquidate(): does nothing if trove has >= 110% ICR
  - [ ] liquidate(): Given the same price and no other trove changes, complete Pool offsets restore the TCR to its value prior to the defaulters opening troves
  - [ ] liquidate(): Pool offsets increase the TCR
  - [ ] liquidate(): a pure redistribution reduces the TCR only as a result of compensation
  - [ ] liquidate(): does not affect the SP deposit or ETH gain when called on an SP depositor's address that has no trove
  - [ ] liquidate(): does not liquidate a SP depositor's trove with ICR > 110%, and does not affect their SP deposit or ETH gain
  - [ ] liquidate(): liquidates a SP depositor's trove with ICR < 110%, and the liquidation correctly impacts their SP deposit and ETH gain
  - [ ] liquidate(): does not alter the liquidated user's token balance
  - [ ] liquidate(): liquidates based on entire/collateral debt (including pending rewards), not raw collateral/debt
  - [ ] liquidate(): when SP > 0, triggers LQTY reward event - increases the sum G
  - [ ] liquidate(): when SP is empty, doesn't update G
  - [ ] liquidateTroves(): liquidates a Trove that a) was skipped in a previous liquidation and b) has pending rewards
  - [ ] liquidateTroves(): closes every Trove with ICR < MCR, when n > number of undercollateralized troves
  - [ ] liquidateTroves(): liquidates  up to the requested number of undercollateralized troves
  - [ ] liquidateTroves(): does nothing if all troves have ICR > 110%
  - [ ] liquidateTroves(): liquidates based on entire/collateral debt (including pending rewards), not raw collateral/debt
  - [ ] liquidateTroves(): reverts if n = 0
  - [ ] liquidateTroves():  liquidates troves with ICR < MCR
  - [ ] liquidateTroves(): does not affect the liquidated user's token balances
  - [ ] liquidateTroves(): A liquidation sequence containing Pool offsets increases the TCR
  - [ ] liquidateTroves(): A liquidation sequence of pure redistributions decreases the TCR, due to gas compensation, but up to 0.5%
  - [ ] liquidateTroves(): Liquidating troves with SP deposits correctly impacts their SP deposit and ETH gain
  - [ ] liquidateTroves(): when SP > 0, triggers LQTY reward event - increases the sum G
  - [ ] liquidateTroves(): when SP is empty, doesn't update G
  - [ ] batchLiquidateTroves(): liquidates a Trove that a) was skipped in a previous liquidation and b) has pending rewards
  - [ ] batchLiquidateTroves(): closes every trove with ICR < MCR in the given array
  - [ ] batchLiquidateTroves(): does not liquidate troves that are not in the given array
  - [ ] batchLiquidateTroves(): does not close troves with ICR >= MCR in the given array
  - [ ] batchLiquidateTroves(): reverts if array is empty
  - [ ] batchLiquidateTroves(): skips if trove is non-existent
  - [ ] batchLiquidateTroves(): skips if a trove has been closed
  - [ ] batchLiquidateTroves: when SP > 0, triggers LQTY reward event - increases the sum G
  - [ ] batchLiquidateTroves(): when SP is empty, doesn't update G
  - [ ] getRedemptionHints(): gets the address of the first Trove and the final ICR of the last Trove involved in a redemption
  - [ ] getRedemptionHints(): returns 0 as partialRedemptionHintNICR when reaching _maxIterations
  - [ ] redeemCollateral(): cancels the provided LUSD with debt from Troves with the lowest ICRs and sends an equivalent amount of Ether
  - [ ] redeemCollateral(): with invalid first hint, zero address
  - [ ] redeemCollateral(): with invalid first hint, non-existent trove
  - [ ] redeemCollateral(): with invalid first hint, trove below MCR
  - [ ] redeemCollateral(): ends the redemption sequence when the token redemption request has been filled
  - [ ] redeemCollateral(): ends the redemption sequence when max iterations have been reached
  - [ ] redeemCollateral(): performs partial redemption if resultant debt is > minimum net debt
  - [ ] redeemCollateral(): doesn't perform partial redemption if resultant debt would be < minimum net debt
  - [ ] redeemCollateral(): doesnt perform the final partial redemption in the sequence if the hint is out-of-date
  - [ ] redeemCollateral(): doesn't touch Troves with ICR < 110%
  - [ ] redeemCollateral(): finds the last Trove with ICR == 110% even if there is more than one
  - [ ] redeemCollateral(): reverts when TCR < MCR
  - [ ] redeemCollateral(): reverts when argument _amount is 0
  - [ ] redeemCollateral(): reverts if max fee > 100%
  - [ ] redeemCollateral(): reverts if max fee < 0.5%
  - [ ] redeemCollateral(): reverts if fee exceeds max fee percentage
  - [ ] redeemCollateral(): succeeds if fee is less than max fee percentage
  - [ ] redeemCollateral(): doesn't affect the Stability Pool deposits or ETH gain of redeemed-from troves
  - [ ] redeemCollateral(): caller can redeem their entire LUSDToken balance
  - [ ] redeemCollateral(): reverts when requested redemption amount exceeds caller's LUSD token balance
  - [ ] redeemCollateral(): value of issued ETH == face value of redeemed LUSD (assuming 1 LUSD has value of $1)
  - [ ] redeemCollateral(): reverts if there is zero outstanding system debt
  - [ ] redeemCollateral(): reverts if caller's tries to redeem more than the outstanding system debt
  - [ ] redeemCollateral(): a redemption made when base rate is zero increases the base rate
  - [ ] redeemCollateral(): a redemption made when base rate is non-zero increases the base rate, for negligible time passed
  - [ ] redeemCollateral(): lastFeeOpTime doesn't update if less time than decay interval has passed since the last fee operation [ @skip-on-coverage ]
  - [ ] redeemCollateral(): a redemption made at zero base rate send a non-zero ETHFee to LQTY staking contract
  - [ ] redeemCollateral(): a redemption made at zero base increases the ETH-fees-per-LQTY-staked in LQTY Staking contract
  - [ ] redeemCollateral(): a redemption made at a non-zero base rate send a non-zero ETHFee to LQTY staking contract
  - [ ] redeemCollateral(): a redemption made at a non-zero base rate increases ETH-per-LQTY-staked in the staking contract
  - [ ] redeemCollateral(): a redemption sends the ETH remainder (ETHDrawn - ETHFee) to the redeemer
  - [ ] redeemCollateral(): a full redemption (leaving trove with 0 debt), closes the trove
  - [ ] redeemCollateral(): emits correct debt and coll values in each redeemed trove's TroveUpdated event
  - [ ] redeemCollateral(): a redemption that closes a trove leaves the trove's ETH surplus (collateral - ETH drawn) available for the trove owner to claim
  - [ ] redeemCollateral(): a redemption that closes a trove leaves the trove's ETH surplus (collateral - ETH drawn) available for the trove owner after re-opening trove
  - [ ] redeemCollateral(): reverts if fee eats up all returned collateral
  - [ ] getPendingLUSDDebtReward(): Returns 0 if there is no pending LUSDDebt reward
  - [ ] getPendingETHReward(): Returns 0 if there is no pending ETH reward
  - [ ] computeICR(): Returns 0 if trove's coll is worth 0
  - [ ] computeICR(): Returns 2^256-1 for ETH:USD = 100, coll = 1 ETH, debt = 100 LUSD
  - [ ] computeICR(): returns correct ICR for ETH:USD = 100, coll = 200 ETH, debt = 30 LUSD
  - [ ] computeICR(): returns correct ICR for ETH:USD = 250, coll = 1350 ETH, debt = 127 LUSD
  - [ ] computeICR(): returns correct ICR for ETH:USD = 100, coll = 1 ETH, debt = 54321 LUSD
  - [ ] computeICR(): Returns 2^256-1 if trove has non-zero coll and zero debt
  - [ ] checkRecoveryMode(): Returns true when TCR < 150%
  - [ ] checkRecoveryMode(): Returns false when TCR == 150%
  - [ ] checkRecoveryMode(): Returns false when TCR > 150%
  - [ ] checkRecoveryMode(): Returns false when TCR == 0
  - [ ] getTroveStake(): Returns stake
  - [ ] getTroveColl(): Returns coll
  - [ ] getTroveDebt(): Returns debt
  - [ ] getTroveStatus(): Returns status
  - [ ] hasPendingRewards(): Returns false it trove is not active
*************************************************************

./test/Unipool.js - 10 tests

  - [ ] Two stakers with the same stakes wait DURATION
  - [ ] Two stakers with the different (1:3) stakes wait DURATION
  - [ ] Two stakers with the different (1:3) stakes wait DURATION and DURATION/2
  - [ ] Three stakers with the different (1:3:5) stakes wait different durations
  - [ ] Four stakers with gaps of zero total supply
  - [ ] Four stakers with gaps of zero total supply, with claims in between
  - [ ] Stake fails
  - [ ] Withdraw falis
  - [ ] Claim fails
  - [ ] Exit fails
*************************************************************
