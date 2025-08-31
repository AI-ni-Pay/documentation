# Contract Deployment Guide

## Prerequisites

1. **MetaMask** installed and configured
2. **Test ETH** on Sepolia or Base Sepolia
3. **Remix IDE** (https://remix.ethereum.org/) or Hardhat

## Get Test ETH

### For Base Sepolia:
- Base Faucet: https://www.coinbase.com/faucets/base-ethereum-sepolia-faucet
- Alchemy Faucet: https://www.alchemy.com/faucets/base-sepolia

## Configure Networks in MetaMask

### Sepolia Testnet:
- **Network Name:** Sepolia
- **RPC URL:** https://sepolia.infura.io/v3/[YOUR_INFURA_KEY]
- **Chain ID:** 11155111
- **Symbol:** SepoliaETH
- **Explorer:** https://sepolia.etherscan.io

### Base Sepolia Testnet:
- **Network Name:** Base Sepolia Testnet
- **RPC URL:** https://sepolia.base.org
- **Chain ID:** 84532
- **Symbol:** ETH
- **Explorer:** https://sepolia-explorer.base.org

## Deploy Contract with Remix

1. **Open Remix:** Go to https://remix.ethereum.org/

2. **Create file:** Create a new file `TransactionManager.sol`

3. **Copy code:** Copy the contents of `TransactionManager.sol`

4. **Compile:**
   - Go to the "Solidity Compiler" tab
   - Select version 0.8.x
   - Click on "Compile TransactionManager.sol"

5. **Deploy:**
   - Go to the "Deploy & Run Transactions" tab
   - In "Environment" select "Injected Provider - MetaMask"
   - Make sure you are on the correct network (Sepolia or Base Sepolia)
   - Select the contract "TransactionManager"
   - Click on "Deploy"
   - Confirm the transaction in MetaMask

6. **Copy address:**
   - Once deployed, copy the contract address
   - Paste it into `config.json` under the `contractAddress` field

## Update Configuration

After deployment, update `config.json`:

```json
{
  "blockchain": {
    "contractAddress": "0xYOUR_CONTRACT_ADDRESS_HERE",
    ...
  }
}
```

## Verify Deployment

1. **In the explorer:** Visit the block explorer and search for your contract address  
2. **In the app:** Refresh the web page and try a transaction  
3. **Logs:** Open developer tools to view connection logs  

## Troubleshooting

### Error: "Contract not initialized"
- Verify that the contract address is correct in `config.json`  
- Make sure the contract was deployed successfully  

### Error: "MetaMask not detected"
- Install MetaMask  
- Refresh the page after installation  

### Error: "Wrong network"
- Switch to Sepolia or Base Sepolia in MetaMask  
- The app should automatically suggest switching networks  

### Error: "Insufficient balance"
- Get test ETH from the faucets listed above  
- Verify that you are on the correct network  

## Gas Costs

- **Contract deployment:** ~500,000 gas  
- **Create transaction:** ~100,000 gas  
- **Execute transaction:** ~50,000 gas  

## Next Step

Once the contract is deployed and configured:  
1. Refresh the web app  
2. Connect your MetaMask  
3. Try your first real transaction!  
