---
name: x402
description: "HTTP 402 Payment Required protocol for crypto micropayments. Servers request payment via 402 response, clients pay onchain."
metadata:
  {
    "openclaw":
      {
        "emoji": "💳",
        "requires": {},
      },
  }
---

# x402: HTTP 402 Micropayment Protocol

Resurrects the HTTP 402 Payment Required status code for crypto micropayments. Frictionless payments for both humans and AI agents.

## Payment Flow

1. **Client request**: `GET /data` → normal HTTP request
2. **402 Response**: Server returns `HTTP/1.1 402 Payment Required` with `PAYMENT-REQUIRED` header
3. **Payment selection**: Client decodes header, chooses payment option, constructs `PaymentPayload`  
4. **Payment submission**: Client re-sends original request with `PAYMENT-SIGNATURE` header
5. **Settlement**: Server verifies via facilitator contract, settles payment, returns content

## Protocol Headers

### PAYMENT-REQUIRED (server → client)
Base64-encoded JSON with:
- `amount` - payment amount in wei
- `currency` - token address (typically USDC: 0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913)
- `acceptedMethods` - e.g., `["erc3009", "permit2"]`
- `expiry` - payment deadline timestamp
- `paymentId` - opaque identifier

### PAYMENT-SIGNATURE (client → server)
Base64-encoded JSON with:
- `paymentId` - from original PAYMENT-REQUIRED
- `method` - chosen payment method
- `signature` - cryptographic proof of payment
- `amount` - payment amount
- `currency` - token address

### PAYMENT-RESPONSE (server → client)
Base64-encoded JSON with:
- `status` - "settled" | "pending" | "failed"
- `txHash` - settlement transaction hash
- `facilitator` - facilitator contract address

## Implementation Example

### Client Implementation
```javascript
class X402Client {
  async request(url) {
    let response = await fetch(url);
    
    if (response.status === 402) {
      // Handle payment required
      const paymentHeader = response.headers.get('PAYMENT-REQUIRED');
      const paymentInfo = JSON.parse(atob(paymentHeader));
      
      // Create payment signature
      const paymentPayload = await this.createPayment(paymentInfo);
      
      // Retry with payment
      response = await fetch(url, {
        headers: {
          'PAYMENT-SIGNATURE': btoa(JSON.stringify(paymentPayload))
        }
      });
    }
    
    return response;
  }
  
  async createPayment(paymentInfo) {
    // ERC-3009 transferWithAuthorization signature
    const signature = await this.signPayment({
      from: this.wallet.address,
      to: paymentInfo.recipient,
      value: paymentInfo.amount,
      validAfter: 0,
      validBefore: paymentInfo.expiry,
      nonce: await this.getNonce()
    });
    
    return {
      paymentId: paymentInfo.paymentId,
      method: 'erc3009',
      signature: signature,
      amount: paymentInfo.amount,
      currency: paymentInfo.currency
    };
  }
}
```

### Server Implementation
```javascript
class X402Server {
  handleRequest(req, res) {
    const paymentSignature = req.headers['payment-signature'];
    
    if (!paymentSignature && this.requiresPayment(req)) {
      // Send 402 Payment Required
      const paymentInfo = {
        amount: this.getPrice(req),
        currency: USDC_ADDRESS,
        acceptedMethods: ['erc3009', 'permit2'],
        expiry: Date.now() + 300000, // 5 minutes
        paymentId: this.generatePaymentId()
      };
      
      res.status(402)
         .header('PAYMENT-REQUIRED', btoa(JSON.stringify(paymentInfo)))
         .send('Payment Required');
      return;
    }
    
    if (paymentSignature) {
      // Verify and settle payment
      const payment = JSON.parse(atob(paymentSignature));
      const settled = await this.settlePayment(payment);
      
      if (settled) {
        res.header('PAYMENT-RESPONSE', btoa(JSON.stringify({
          status: 'settled',
          txHash: settled.txHash,
          facilitator: FACILITATOR_ADDRESS
        })));
        return this.serveContent(req, res);
      }
    }
    
    res.status(403).send('Payment verification failed');
  }
}
```

## Use Cases

- **API Access**: Pay-per-call for data feeds, AI services, premium APIs
- **Content Paywalls**: Micropayments for articles, reports, media
- **AI Agent Commerce**: Autonomous agents paying for services
- **Resource Access**: Computational resources, bandwidth, storage

## Integration with Base Ecosystem

- **USDC Payments**: Native USDC support on Base L2
- **ERC-8004 Identity**: Link payments to verified identities  
- **Smart Wallets**: Account abstraction for seamless UX
- **Builder Rewards**: Revenue sharing with protocol contributors

## When to Use This Skill

- Building micropayment systems
- Implementing paywalls or premium API access
- Enabling AI agent commerce
- Creating pay-per-use services
- Integrating crypto payments into existing HTTP services

x402 enables the monetization layer for the decentralized web, making it easy to charge for digital resources without complex payment infrastructure.