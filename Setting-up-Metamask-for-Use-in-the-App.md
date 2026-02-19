## Install and Setup

This app uses Metamask to integrate the user's wallet to the app, this ensures that the security of any users wallet is upheld.

Below is a link to the instructions for installing the Metamask extension:

[Install Metamask](https://support.metamask.io/start/getting-started-with-metamask)

You probably want to create a 'real' wallet as it can be useful and opens the extension to the 'logged in' state. There are instructions on the Metamask website and this would normally be what you do. However in the next step we config Metamask for our app and we import a 'fake' wallet that our local machine creates.

## Config Metamask for Reffinity

Open the browser extension and in the top left click the drop down to open the accounts linked in this Metamask.

![Metamask-Dropdown](https://github.com/monark-community/referral-system/blob/main/docs/DocImages/Metamask-Dropdown.png)

Click Add Wallet > Import an account

![Metamask-AddWallet](https://github.com/monark-community/referral-system/blob/main/docs/DocImages/Metamask-AddWallet.png)

Assuming you have [created a Hardhat test node](https://github.com/monark-community/referral-system/wiki/Deploying-Test-Smart-Contracts#hardhat-test-node) then in the terminal where you created the local chain, it will have printed several test accounts. Copy any of the private keys into the private key prompt in Metamask. You now have that account from your local node in Metamask.

## Connecting the Local Chain to Metamask

Click the network dropdown (it most likely is set to Etherium) 

![Metamask-NetworkDropdown](https://github.com/monark-community/referral-system/blob/main/docs/DocImages/Metamask-NetworkDropdown.png)

Go to Custom and click 'Add Custom Network'

![Metamask-CustomNetwork](https://github.com/monark-community/referral-system/blob/main/docs/DocImages/Metamask-CustomNetwork.png)

Enter a name, 127.0.0.1:8545 as the RPC URL (this is hardhats default port on localhost), Hardhat's chain ID 31337, and ETH as the currency symbol, then save

![Metamask-NetworkOptions](https://github.com/monark-community/referral-system/blob/main/docs/DocImages/Metamask-NetworkOptions.png)

Now making sure to have the imported account from the local chain selected, and the hardhat network selected, the user should now have 10,000 ETH (or close) in the tokens section which is the default given on startup of the chain

![Metamask-FinalState](https://github.com/monark-community/referral-system/blob/main/docs/DocImages/Metamask-FinalState.png)

