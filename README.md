# Tech interview smart contracts coding problem

This is a Solidity coding problem for tech interviews. It is designed to take **no more than a few hours**.

## Getting setup

Ensure you have installed:

- [Node.js](https://nodejs.org/) **v20+**
- [Hardhat](https://hardhat.org/) (already included as a dev dependency)

## Instructions

### 1. Setup

Clone the repo locally and install the NPM dependencies using npm:

### 2. Task

**You only need to write code in the `Token.sol` file. Please ensure all the unit tests pass to successfully complete this part.**

The contracts consist of a mintable ERC-20 `Token` (which is similar to a _Wrapped ETH_ token). Callers mint tokens by depositing ETH. They can then burn their token balance to get the equivalent amount of deposited ETH back.

In addition, token holders can receive dividend payments in ETH in proportion to their token balance relative to the total supply. Dividends are assigned by looping through the list of holders.

Dividend payments are assigned to token holders' addresses. This means that even if a token holder were to send their tokens to somebody else later on or burn their tokens, they would still be entitled to the dividends they accrued whilst they were holding the tokens. 

You will thus need to **efficiently** keep track of individual token holder addresses in order to assign dividend payouts to holders with minimal gas cost.

For a clearer understanding of how the code is supposed to work please refer to the tests in the `test` folder.

Your Solution must pass the test: `npm run test` - run the tests (Hardhat)

![Test Result](./test-result.png)

### 3: Submission

Record a short [Loom video](https://www.loom.com) showing how it works, including the expected and actual behavior if you're testing.

### 4. Deadline

Please complete and submit the result within 1 ~ 2 hours unless otherwise discussed.

# Additional Context

## Understanding the Token Contract Requirements

### Gas Optimization Strategies:
Use a mapping(address => bool) isHolder to quickly check if address is tracked

Only add new addresses to the holders array when they first receive tokens

Consider using a separate array for active holders vs all-time holders based on requirements

Batch dividend distributions rather than per-transaction when possible

### Common Pitfalls to Avoid:

Forgetting to update total supply on mint/burn

Not handling ETH transfer failures (use call instead of transfer)

Re-entrancy attacks on withdraw functions (use checks-effects-interactions pattern)

Gas exhaustion when holders array grows large

Not accounting for dividends when transferring tokens between holders

# Example Workflow

User A deposits 10 ETH → receives 10 tokens

User B deposits 5 ETH → receives 5 tokens

Total supply = 15 tokens

Contract receives 3 ETH as dividend → distributeDividends()

User A has 10/15 = 66.6% → entitled to 2 ETH

User B has 5/15 = 33.3% → entitled to 1 ETH

User A burns 5 tokens → receives 5 ETH back

User A's token balance = 5, but still entitled to the 2 ETH dividend

User A withdraws dividends → receives 2 ETH

# Running Tests
## Run all tests
npm run test

## Run specific test file
npx hardhat test test/Token.js

## Run with gas reporting
REPORT_GAS=true npx hardhat test