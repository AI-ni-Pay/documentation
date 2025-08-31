# 🚀 Deployment System Overview

## ✅ Deployment Files Created

### 📁 Project Structure
```
Project/
├── contracts/              # Solidity contracts
│   └── TransactionManager.sol
├── scripts/                # Deployment scripts
│   └── deploy.js
├── deployments/            # Deployed contract information (created automatically)
├── hardhat.config.js       # Hardhat configuration
├── package.json            # Project dependencies
├── .env                    # Environment variables (CONFIGURE)
├── .env.example            # Configuration example
├── .gitignore              # Files to ignore in Git
├── deploy.bat              # Automated deployment script (Windows)
└── PRIVATE_KEY_GUIDE.md    # Guide to obtaining a private key
```

## 🔧 Required Configuration

### 1. Private Key
- **File**: `.env`  
- **Instructions**: See `PRIVATE_KEY_GUIDE.md`  
- **⚠️ IMPORTANT**: Use only test wallets  

### 2. Required Test ETH
- **Sepolia**: ~0.01 ETH (for deployment gas)  
- **Base Sepolia**: ~0.005 ETH (cheaper gas)  

## 🚀 Deployment Methods

### Method 1: Automated Script (Recommended)
```bash
# Double-click deploy.bat
# Or from terminal:
deploy.bat
```

### Method 2: Manual Commands
```bash
# Compile
npx hardhat compile

# Deploy to Sepolia
npm run deploy:sepolia

# Deploy to Base Sepolia
npm run deploy:base-sepolia
```

## 📋 Automated Process

The deployment script does the following:

1. ✅ **Environment verification**
   - Node.js installed
   - npm dependencies
   - .env file configured

2. 🔨 **Compilation**
   - Compiles the Solidity contract
   - Verifies syntax and optimizations

3. 🚀 **Deployment**
   - Connects to the selected network
   - Deploys the contract
   - Verifies the transaction

4. ⚙️ **Automatic Configuration**
   - Update `config.json` with the new address
   - Save information in `deployments/`
   - Configure the default network

5. 🔍 **Verification** (optional)
   - Verify the contract in the explorer
   - Requires API keys from Etherscan/BaseScan


## 📊 Cost Information

### Sepolia Testnet
- **Gas Limit**: ~500,000 gas
- **Gas Price**: ~20 gwei
- **Approximate Cost**: ~0.01 ETH

### Sepolia Testnet Base
- **Gas Limit**: ~500,000 gas
- **Gas Price**: ~1 gwei
- **Approximate cost**: ~0.0005 ETH

## 🎯 After Deployment

### Generated Files
```
deployments/
├── sepolia.json           # Deployment information in Sepolia
└── base-sepolia.json      # Deployment information at Sepolia Base
```

### config.json Updated
```json
{
  "blockchain": {
    "contractAddress": "0x[TU_CONTRATO_DESPLEGADO]",
    "defaultNetwork": "sepolia", // O "baseSepolia"
    ...
  }
}
```

## 🧪 Post-Deployment Testing

1. **Open index.html**
2. **Connect MetaMask** to the correct network
3. **Test the chatbot**: “Send 0.001 ETH to 0x...”
4. **Confirm the transaction** in MetaMask
5. **Check in the explorer**

## 🛠️ Troubleshooting

### Error: “Insufficient funds”
- Get more ETH from faucets
- Verify that you are on the correct network

### Error: “Private key invalid”
- Verify that the private key is complete (64 characters)
- Include the “0x” prefix

### Error: “Network not found”
- Check your internet connection
- Try the other test network

### Error: “Contract verification failed”
- This is normal, verification is optional
- The contract will work the same without verification

## 📞 Support

If you encounter issues:
1. Review the logs in the terminal
2. Verify your ETH balance
3. Confirm that MetaMask is on the correct network
4. Consult the included guide files

---

## 🚀 Ready to Deploy!

**Quick command**: Simply run `deploy.bat` and follow the on-screen instructions.
