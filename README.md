# Crowd Fund – Blockchain Crowdfunding DApp

A decentralized crowdfunding application built using Solidity and Ethereum technologies. The platform allows creators to launch fundraising campaigns and contributors to support them using ETH, with campaign funds managed through smart contracts rather than a centralized intermediary.

## 🚀 Live Demo

[Open Crowd Fund](https://sstutiiii.github.io/crowdfunding-dapp/)

## 📌 Project Overview

Traditional crowdfunding platforms rely on centralized organizations to manage contributions and distribute funds. Crowd Fund explores a decentralized alternative using blockchain technology.

The application uses Ethereum smart contracts to manage campaign creation, contributions, withdrawal conditions and refunds.

### How It Works

1. A creator creates a campaign with a funding goal and deadline.
2. Contributors support campaigns by sending ETH.
3. Once the deadline passes:
   - If the funding goal is reached, the creator can withdraw the funds.
   - If the funding goal is not reached, contributors can claim refunds.

## ✨ Key Features

- Create fundraising campaigns with funding goals and deadlines.
- View available campaigns.
- Contribute ETH using MetaMask.
- Execute campaign funding rules through Solidity smart contracts.
- Manage successful campaign withdrawals and unsuccessful campaign refunds at the contract level.
- Connect the frontend to Ethereum using ethers.js.
- Maintain browser-side transaction history using localStorage.

**Development status:** The smart contract has been compiled and its core funding, withdrawal and refund logic has been tested locally. Some frontend interactions, including withdrawal, refunds, contribution lookup and campaign lookup, are not yet implemented. This project is currently a prototype and is not production-ready.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Solidity 0.8.19 | Smart contract development |
| HTML5 | Frontend structure |
| CSS3 | User interface styling |
| JavaScript | Frontend functionality |
| ethers.js 5.7.2 | Blockchain interaction |
| MetaMask | Wallet connection and transaction signing |
| Ganache | Local Ethereum development blockchain |
| Remix IDE | Smart contract compilation and deployment |
| localStorage | Browser-side transaction history |

## 🏗️ Application Architecture

The application follows a frontend-to-blockchain architecture:

- **Frontend:** HTML, CSS and JavaScript provide the user interface.
- **Wallet:** MetaMask allows users to connect their wallets and approve transactions.
- **Blockchain interaction:** ethers.js connects the frontend to the Ethereum network.
- **Smart contract:** Solidity enforces campaign and fund-management rules.
- **Local storage:** Browser localStorage maintains transaction history.

## 🔐 Smart Contract and Security

The smart contract contains checks for campaign funding conditions, deadlines and withdrawal/refund eligibility.

An important security consideration is that the payout functions update campaign records before transferring funds. This follows the Checks-Effects-Interactions pattern and helps protect against reentrancy attacks.

## 📂 Project Structure

```text
Crowd-Fund/
│
├── index.html
├── style.css
├── app.js
├── sol file.txt
└── history.csv
```

The contract source should be renamed to `CrowdFunding.sol` for clarity.

## ⚙️ Running Locally

1. Clone the repository:

```bash
git clone https://github.com/sstutiiii/crowdfunding-dapp
```

2. Open the project directory.

3. Start a local Ethereum blockchain using Ganache.

4. Compile and deploy the Solidity contract using Remix or your configured development environment.

5. Configure the deployed contract address and matching ABI in `app.js`.

6. Connect MetaMask to the appropriate network.

7. Open `index.html` using a local development server.

## ⚠️ Current Limitations

- Withdrawal and refund interactions are not yet connected to the frontend.
- Contribution lookup and campaign lookup buttons require implementation.
- Frontend input rendering needs XSS protection.
- Network and wallet account-change handling need improvement.
- Transaction history is browser-specific rather than blockchain-derived.
- Additional testing and security review are needed before production use.

## 🎯 Future Improvements

- Complete all missing frontend interactions.
- Improve wallet and network handling.
- Strengthen frontend security against injection attacks.
- Improve campaign retrieval and scalability.
- Add comprehensive automated testing.
- Improve transaction history using blockchain events.

## 👩‍💻 Author

**Stuti Sharma**

B.Sc. (Hons.) Computer Science

[GitHub Profile](https://github.com/sstutiiii)

---

*Built as a learning project to explore blockchain development, Solidity smart contracts and decentralized application architecture.*
