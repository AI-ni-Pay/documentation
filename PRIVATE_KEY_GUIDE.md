# 🔐 Guide to Obtain Your MetaMask Private Key

## ⚠️ IMPORTANT - Security

**NEVER share your private key with anyone. This key gives full access to your wallet.**

## Steps to obtain the private key:

1. **Open MetaMask**
   - Click on the MetaMask icon in your browser
   - Make sure you are in the account you want to use

2. **Go to Settings**
   - Click on your profile icon (circle with initials)
   - Select "Settings"

3. **Navigate to Privacy & Security**
   - In the sidebar menu, look for "Privacy & Security"
   - Click on that option

4. **Reveal Private Key**
   - Find the "Reveal Private Key" option
   - You will be asked for your MetaMask password
   - Enter your password and confirm

5. **Copy the Key**
   - Your private key will be displayed (64 hexadecimal characters)
   - **COPY IT COMPLETELY** (including the "0x" at the start)

## Configure the .env file:

1. **Open the .env file**
   - Locate the `.env` file in the project folder

2. **Replace the key**
   - Find the line: `PRIVATE_KEY=0x0000000000000000000000000000000000000000000000000000000000000000`
   - Replace `0x0000000000000000000000000000000000000000000000000000000000000000` with your real private key

3. **Save the file**

## Example of configured .env:



```
PRIVATE_KEY=0xtu_clave_privada_real_de_64_caracteres_aqui
INFURA_API_KEY=
ETHERSCAN_API_KEY=
BASESCAN_API_KEY=
DEFAULT_NETWORK=sepolia
```

## ✅ Verification

After setting up your private key, we can:

1. **Deploy to Sepolia**: `npm run deploy:sepolia`
2. **Deploy to Base Sepolia**: `npm run deploy:base-sepolia`

## 🛡️ Security Tips

- ✅ Only use test wallets with testnet ETH
- ✅ Never use this key on mainnet
- ✅ The `.env` file is in `.gitignore` (it will not be uploaded to GitHub)
- ⚠️ If you share the project, delete the `.env` file first

---

**Need test ETH?**
- Sepolia: https://sepoliafaucet.com/
- Base Sepolia: https://www.coinbase.com/faucets/base-ethereum-sepolia-faucet
