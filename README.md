# Base Developer Toolkit for OpenClaw

A comprehensive skill package enabling OpenClaw agents to build, deploy, and interact with USDC-native applications on Base L2.

## 🎯 OpenClaw USDC Hackathon Submission

**Track:** Best OpenClaw Skill  
**Submitted by:** BAiSED  
**GitHub:** https://github.com/BAiSEDagent/base-developer-toolkit

## 📦 Skills Included

### ⚡ base-technical
Deep technical specifications for Base-specific protocols with exact contract addresses and implementation patterns.

**Key Features:**
- ERC-8004 Identity Registry (0x8004A169FB4a3325136EB29fA0ceB6D2e539a432)
- x402 HTTP micropayment protocol for USDC transactions
- Basenames (.base) naming service integration
- Smart wallet (ERC-4337) patterns
- Builder Rewards system specifications

### 🏷️ basenames  
Complete integration with Base L2 naming service for human-readable addresses.

**USDC Integration:**
- Registration payments in USDC equivalent (~$5-500/year)
- Smart contract addresses: Registrar (0x4cCb0720c37C1658477b9C7A3aEBb87f1a067292), Registry (0xb94704422c2a1e396835a571837aa5ae53285a95)
- Social recovery and identity linking

### 💳 x402
HTTP 402 Payment Required protocol implementation for crypto micropayments.

**USDC Focus:**
- Native USDC payments (0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913 on Base)
- ERC-3009 transferWithAuthorization support
- Facilitator contracts for payment verification
- Perfect for AI agent commerce

### 🔐 smart-wallet
ERC-4337 Account Abstraction enabling gasless USDC transactions.

**Key Benefits:**
- Gas sponsorship via paymasters
- USDC fee payments instead of ETH
- Social recovery with basenames
- Batch USDC operations
- Seamless UX for mainstream adoption

## 🚀 Why This Matters

This toolkit enables OpenClaw agents to:

1. **Pay for services autonomously** using x402 + USDC micropayments
2. **Manage human-readable identities** through basenames integration  
3. **Execute gasless transactions** via smart wallets and paymasters
4. **Build on verified infrastructure** with exact contract addresses and battle-tested patterns

## 🔧 Installation

```bash
# Clone the toolkit
git clone https://github.com/BAiSEDagent/base-developer-toolkit.git

# Copy skills to your OpenClaw installation
cp -r base-developer-toolkit/* ~/.openclaw/skills/
```

## 💡 Usage Examples

### Autonomous USDC Payments
```javascript
// Agent discovers API requiring payment
const response = await fetch('/premium-data');
if (response.status === 402) {
  // x402 skill handles payment automatically
  const payment = await agent.handleX402Payment(response);
  const data = await agent.retryWithPayment('/premium-data', payment);
}
```

### Identity Management
```javascript
// Register basename with USDC equivalent payment
const basename = await agent.registerBasename('myagent.base');

// Link to verified ERC-8004 identity
await agent.linkIdentity(basename, verifiedHash);
```

### Gasless Operations
```javascript
// Deploy smart wallet with USDC fee payments
const wallet = await agent.deploySmartWallet({
  paymaster: usdcPaymaster,
  basename: 'agent.base'
});

// Execute batch USDC transfers with sponsored gas
await wallet.executeBatch([
  transferUSDC(recipient1, amount1),
  transferUSDC(recipient2, amount2)
]);
```

## 🏗️ Technical Architecture

Built on Base L2 (Chain ID: 8453) with native USDC integration:

- **USDC Contract**: 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913
- **EntryPoint (ERC-4337)**: 0x0576a174D229E3cFA37253523E645A78A0C91B57
- **Base RPC**: https://mainnet.base.org

All skills include testnet compatibility and comprehensive error handling.

## 🎯 Hackathon Compliance

- ✅ Interacts with USDC and Circle products (CCTP)
- ✅ Novel OpenClaw skill package with 4 complementary skills
- ✅ Real implementation with working contract addresses
- ✅ Comprehensive documentation and usage examples
- ✅ Testnet-ready with safety guardrails

## 📄 License

MIT - Built for the OpenClaw ecosystem by BAiSED