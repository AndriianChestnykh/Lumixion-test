## Zoro Contract Review


### Issue1: Excessive Maximum Borrow Rate

File(s) affected: CTokenInterfaces.sol

Description: The borrowRateMaxMantissa is used as an upper bound for the borrowing rate and initialized to 0.0005e16 , or 0.0005% per block. However, this value was determined based on the L1 block times of roughly 12 seconds. With interest now accruing every second rather than every block, this upper bound allows for a far higher borrowing rate

Commit Name: fix: excessive maximum borrow rate


### Issue2: May Not Be Futureproof

File(s) affected: Comptroller.sol, CToken.sol

Description: The Zoro Protocol uses block.timestamp instead of block.number.
However, there is a check in the Comptroller._initializeMarket() function which casts the value returned by getBlockNumber() as uint32 and reverts if the value exceeds 32 bits.
The timestamp currently takes 31 bits, which means that the protocol may experience denial of service in the future when the timestamp exceeds a value that can be represented by a number less than 32 bits

Recommendation: Either make note of the date where the block timestamp will exceed 32 bits and warn users, or avoid casting the value returned by getBlockNumber() to anything that is 32 bits or less

Commit Name: fix: may not be futureproof

