Running the tests requires [NodeJS](https://nodejs.org/en/), [Truffle](http://truffleframework.com/) (version 3.4.7), and [TestRPC](https://www.npmjs.com/package/truffle-testrpc)(included with Truffle). 

# Tool Installation
1. Install [NodeJS](https://nodejs.org/en/download/)
2. Install [Truffle](http://truffleframework.com/) 3.4.7 (which includes [TestRPC](https://nodejs.org/en/download/)):  
`npm install -g truffle@3.4.7`  
_Note: The course recommends v3.4.7 since v4.0 was still fairly new when the course was created and had some issues_

# Truffle Initialization and Configuration
1. Create a new local directory and run the following command to create a new Truffle project:  
`truffle init`
2. _(If on Windows)_ Rename `truffle.js` -> `truffle-config.js`
3. Copy the smart contracts to the `contracts` directory
4. Copy the test files to the `test` directory
5. Copy the Truffle deployment file to the `migrations` directory
6. Run TestRPC (Ethereum test RPC client) by executing the `testrpc `command in a console
6. Compile the smart contracts and run a specific set of tests:  
`Truffle test test/<test file name>`  
For example:  
`Truffle test test/MultiNumberBettingV5.js`

