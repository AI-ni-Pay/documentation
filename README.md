# Crypto Transaction Chatbot

An intelligent chatbot that uses AI (Deepseek) to facilitate cryptocurrency transactions. The bot automatically requests the destination address, currency type, and amount to process transactions in a conversational manner.

## 🚀 Features

- **AI Chatbot**: Uses Deepseek's API for natural conversations
- **Automatic Detection**: Automatically extracts addresses, currencies, and amounts from text
- **Multi-Currency Support**: BTC, ETH, USDT, USDC, BNB, ADA, SOL, XRP, DOT, DOGE
- **Blockchain Integration**: Smart contract in Solidity for transaction management
- **Address Validation**: Support for Ethereum and Bitcoin addresses
- **Simulation Mode**: Safe testing without real transactions

## 📋 Requirements

- Modern web browser with ES6 support
- MetaMask (optional, for real blockchain functionality)
- Internet connection for Deepseek API

## 🛠️ Installation

1. Clone or download this repository
2. Open `index.html` in your web browser
3. The chatbot is ready to use!

## 🔧 Configuration

### Deepseek API
- API Key already configured in `config.json`
- 2M tokens available for testing
- Cost: $2 USD

### Smart Contract
- `TransactionManager.sol` contract included
- Contract address must be updated in `config.json` after deployment
- Currently in simulation mode

## 💬 Using the Chatbot

1. **Start**: The bot greets you and explains what information it needs
2. **Conversation**: Speak naturally, for example:
   - “I want to send 0.5 ETH to 0x742d35Cc6634C0532925a3b8D39754d5B9b89eA5”
   - “Send 100 USDT”
   - “The address is bc1qxy2kgdygjrsqtzq2n0yrf2493p83kkfjhx0wlh”
3. **Confirmation**: The bot will extract the data and display a summary
4. **Execution**: Confirm to process (simulation for now)

## 📁 Project Structure

```
├── index.html              # Main interface
├── app.js                  # Chatbot logic and API
├── web3-integration.js     # Blockchain integration
├── styles.css              # Basic styles
├── TransactionManager.sol  # Smart contract
├── config.json            # Settings
└── README.md              # This file
```

## 🔍 Main Features

### Automatic Detection
- **Addresses**: Ethereum (0x...), Bitcoin (1... 3... bc1...)
- **Currencies**: BTC, ETH, USDT, USDC, BNB, ADA, SOL, XRP, DOT, DOGE
- **Amounts**: Decimal numbers with support for multiple formats

### Validation
- Address format verification
- Minimum and maximum amount validation
- Data confirmation before processing

### Smart Contract Features
- Transaction creation
- Secure execution with validations
- Transaction history
- Events for tracking

## 🧪 Testing Mode

Currently configured for secure testing:
- `simulationMode: true` in `config.json`
- No real transactions are executed
- All validations work
- Fully functional Deepseek API

## 🔐 Security

- Strict input validations
- No private key storage
- Confirmation required before transactions
- Simulation mode by default

## 🚧 Upcoming Features

- [ ] Improved styles and design
- [ ] Support for more cryptocurrencies
- [ ] Integration with exchanges
- [ ] Conversation history
- [ ] Push notifications
- [ ] Multi-language support

## 📞 Support

This is a testing project to demonstrate the integration of AI with blockchain. For production use, additional security configurations are required.

## 📄 License

MIT License - See LICENSE file for details

---

**Note**: This project is in the testing phase. Do not perform real transactions until the production environment is properly configured.