# XIVIX Digital Land Registry

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![GitHub](https://img.shields.io/badge/github-xivix-black.svg)](https://github.com/xivix/digital-land-registry)
[![Status](https://img.shields.io/badge/status-active%20development-brightgreen.svg)]()

A blockchain-powered land registry and property management system designed to bring transparency, security, and efficiency to land ownership records and dispute resolution.

## 🎯 Overview

The Digital Land Registry is a decentralized solution that leverages blockchain technology to create an immutable, transparent, and tamper-proof record of land ownership and property transactions. This system eliminates the need for intermediaries, reduces fraud, and provides a single source of truth for property records.

### Key Features

- **Immutable Ownership Records**: All property ownership data is recorded on the blockchain, creating a permanent and tamper-proof history
- **Transparent Transactions**: Every transaction is visible to authorized stakeholders, reducing corruption and disputes
- **Smart Contract Integration**: Automated property transfers and dispute resolution through self-executing contracts
- **Multi-Signature Verification**: Enhanced security through multi-signature wallet support for critical transactions
- **Document Management**: Integrated document storage for property deeds, certificates, and supporting documents
- **Dispute Resolution Framework**: Built-in mechanisms for handling property disputes with audit trails
- **User Roles & Permissions**: Granular access control for different stakeholders (landowners, registrars, dispute resolvers)
- **Real-time Notifications**: Event-driven alerts for ownership changes and transactions

## 🚀 Getting Started

### Prerequisites

- Node.js >= 18.x
- npm or yarn package manager
- Hardhat (for smart contract development)
- MetaMask or compatible Web3 wallet
- Git

### Installation

1. Clone the repository
```bash
git clone https://github.com/xivix/digital-land-registry.git
cd digital-land-registry
```

2. Install dependencies
```bash
npm install
# or
yarn install
```

3. Configure environment variables
```bash
cp .env.example .env.local
# Edit .env.local with your configuration
```

4. Start the development server
```bash
npm run dev
# or
yarn dev
```

The application will be available at `http://localhost:3000`

## 📁 Project Structure

```
digital-land-registry/
├── contracts/                  # Smart contracts
│   ├── LandRegistry.sol       # Main registry contract
│   ├── PropertyToken.sol      # ERC-721 NFT for property ownership
│   ├── DisputeResolver.sol    # Dispute resolution logic
│   └── governance/            # Governance contracts
│       └── RegistryGovernance.sol
├── scripts/                   # Deployment and utility scripts
│   ├── deploy.js             # Smart contract deployment
│   ├── seed-data.js          # Database seeding
│   └── migrations/           # Database migrations
├── src/                       # Frontend application
│   ├── components/           # Reusable React components
│   │   ├── Dashboard/
│   │   ├── PropertyCard/
│   │   ├── DisputePanel/
│   │   └── Navigation/
│   ├── pages/                # Next.js pages
│   │   ├── index.tsx         # Homepage
│   │   ├── registry.tsx      # Registry browser
│   │   ├── property/[id].tsx # Property details
│   │   ├── disputes.tsx      # Dispute management
│   │   └── admin/            # Admin panel
│   ├── services/             # API and blockchain services
│   │   ├── web3Service.ts    # Web3 interactions
│   │   ├── contractService.ts # Contract methods
│   │   ├── ipfsService.ts    # IPFS integration
│   │   └── apiService.ts     # Backend API calls
│   ├── hooks/                # Custom React hooks
│   │   ├── useWeb3.ts
│   │   ├── useContract.ts
│   │   └── useProperty.ts
│   ├── utils/                # Utility functions
│   │   ├── validators.ts
│   │   ├── formatters.ts
│   │   └── helpers.ts
│   ├── styles/               # Global styles
│   │   └── globals.css
│   ├── types/                # TypeScript definitions
│   │   └── index.ts
│   └── config/               # Configuration files
│       └── chains.ts
├── backend/                  # Backend API (Node.js/Express)
│   ├── routes/              # API routes
│   │   ├── properties.ts
│   │   ├── disputes.ts
│   │   └── auth.ts
│   ├── models/              # Database models
│   │   ├── Property.ts
│   │   ├── User.ts
│   │   └── Dispute.ts
│   ├── middleware/          # Express middleware
│   │   ├── auth.ts
│   │   └── validation.ts
│   ├── services/            # Business logic
│   │   ├── propertyService.ts
│   │   └── disputeService.ts
│   └── index.ts             # Server entry point
├── tests/                    # Test suites
│   ├── contracts/           # Smart contract tests
│   │   ├── LandRegistry.test.ts
│   │   ├── DisputeResolver.test.ts
│   │   └── PropertyToken.test.ts
│   ├── integration/         # Integration tests
│   │   └── workflow.test.ts
│   └── e2e/                 # End-to-end tests
│       └── user-flow.test.ts
├── public/                   # Static assets
│   ├── images/
│   └── icons/
├── docs/                     # Documentation
│   ├── ARCHITECTURE.md
│   ├── SMART_CONTRACTS.md
│   ├── API_REFERENCE.md
│   └── DEPLOYMENT.md
├── .github/                  # GitHub configuration
│   ├── workflows/
│   │   ├── ci.yml
│   │   ├── tests.yml
│   │   └── deploy.yml
│   └── ISSUE_TEMPLATE/
├── .env.example              # Environment variables template
├── .gitignore               # Git ignore rules
├── .eslintrc.json           # ESLint configuration
├── .prettierrc               # Prettier configuration
├── hardhat.config.ts        # Hardhat configuration
├── tsconfig.json            # TypeScript configuration
├── next.config.js           # Next.js configuration
├── package.json             # Project dependencies
└── README.md                # This file
```

## 🏗️ Architecture

### System Overview

The Digital Land Registry consists of three main layers:

**Blockchain Layer**: Smart contracts deployed on Ethereum (or compatible chains) that handle property ownership, transfers, and dispute resolution.

**Backend Layer**: Node.js/Express server providing REST APIs for frontend-blockchain interaction, database operations, and business logic.

**Frontend Layer**: Next.js React application offering user interfaces for property registry browsing, transactions, and dispute management.

### Smart Contracts

- **LandRegistry.sol**: Core contract managing property records and ownership transfers
- **PropertyToken.sol**: ERC-721 NFT representing property ownership
- **DisputeResolver.sol**: Implements voting and resolution mechanisms for disputes

## 🔧 Usage

### Register a Property

```typescript
// Frontend example
import { useContract } from '@/hooks/useContract';

const { registerProperty } = useContract();

await registerProperty({
  title: 'Property Title',
  location: 'GPS coordinates',
  owner: '0x...',
  documents: ['ipfs://...']
});
```

### File a Dispute

```typescript
const { fileDispute } = useContract();

await fileDispute({
  propertyId: 123,
  claimantAddress: '0x...',
  description: 'Ownership dispute',
  evidence: ['ipfs://...']
});
```

### Transfer Property

```typescript
const { transferProperty } = useContract();

await transferProperty({
  propertyId: 123,
  newOwner: '0x...',
  transactionHash: '0x...'
});
```

## 📚 Documentation

Comprehensive documentation is available in the `/docs` directory:

- **ARCHITECTURE.md**: Detailed system design and component interactions
- **SMART_CONTRACTS.md**: Smart contract specifications and functions
- **API_REFERENCE.md**: Backend API endpoints and usage
- **DEPLOYMENT.md**: Step-by-step deployment guide

## 🧪 Testing

Run the test suite to ensure everything works correctly:

```bash
# Run all tests
npm run test

# Run specific test file
npm run test -- tests/contracts/LandRegistry.test.ts

# Run with coverage
npm run test:coverage

# Run integration tests
npm run test:integration

# Run end-to-end tests
npm run test:e2e
```

## 🚢 Deployment

### Deploy Smart Contracts

```bash
# Compile contracts
npm run compile

# Deploy to testnet
npm run deploy:testnet

# Deploy to mainnet
npm run deploy:mainnet
```

### Deploy Frontend & Backend

```bash
# Build frontend
npm run build:frontend

# Deploy to Vercel (frontend)
npm run deploy:vercel

# Deploy backend to server
npm run deploy:backend
```

See `DEPLOYMENT.md` for detailed instructions.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 📞 Support & Community

- **Issues**: [GitHub Issues](https://github.com/XIVIX-Official/digital-land-registry/issues)
- **Discussions**: [GitHub Discussions](https://github.com/XIVIX-Official/digital-land-registry/discussions)

---

**Powered by XIVIX**