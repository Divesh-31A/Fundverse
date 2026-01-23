# Fundverse - Decentralized Crowdfunding Platform

A modern web3-based crowdfunding platform built with React, Vite, Tailwind CSS, and smart contracts on blockchain. Fundverse enables users to create campaigns, donate to causes, and manage withdrawals in a decentralized manner.

## 🌐 Deployed Application

Live Demo: [Fundverse](https://fundverse-10.vercel.app/)

---

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Smart Contract](#smart-contract)
- [Environment Variables](#environment-variables)
- [Scripts](#scripts)
- [Contributing](#contributing)
- [License](#license)

---

## ✨ Features

### Campaign Management
- **Create Campaigns**: Users can create fundraising campaigns with target amounts and deadlines
- **Donate**: Contributors can donate funds to active campaigns
- **Withdraw Funds**: Campaign creators can withdraw collected donations after deadline
- **Campaign Details**: View detailed information about any campaign including progress, donors, and timeline

### User Features
- **Profile**: View personal campaign history and contributions
- **Dark Mode**: Toggle between light and dark themes for comfortable viewing
- **Responsive Design**: Fully responsive UI optimized for desktop, tablet, and mobile devices
- **Real-time Updates**: Live campaign status updates and fund tracking

### Web3 Integration
- **Wallet Connection**: Connect via MetaMask or other Web3 wallets
- **Smart Contract Integration**: Secure fund management through blockchain
- **Transparent Transactions**: All donations and withdrawals are recorded on-chain

---

## 🛠 Tech Stack

### Frontend
- **React 18.2**: UI library
- **Vite 3**: Build tool and dev server
- **Tailwind CSS 3.3**: Utility-first CSS framework
- **React Router v6**: Client-side routing
- **React Toastify**: Notifications
- **React Helmet**: Document head management
- **React Jazzicon**: Wallet address avatars
- **ThirdWeb SDK**: Web3 integration

### Backend/Smart Contracts
- **Solidity 0.8.9**: Smart contract language
- **Hardhat**: Ethereum development environment
- **ZKSync**: Layer 2 scaling solution
- **ThirdWeb Deploy**: Contract deployment and management

---

## 📁 Project Structure

```
Fundverse/
├── client/                 # React frontend application
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Page components (Home, Profile, CreateCampaign, etc.)
│   │   ├── context/       # React context for global state
│   │   ├── utils/         # Utility functions
│   │   ├── constants/     # Application constants
│   │   ├── assets/        # Images and static files
│   │   └── App.jsx        # Main App component
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   └── index.html
│
├── web3/                  # Smart contracts
│   ├── contracts/
│   │   └── CrowdFunding.sol  # Main crowdfunding contract
│   ├── hardhat.config.js
│   ├── package.json
│   └── artifacts-zk/      # Compiled contract artifacts
│
└── README.md
```

---

## 🚀 Installation

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn package manager
- A Web3 wallet (MetaMask recommended)

### Clone the Repository
```bash
git clone <repository-url>
cd Fundverse
```

### Setup Frontend
```bash
cd client
npm install
# or
yarn install
```

### Setup Smart Contracts
```bash
cd ../web3
npm install
# or
yarn install
```

---

## 💻 Usage

### Development

#### Run Frontend Development Server
```bash
cd client
npm run dev
# or
yarn dev
```
The application will be available at `http://localhost:5173`

#### Deploy Smart Contract
```bash
cd web3
npm run deploy
```

### Production Build

#### Build Frontend
```bash
cd client
npm run build
# or
yarn build
```

The optimized build will be generated in the `dist/` directory.

---

## 📜 Smart Contract

### CrowdFunding.sol

The main smart contract handles:

**Core Functions:**
- `createCampaign()` - Create a new fundraising campaign
- `donateToCampaign()` - Contribute funds to a campaign
- `getRefund()` - Request refund for active campaigns (before deadline)
- `withdraw()` - Campaign owner withdraws collected funds after deadline

**Campaign Structure:**
- Owner address
- Campaign name, category, title, and description
- Target amount and deadline
- Amount collected
- Image URL
- Array of donators and their donation amounts

**Security Features:**
- Manager authorization for sensitive operations
- Input validation for null values
- Deadline verification
- Minimum donation requirement
- Authorization checks for withdrawals

---

## 🔐 Environment Variables

### Frontend (.env)
```
VITE_CONTRACT_ADDRESS=<Your_Contract_Address>
VITE_CHAIN_ID=<Chain_ID>
```

### Backend (.env)
```
THIRDWEB_SECRET_KEY=<Your_ThirdWeb_Secret_Key>
```

---

## 📦 Scripts

### Client Scripts
```bash
npm run dev      # Start development server
npm run build    # Build for production
npm run preview  # Preview production build locally
npm run deploy   # Deploy to ThirdWeb
```

### Web3 Scripts
```bash
npm run build    # Detect contract changes
npm run deploy   # Deploy contract to blockchain
npm run release  # Release contract version
```

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

**Happy Fundraising! 🎉**
