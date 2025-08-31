# 🔧 ALTERNATIVE DEPLOYMENT WITH REMIX IDE

Due to connectivity issues with Hardhat, we will use **Remix IDE**, which is more reliable and easier to use.

## 🚀 STEPS TO DEPLOY WITH REMIX:

### Step 1: Prepare MetaMask
1. **Open MetaMask**
2. **Import the wallet** with this private key:
```
   dd5fb24858638bf0e4c3b653ba1173723ec55f194c8623f4adc96b648d9978ab
   ```
3. **Switch to Sepolia Testnet**
4. **Get test ETH** at: https://sepoliafaucet.com/

### Step 2: Open Remix
1. Go to: https://remix.ethereum.org/
2. In the contracts folder, create a new file called TransactionManager.sol

### Step 3: Copy the Contract
Copy and paste this code into Remix:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

contract TransactionManager {
    struct Transaction {
        address sender;
        address recipient;
        uint256 amount;
        string currency;
        uint256 timestamp;
        bool executed;
    }
    
    mapping(uint256 => Transaction) public transactions;
    uint256 public transactionCount;
    
    event TransactionCreated(
        uint256 indexed transactionId,
        address indexed sender,
        address indexed recipient,
        uint256 amount,
        string currency
    );
    
    event TransactionExecuted(
        uint256 indexed transactionId,
        address indexed sender,
        address indexed recipient,
        uint256 amount
    );
    
    modifier onlyPendingTransaction(uint256 _transactionId) {
        require(_transactionId < transactionCount, "Transaction does not exist");
        require(!transactions[_transactionId].executed, "Transaction already executed");
        _;
    }
    
    function createTransaction(
        address _recipient,
        uint256 _amount,
        string memory _currency
    ) public returns (uint256) {
        require(_recipient != address(0), "Invalid recipient address");
        require(_amount > 0, "Amount must be greater than 0");
        require(bytes(_currency).length > 0, "Currency cannot be empty");
        
        uint256 transactionId = transactionCount;
        transactions[transactionId] = Transaction({
            sender: msg.sender,
            recipient: _recipient,
            amount: _amount,
            currency: _currency,
            timestamp: block.timestamp,
            executed: false
        });
        
        transactionCount++;
        
        emit TransactionCreated(
            transactionId,
            msg.sender,
            _recipient,
            _amount,
            _currency
        );
        
        return transactionId;
    }
    
    function executeTransaction(uint256 _transactionId) 
        public 
        payable 
        onlyPendingTransaction(_transactionId) 
    {
        Transaction storage transaction = transactions[_transactionId];
        require(msg.sender == transaction.sender, "Only sender can execute");
        
        if (keccak256(bytes(transaction.currency)) == keccak256(bytes("ETH"))) {
            require(msg.value == transaction.amount, "Incorrect ETH amount sent");
            payable(transaction.recipient).transfer(msg.value);
        }
        
        transaction.executed = true;
        
        emit TransactionExecuted(
            _transactionId,
            transaction.sender,
            transaction.recipient,
            transaction.amount
        );
    }
    
    function getTransaction(uint256 _transactionId) 
        public 
        view 
        returns (
            address sender,
            address recipient,
            uint256 amount,
            string memory currency,
            uint256 timestamp,
            bool executed
        ) 
    {
        require(_transactionId < transactionCount, "Transaction does not exist");
        
        Transaction memory transaction = transactions[_transactionId];
        return (
            transaction.sender,
            transaction.recipient,
            transaction.amount,
            transaction.currency,
            transaction.timestamp,
            transaction.executed
        );
    }
    
    function getUserTransactions(address _user) 
        public 
        view 
        returns (uint256[] memory) 
    {
        uint256[] memory userTransactionIds = new uint256[](transactionCount);
        uint256 count = 0;
        
        for (uint256 i = 0; i < transactionCount; i++) {
            if (transactions[i].sender == _user || transactions[i].recipient == _user) {
                userTransactionIds[count] = i;
                count++;
            }
        }
        
        uint256[] memory result = new uint256[](count);
        for (uint256 i = 0; i < count; i++) {
            result[i] = userTransactionIds[i];
        }
        
        return result;
    }
    
    function getPendingTransactions() 
        public 
        view 
        returns (uint256[] memory) 
    {
        uint256[] memory pendingTransactionIds = new uint256[](transactionCount);
        uint256 count = 0;
        
        for (uint256 i = 0; i < transactionCount; i++) {
            if (!transactions[i].executed) {
                pendingTransactionIds[count] = i;
                count++;
            }
        }
        
        uint256[] memory result = new uint256[](count);
        for (uint256 i = 0; i < count; i++) {
            result[i] = pendingTransactionIds[i];
        }
        
        return result;
    }
}
```

### Step 4: Compile
1. Go to the **“Solidity Compiler”** tab
2. Select version **0.8.19**
3. Click **“Compile TransactionManager.sol”**

### Step 5: Deploy to Sepolia
1. Go to **“Deploy & Run Transactions”**
2. Under “Environment,” select **“Injected Provider - MetaMask”**
3. Confirm that you are on **Sepolia** in MetaMask
4. Select **“TransactionManager”**
5. Click **“Deploy”**
6. Confirm in MetaMask
7. **COPY THE CONTRACT ADDRESS!**

### Step 6: Deploy on Base Sepolia
1. In MetaMask, switch to **Base Sepolia Testnet**
2. Repeat step 5
3. **COPY THE SECOND ADDRESS!**

### Step 7: Update Config
After deployment, manually update `config.json`:

```json
{
  "blockchain": {
    "contractAddress": "TU_DIRECCION_DEL_CONTRATO_AQUI",
    "defaultNetwork": "sepolia"
  }
}
```

## 🎯 EXPECTED ADDRESSES:
- **Sepolia**: 0x[40 characters]
- **Sepolia Base**: 0x[40 characters]

---

**This method is 100% reliable! I will guide you step by step if you need help.**
