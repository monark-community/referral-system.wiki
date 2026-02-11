## Background
Because smart contracts are immutable, the use of local test nodes allows you to deploy to a newly created chain and then delete the chain after testing your newly developed contract

## Hardhat Test Node
You may use other services such as Tenderly, however hardhat nodes run locally on your own computer, so are used here and in the test Github actions

First navigate referral-system/packages/common/contracts, which is a Hardhat project. Similar to how a node project has a package.json file, the Hardhat project has a hardhat.config.ts file and running commands in that directory will compile, run and test anything in that directory. 

Next if you have not already, you must run npm install, as hardhat is installed through node dependencies

Finally to start a node run:
`npx hardhat node`

This will spin up a local simulated chain that you can test on

## Running contracts and testing them
For this project we use Viem as the way of communicating to the chain. If you would like to deploy the contract you can use the scripts/deploy.js script by running:
`npx hardhat run scripts/deploy.js`
This will deploy your contract to the running node we ran earlier

We can also run the test files in the test directory by doing:
`npx hardhat test`
Which will deploy the contracts themselves (to ensure a clean test environment) and run test functionality. Looking in the test files should give a good idea as to how the smart contract is called

