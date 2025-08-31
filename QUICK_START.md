# 🎯 STEP-BY-STEP DEPLOYMENT INSTRUCTIONS

## ✅ Current Status
- ✅ Project configured
- ✅ Contracts compiled
- ✅ Deployment scripts ready
- ✅ Hardhat configured for Sepolia and Base Sepolia

## 🚀 DEPLOYMENT STEPS

### Step 1: Get Test ETH
1. Go to **MetaMask** and switch to **Sepolia Testnet**
2. Copy your wallet address
3. Go to: https://sepoliafaucet.com/
4. Paste your address and request ETH
5. Repeat for **Base Sepolia** at: https://www.coinbase.com/faucets/base-ethereum-sepolia-faucet

### Step 2: Configure Private Key
1. **Open MetaMask** → Settings → Privacy & Security
2. Click **"Reveal Private Key"**
3. Enter your MetaMask password
4. **COPY** the full private key (starts with 0x...)
5. **Open** the `.env` file in your project
6. **Replace** `PRIVATE_KEY=0x0000...` with your real key
7. **Save** the file

### Step 3: Execute Deployment
**Option A: Automated Script (Recommended)**
1. **Double-click** `deploy.bat`
2. Follow the on-screen instructions
3. Select the network (1=Sepolia, 2=Base Sepolia, 3=Both)

**Option B: Manual Command**
```bash
# For Sepolia:
npm run deploy:sepolia

# For Base Sepolia:
npm run deploy:base-sepolia
```

Step 4: Verify Deployment
1. **Find** the contract address in the terminal
2. **Copy** the address (it starts with 0x...)
3. **Go to the explorer:**
   - Sepolia: https://sepolia.etherscan.io/address/[YOUR_ADDRESS]
   - Sepolia Base: https://sepolia.basescan.org/address/[YOUR_ADDRESS]

### Step 5: Test the Chatbot
1. **Open** `index.html` in your browser
2. **Connect MetaMask** when the button appears
3. **Test** with: “Send 0.001 ETH to 0xB5eFE57D5CcD5c64cD081dcce2F0507E31cd13AD”
4. **Confirm** the transaction in MetaMask

## 🎉 Done!

After deployment, you will have:
- ✅ Contract deployed on the blockchain
- ✅ Chatbot working with real transactions
- ✅ Full AI + Blockchain + MetaMask integration

---

## 📞 Need Help?

If something isn't working:
1. Verify that you have test ETH
2. Confirm that the private key is set up correctly
3. Make sure you are on the correct network in MetaMask

**The project is 100% ready to deploy!** 🚀
