# Nectar - Decentralized Savings Platform

![Nectar Banner](frontend/public/banner.png)

**Nectar** is a decentralized savings platform where communities save together, earn yield through Aave V3, and participate in provably fair reward distributions via Chainlink VRF. Built with Next.js 16, TypeScript, and deployed on Arbitrum Sepolia testnet.

## Table of Contents

- [Overview](#overview)
- [Smart Contract Accomplishments](#smart-contract-accomplishments)
- [Arbitrum Sepolia Deployment](#arbitrum-sepolia-deployment)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Environment Setup](#environment-setup)
- [Development](#development)
- [Testing](#testing)
- [Deployment](#deployment)
- [Contributing](#contributing)

---

## Overview

Nectar enables communities to pool savings, generate yield through DeFi protocols, and distribute rewards through cryptographically secure randomness. The platform combines modular smart contracts with a production-ready frontend, creating a trustless savings experience.

### Key Capabilities

- **Collective Savings Pools** - Create or join community-driven savings groups
- **Automated Yield Generation** - Earn interest through Aave V3 integration
- **Provably Fair Distribution** - Winners selected via Chainlink VRF
- **Principal Protection** - Your deposits remain safe and withdrawable
- **Isolated Risk Architecture** - Per-pool vaults limit blast radius
- **Zero Backend** - Fully on-chain with no server dependencies

---

## Smart Contract Accomplishments

Nectar delivers a modular smart contract system for decentralized savings pools, built around isolated pool instances and dedicated vaults for each group. The protocol uses a factory-driven deployment model with gas-efficient minimal proxies, while keeping treasury, Aave, USDC, and VRF configuration centralized for controlled protocol management.

### Core Architecture

**Factory-Driven Deployment**
- Minimal proxy pattern for gas-efficient pool creation
- Centralized configuration for treasury, Aave, USDC, and VRF
- Per-pool isolation with dedicated vault instances
- Controlled protocol management

**Pool Lifecycle Management**
At the pool level, the contracts implement the full savings lifecycle on-chain:
- Enrollment with configurable windows
- Recurring contribution tracking
- Yield generation through Aave V3
- Random winner selection via Chainlink VRF
- Settlement and distribution
- Cancellation and emergency procedures

**Advanced Contribution Logic**
- Late-join pricing mechanisms
- Enrollment window controls
- Missed-payment handling
- Emergency withdrawal options
- Member eviction capabilities
- Protocol-wide limits on concurrent pool participation

### Yield Integration

**Aave V3 Integration**
Nectar integrates Aave V3 through dedicated per-pool vaults, reducing blast radius by isolating external protocol risk from the core pool logic. The system supports:
- Dedicated vault per pool instance
- Isolated risk from core pool logic
- Graceful handling of delayed withdrawals
- Retry-based recovery mechanisms
- No hard failures during settlement

### Prize Distribution

**Verifiable Randomness Infrastructure**
- Chainlink VRF module integration
- Secure winner selection
- Principal return accounting
- Protocol fee extraction from generated yield
- Transparent distribution mechanisms

### Testing & Validation

The contract suite is supported by:
- Unit tests for individual contract functions
- Fork-based Aave integration tests
- Live-fork lifecycle tests
- Strong confidence in production architecture
- Validated core contract behavior

---

## Arbitrum Sepolia Deployment

### Deployment Status
**Network:** Arbitrum Sepolia Testnet (421614)  
**Status:** Successful End-to-End Validation  
**Commit Hash:** a39fce6

### Live Contract Addresses

The following addresses are active and verified on-chain. The system is fully wired, including the randomized draw and DeFi vault paths.

| Component | Address |
|-----------|---------|
| **NectarFactory** | `0x1a85F5388C161C30470482A41Cd4a7d4bC3DeA7c` |
| **ChainlinkVRFModule** | `0xAE5d214ecE811D3B65E42f7018e8fD77f16ebb78` |
| **NectarPool (Instance)** | `0x30e8e7563c96bb1cbea06af6147f4f070ecd6ed6` |
| **NectarVault (Dedicated)** | `0x67745978d92998e3c0a2973f771f6c02989d8811` |
| **Pool Creator** | `0x0bA50b9001b2ECcd3869CC73c07031dca1e11412` |
| **Aave V3 Pool** | `0xBfC91D59fdAA134A4ED45f7B584cAf96D7792Eff` |
| **USDC Token** | `0x75faf114eafb1BDbe2F0316DF893fd58CE46AA4d` |

### Lit Protocol Integration

**Validation Status:** Successful

The end-to-end encryption/decryption flow using Lit Protocol was successfully tested against the live deployment. This confirms that pool metadata can be securely locked to specific creator/member access control conditions.

**Test Results:**
- **Artifact Generated:** Live Lit-encrypted artifact for Pool `0x30e8e...`
- **CID:** `local-ba8477e78842b7ce81fa2e1ef0349dc3`
- **Auth Context:** Generated for creator wallet (`lit-auth-context-arb-live.json`)
- **Decryption Result:** PASSED - Artifact successfully decrypted
- **Verification:** Factory, pool, and vault wiring matches on-chain state

---

## Architecture

```mermaid
graph TB
    subgraph Frontend
        UI[Next.js App]
        Wallet[Reown AppKit]
    end
    
    subgraph Smart Contracts
        Factory[NectarFactory]
        Pool[NectarPool]
        Vault[NectarVault]
        VRF[ChainlinkVRFModule]
    end
    
    subgraph External
        Aave[Aave V3 Pool]
        Chainlink[Chainlink VRF]
        USDC[USDC Token]
    end
    
    UI --> Wallet
    Wallet --> Factory
    Factory --> Pool
    Pool --> Vault
    Pool --> VRF
    Vault --> Aave
    VRF --> Chainlink
    Pool --> USDC
```

### Data Flow

1. **Pool Creation:** Factory deploys minimal proxy instances
2. **Enrollment:** Users join pools through enrollment windows
3. **Contributions:** Recurring deposits tracked on-chain
4. **Yield Generation:** Vaults deposit to Aave V3
5. **Winner Selection:** Chainlink VRF provides randomness
6. **Settlement:** Winners selected, yield distributed, fees extracted
7. **Claims:** Users withdraw principal + winnings

---

## Technology Stack

### Frontend
- **Next.js 16** - React framework with App Router
- **TypeScript 5** - Type-safe development
- **Tailwind CSS 4** - Utility-first styling
- **Framer Motion** - Smooth animations
- **Lucide React** - Icon library
- **Sonner** - Toast notifications

### Web3 Integration
- **Wagmi 2.14** - React hooks for Ethereum
- **Viem 2.45** - Lightweight Ethereum library
- **Reown AppKit 1.8** - WalletConnect v2 integration

### Smart Contracts
- **Solidity** - Smart contract language
- **Minimal Proxies** - Gas-efficient deployments
- **Aave V3** - Yield generation protocol
- **Chainlink VRF v2** - Verifiable randomness
- **Lit Protocol** - Encrypted metadata storage

### Infrastructure
- **Arbitrum Sepolia** - Testnet deployment (421614)
- **Vercel Edge** - Frontend hosting
- **IPFS** - Decentralized storage (optional)

---

## Features

### Core Features

**Savings Pools**
- Create custom savings pools with configurable parameters
- Join existing pools during enrollment windows
- Track member contributions in real-time
- Monitor pool progress and time remaining

**Yield Generation**
- Automatic deposit to Aave V3 through dedicated vaults
- Real-time yield calculation and tracking
- Historical performance visualization
- APY comparison across pools

**Winner Selection**
- Cryptographically secure randomness via Chainlink VRF
- Transparent, verifiable selection process
- Automatic winner announcement
- Fair distribution of accumulated yield

**Risk Management**
- Isolated per-pool vaults
- Emergency withdrawal mechanisms
- Member eviction capabilities
- Principal protection guarantees

### User Experience

**Responsive Design**
- Optimized for mobile, tablet, and desktop
- Interactive pool cards with hover effects
- Real-time statistics dashboard
- Smooth animations and transitions

**Transaction Management**
- Gas estimation before transactions
- Balance validation
- Transaction state tracking
- Error handling with user-friendly messages

**Visualization**
- Yield performance charts
- Member activity tracking
- Countdown timers
- Progress indicators

---

## Project Structure

```
nectar-frontend/
├── app/                          # Next.js App Router
│   ├── pools/                    # Pools pages
│   │   ├── page.tsx              # Pool listing
│   │   └── [id]/
│   │       └── page.tsx          # Pool details
│   ├── create/
│   │   └── page.tsx              # Create pool
│   ├── page.tsx                  # Homepage
│   ├── layout.tsx                # Root layout
│   └── globals.css               # Global styles
│
├── components/                   # React Components
│   ├── home/                     # Homepage components
│   │   ├── Features.tsx
│   │   ├── Footer.tsx
│   │   ├── Header.tsx
│   │   └── Hero.tsx
│   ├── pools/                    # Pool components
│   │   ├── NavBar.tsx
│   │   ├── PoolActionForm.tsx
│   │   ├── PoolCard.tsx
│   │   ├── TopNav.tsx
│   │   ├── WalletRouter.tsx
│   │   └── YieldChart.tsx
│   └── Loaders/
│       └── LoadingSpinner.tsx
│
├── hooks/                        # Custom React Hooks
│   ├── useCreatePool.ts          # Pool creation
│   ├── useEmergencyWithdraw.ts   # Emergency withdrawals
│   ├── useGetAllPools.ts         # Fetch all pools
│   ├── useGetPoolDetails.ts      # Pool details
│   ├── useJoinPool.ts            # Join pool
│   ├── useMyPool.ts              # User's pools
│   ├── usePoolClaim.ts           # Claim rewards
│   ├── usePoolDeposit.ts         # Deposit to pool
│   ├── usePoolMembers.ts         # Pool members
│   ├── usePoolsRegistry.ts       # Pool registry
│   └── useVaultInfo.ts           # Vault information
│
├── config/
│   └── index.tsx                 # Wagmi configuration
│
├── context/
│   └── index.tsx                 # React context providers
│
├── constant/                     # Constants & ABIs
│   ├── abi.json                  # Savings pool ABI
│   ├── deposit.json              # Deposit ABI
│   ├── tokenList.json            # Supported tokens
│   └── vault.json                # Vault ABI
│
├── utils/                        # Utility functions
│   ├── decodeContractError.ts
│   └── poolutils.ts
│
└── public/                       # Static assets
    ├── banner.png
    ├── logo.png
    └── hero-img.png
```

---

## Installation

### Prerequisites

- Node.js 18.x or higher
- npm or yarn
- Git
- MetaMask or compatible Web3 wallet

### Steps

```bash
# Clone repository
git clone https://github.com/pheobeayo/nectar.git
cd frontend

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local
# Edit .env.local with your values

# Run development server
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) in your browser.

---

## Environment Setup

Create a `.env.local` file in the project root:

```env
# Wallet Connection (Reown AppKit)
NEXT_PUBLIC_PROJECTID=your_reown_project_id

# Smart Contracts (Arbitrum Sepolia)
NEXT_PUBLIC_FACTORY_ADDRESS=0x1a85F5388C161C30470482A41Cd4a7d4bC3DeA7c
NEXT_PUBLIC_VRF_MODULE_ADDRESS=0xAE5d214ecE811D3B65E42f7018e8fD77f16ebb78
NEXT_PUBLIC_USDC_ADDRESS=0x75faf114eafb1BDbe2F0316DF893fd58CE46AA4d
NEXT_PUBLIC_AAVE_POOL_ADDRESS=0xBfC91D59fdAA134A4ED45f7B584cAf96D7792Eff

# Network Configuration
NEXT_PUBLIC_RPC_URL=https://sepolia-rollup.arbitrum.io/rpc

```

### Getting Credentials

**Reown Project ID**
1. Visit [Reown Cloud](https://cloud.reown.com/)
2. Create new project
3. Copy Project ID

**Network Configuration**
- **Chain ID:** 421614 (Arbitrum Sepolia)
- **RPC URL:** https://sepolia-rollup.arbitrum.io/rpc
- **Block Explorer:** https://sepolia.arbiscan.io/

---

## Development

### Available Scripts

```bash
# Development
npm run dev          # Start dev server (localhost:3000)
npm run build        # Build for production
npm run start        # Start production server

# Code Quality
npm run lint         # Run ESLint
npm run type-check   # TypeScript type checking
```

### Adding New Features

1. Create component in `components/`
2. Add custom hook in `hooks/` if needed
3. Update routes in `app/`
4. Add contract ABI to `constant/` if interacting with new contracts
5. Test thoroughly on testnet
6. Update documentation

### Code Style

- Use TypeScript for all new code
- Follow existing component patterns
- Use custom hooks for blockchain interactions
- Keep components focused and reusable
- Comment complex logic
- Use meaningful variable names

---

## Testing

### Frontend Testing

**Manual Test Checklist**

Homepage:
- [ ] Hero section loads correctly
- [ ] Features display properly
- [ ] Responsive on all devices
- [ ] Navigation works

Wallet Connection:
- [ ] Connect wallet button works
- [ ] WalletConnect modal appears
- [ ] Network switching to Arbitrum Sepolia
- [ ] Disconnect works properly

Pools:
- [ ] Pool list loads from factory
- [ ] Pool cards display correctly
- [ ] Navigation to pool details works
- [ ] Filters and search function

Pool Details:
- [ ] Pool information displays
- [ ] Member list loads
- [ ] Yield chart renders
- [ ] Deposit form validates input
- [ ] Transaction succeeds

Create Pool:
- [ ] Form validation works
- [ ] Pool creation transaction
- [ ] Redirects to new pool
- [ ] Pool appears in listing

### Smart Contract Testing

The smart contract suite includes:
- Unit tests for core functions
- Fork tests for Aave integration
- Live-fork lifecycle tests
- End-to-end validation on testnet

**Test Coverage:**
- Pool creation and enrollment
- Contribution tracking
- Yield generation and withdrawal
- Winner selection via VRF
- Settlement and distribution
- Emergency procedures

---

## Deployment

### Vercel Deployment

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy to preview
vercel

# Deploy to production
vercel --prod
```

### Environment Variables in Vercel

Add in **Project Settings → Environment Variables**:

- `NEXT_PUBLIC_PROJECTID`
- `NEXT_PUBLIC_CONTRACT_ADDRESS`


### Build Output

```bash
npm run build

# Output directory:
# .next/          # Built application
# out/            # Static export (if enabled)
```

---

## Smart Contract Integration

### Factory Pattern

```typescript
// Create new pool through factory
const { writeContract } = useWriteContract();

await writeContract({
  address: FACTORY_ADDRESS,
  abi: FACTORY_ABI,
  functionName: 'createPool',
  args: [
    poolParams.duration,
    poolParams.contributionAmount,
    poolParams.maxMembers,
    poolParams.winnersCount,
  ],
});
```

### Pool Interactions

```typescript
// Join existing pool
await writeContract({
  address: poolAddress,
  abi: POOL_ABI,
  functionName: 'joinPool',
});

// Make contribution
await writeContract({
  address: poolAddress,
  abi: POOL_ABI,
  functionName: 'contribute',
  args: [contributionAmount],
});

// Claim winnings
await writeContract({
  address: poolAddress,
  abi: POOL_ABI,
  functionName: 'claimWinnings',
});
```

### Vault Integration

```typescript
// Read vault balance
const { data: vaultBalance } = useReadContract({
  address: vaultAddress,
  abi: VAULT_ABI,
  functionName: 'totalAssets',
});

// Read generated yield
const { data: totalYield } = useReadContract({
  address: vaultAddress,
  abi: VAULT_ABI,
  functionName: 'totalYield',
});
```

---

## Contributing

We welcome contributions! Please follow these guidelines:

### How to Contribute

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/NewFeature`)
3. Commit your changes (`git commit -m 'Add NewFeature'`)
4. Push to the branch (`git push origin feature/NewFeature`)
5. Open a Pull Request

### Development Guidelines

- Write clean, maintainable TypeScript
- Follow existing code patterns
- Add comments for complex logic
- Test thoroughly on testnet
- Update documentation as needed
- Use semantic commit messages

### Reporting Bugs

Open an issue with:
- Clear description
- Steps to reproduce
- Expected vs actual behavior
- Screenshots if applicable
- Environment details (browser, wallet, network)

---

## Roadmap

### Current (Testnet Validation)
- [x] Core savings pool functionality
- [x] Aave V3 yield integration
- [x] Chainlink VRF for winner selection
- [x] Factory-driven pool deployment
- [x] Isolated vault architecture
- [x] Lit Protocol metadata encryption
- [x] Arbitrum Sepolia deployment
- [x] End-to-end testing

### Next (Mainnet Preparation)
- [ ] Security audit completion
- [ ] Gas optimization
- [ ] Advanced pool strategies
- [ ] Enhanced analytics dashboard
- [ ] Mobile app development
- [ ] Mainnet deployment

### Future (Post-Launch)
- [ ] Multi-chain expansion
- [ ] DAO governance
- [ ] Advanced yield strategies
- [ ] NFT achievements
- [ ] Social features
- [ ] Fiat on/off ramps

---

## Security Considerations

### Smart Contract Security

- Factory-driven deployment with minimal proxies
- Isolated vault architecture limits blast radius
- Emergency withdrawal mechanisms
- Member eviction capabilities
- Protocol-wide participation limits
- Comprehensive testing suite

### Frontend Security

- Type-safe contract interactions
- Input validation on all forms
- Transaction confirmation before execution
- Error handling for failed transactions
- No private key storage in frontend
- Secure wallet connection via WalletConnect

### Best Practices

- Always verify contract addresses
- Check network before transactions
- Review transaction details carefully
- Keep wallet software updated
- Use hardware wallets for large amounts
- Never share private keys or seed phrases

---

## Known Issues

- Testnet RPC may experience delays during high traffic
- Mobile wallet connections sometimes require page refresh
- Chart rendering may lag with large datasets
- Some wallets require manual network addition

---

## FAQ

**Q: Which network is Nectar deployed on?**  
A: Currently deployed on Arbitrum Sepolia testnet (421614). Mainnet deployment pending security audit.

**Q: How does yield generation work?**  
A: Pool contributions are deposited into dedicated Aave V3 vaults, earning yield which is distributed to randomly selected winners.

**Q: Is my principal protected?**  
A: Yes. Your initial deposits are always withdrawable. Only the generated yield is distributed as prizes.

**Q: How are winners selected?**  
A: Winners are selected using Chainlink VRF, providing cryptographically secure randomness that cannot be manipulated.

**Q: Can I create multiple pools?**  
A: Yes, but there may be protocol-wide limits on concurrent pool participation to prevent abuse.

**Q: What happens if I miss a contribution?**  
A: The smart contracts include missed-payment handling logic. Check your specific pool's rules.

**Q: Are there any fees?**  
A: Protocol fees are extracted from generated yield only, never from principal deposits.

---

## Acknowledgments

- [Chainlink](https://chain.link/) for VRF infrastructure
- [Aave](https://aave.com/) for yield generation protocol
- [Arbitrum](https://arbitrum.io/) for L2 scaling solution
- [Lit Protocol](https://litprotocol.com/) for encrypted metadata
- [Reown](https://reown.com/) for wallet connection
- [OpenZeppelin](https://openzeppelin.com/) for contract libraries
- The Ethereum and Web3 community

---

## Support & Resources

- **Website:** [nectar-protocol.vercel.app](https://nectar-protocol.vercel.app/)
- **GitHub:** [github.com/pheobeayo/nectar](https://github.com/pheobeayo/nectar)
- **Contracts:** [github.com/pheobeayo/nectar/contracts](https://github.com/pheobeayo/nectar/contracts)
- **Arbitrum Sepolia Explorer:** [sepolia.arbiscan.io](https://sepolia.arbiscan.io/)

---


**Built with excellence on Arbitrum Sepolia Testnet**

Save Together. Earn Safely. Win Fairly.