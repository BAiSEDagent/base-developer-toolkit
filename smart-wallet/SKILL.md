---
name: smart-wallet
description: "ERC-4337 Account Abstraction on Base. Smart wallets with gas sponsorship, social recovery, and seamless UX."
metadata:
  {
    "openclaw":
      {
        "emoji": "🔐",
        "requires": {},
      },
  }
---

# Smart Wallets: ERC-4337 Account Abstraction

Smart contract wallets on Base with gas sponsorship, social recovery, and enhanced UX. No seed phrases required.

## Key Contracts (Base Mainnet)
- **EntryPoint**: 0x0576a174D229E3cFA37253523E645A78A0C91B57 (ERC-4337 v0.6)
- **USDC**: 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913
- **Base RPC**: https://mainnet.base.org

## Core Features

### Gas Sponsorship (Paymaster)
```javascript
// Sponsor gas for user transactions
const userOp = {
  sender: smartWalletAddress,
  callData: encodedTransaction,
  paymasterAndData: paymasterAddress + sponsorshipData
};

// User pays nothing - paymaster covers gas
await entryPoint.handleOps([userOp], beneficiary);
```

### Social Recovery
```javascript
// Set recovery guardians (friends, family, other wallets)
await smartWallet.setGuardians([
  "0x123...abc", // Friend's address
  "0x456...def", // Family member  
  "alice.base"   // Basename
]);

// Recover wallet with guardian signatures
const recoveryTx = await smartWallet.recover(
  newOwner,
  guardianSignatures
);
```

### Batch Transactions
```javascript
// Execute multiple operations atomically
const batchTx = await smartWallet.executeBatch([
  { to: usdcAddress, value: 0, data: transferCall1 },
  { to: usdcAddress, value: 0, data: transferCall2 },
  { to: registryAddress, value: 0, data: setTextRecord }
]);
```

## Integration Patterns

### With Basenames
```javascript
// Deploy smart wallet with basename as identifier
const walletFactory = new SmartWalletFactory(entryPoint);
const wallet = await walletFactory.createAccount(
  owner,
  namehash("alice.base"), // Use basename as salt
  0 // Account index
);

// Set basename as primary name
await wallet.execute(
  reverseRegistrar,
  0,
  reverseRegistrar.interface.encodeFunctionData("setName", ["alice.base"])
);
```

### With ERC-8004 Identity
```javascript
// Link smart wallet to verified identity
await identityRegistry.linkWallet(
  identityHash,
  smartWalletAddress,
  proof
);

// Use identity for authentication
const authSignature = await smartWallet.signIdentityChallenge(challenge);
```

### With x402 Payments
```javascript
// Smart wallet pays for API access automatically
const payment = {
  from: smartWalletAddress,
  to: payee,
  amount: apiCost,
  token: usdcAddress
};

// Paymaster sponsors the gas for payment transaction
await smartWallet.executeWithPaymaster(payment, paymasterData);
```

## Deployment Pattern
```javascript
class SmartWalletDeployment {
  async deployForUser(userAddress, basename) {
    // 1. Generate deterministic address
    const salt = namehash(basename);
    const walletAddress = await factory.getAddress(userAddress, salt);
    
    // 2. Deploy if not exists
    if (await provider.getCode(walletAddress) === '0x') {
      await factory.createAccount(userAddress, salt, 0);
    }
    
    // 3. Set up basename
    await this.setBasename(walletAddress, basename);
    
    // 4. Configure guardians
    await this.setupRecovery(walletAddress, guardians);
    
    return walletAddress;
  }
}
```

## User Experience Benefits

### No Seed Phrases
- Social recovery instead of 12-word backup
- Guardian-based account restoration
- Eliminates single point of failure

### Gasless Transactions
- Paymaster covers transaction fees
- Users transact without holding ETH
- Pay fees in USDC or sponsored entirely

### Seamless Onboarding
- Email/social login options
- Progressive decentralization
- Familiar UX patterns

### Enhanced Security
- Multi-signature capabilities
- Spending limits and controls
- Time-locked operations

## When to Use This Skill

- Building user-friendly dApps with mainstream UX
- Implementing gasless transaction flows  
- Creating social recovery systems
- Enabling USDC-native payment flows
- Onboarding non-crypto users to Base
- Building enterprise-grade wallet infrastructure

Smart wallets are the foundation for mainstream Base adoption, removing the complexity barriers of traditional EOA wallets while maintaining security and decentralization.