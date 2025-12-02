# Stripe Infrastructure as Code

This document describes how Stripe resources are managed as code using the Stripe CLI and configuration files.

## Overview

Stripe resources (products, prices, webhooks) are defined in code and deployed using the Stripe CLI. This ensures:
- Version control of all Stripe configuration
- Reproducible deployments
- Environment parity (staging/production)
- Easy rollback capabilities

## Stripe Resources

### Products

Products are defined in `stripe/products.yaml`:

```yaml
# stripe/products.yaml
products:
  - name: Pro Subscription
    description: Pro tier subscription
    metadata:
      tier: pro
      environment: production
  
  - name: Enterprise Subscription
    description: Enterprise tier subscription
    metadata:
      tier: enterprise
      environment: production
```

### Prices

Prices are defined alongside products:

```yaml
# stripe/prices.yaml
prices:
  - product: Pro Subscription
    unit_amount: 2900  # $29.00 in cents
    currency: usd
    recurring:
      interval: month
    metadata:
      tier: pro
  
  - product: Pro Subscription
    unit_amount: 29000  # $290.00 in cents (annual)
    currency: usd
    recurring:
      interval: year
    metadata:
      tier: pro
      billing: annual
```

### Webhooks

Webhook endpoints are configured:

```yaml
# stripe/webhooks.yaml
webhooks:
  - url: https://api.example.com/api/webhooks/stripe
    events:
      - checkout.session.completed
      - customer.subscription.created
      - customer.subscription.updated
      - customer.subscription.deleted
      - invoice.payment_succeeded
      - invoice.payment_failed
    description: Main webhook endpoint
```

## Configuration Management

### Environment-Specific Config

```typescript
// stripe/config.ts
export const stripeConfig = {
  development: {
    apiKey: process.env.STRIPE_TEST_SECRET_KEY,
    webhookSecret: process.env.STRIPE_TEST_WEBHOOK_SECRET,
    products: {
      pro: 'prod_test_pro',
      enterprise: 'prod_test_enterprise',
    },
  },
  production: {
    apiKey: process.env.STRIPE_LIVE_SECRET_KEY,
    webhookSecret: process.env.STRIPE_LIVE_WEBHOOK_SECRET,
    products: {
      pro: 'prod_live_pro',
      enterprise: 'prod_live_enterprise',
    },
  },
};
```

### Stripe Client Initialization

```typescript
// services/stripe.ts
import Stripe from 'stripe';

const config = stripeConfig[process.env.NODE_ENV || 'development'];

export const stripe = new Stripe(config.apiKey, {
  apiVersion: '2023-10-16',
  typescript: true,
});
```

## Deployment

### Stripe CLI Setup

```bash
# Install Stripe CLI
brew install stripe/stripe-cli/stripe

# Login
stripe login

# Link project
stripe link
```

### Deployment Script

```bash
#!/bin/bash
# scripts/deploy-stripe.sh

ENVIRONMENT=${1:-development}

if [ "$ENVIRONMENT" == "production" ]; then
  STRIPE_API_KEY=$STRIPE_LIVE_SECRET_KEY
else
  STRIPE_API_KEY=$STRIPE_TEST_SECRET_KEY
fi

# Deploy products
stripe products create --file stripe/products.yaml

# Deploy prices
stripe prices create --file stripe/prices.yaml

# Sync webhooks
stripe webhooks sync --file stripe/webhooks.yaml

echo "Stripe resources deployed to $ENVIRONMENT"
```

### CI/CD Integration

```yaml
# .github/workflows/deploy-stripe.yml
name: Deploy Stripe Resources

on:
  push:
    paths:
      - 'stripe/**'

jobs:
  deploy-stripe:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy to Stripe
        env:
          STRIPE_API_KEY: ${{ secrets.STRIPE_TEST_SECRET_KEY }}
        run: |
          npm install -g stripe-cli
          ./scripts/deploy-stripe.sh development
```

## Version Control

### Git Repository Structure

```
stripe/
├── products.yaml
├── prices.yaml
├── webhooks.yaml
├── config.ts
└── README.md
```

### Change Management

1. **Create Feature Branch**: `feature/stripe-new-product`
2. **Update YAML Files**: Modify products/prices in YAML
3. **Test Locally**: Use Stripe test mode
4. **Create PR**: Review changes
5. **Deploy to Staging**: Deploy to Stripe test mode
6. **Verify**: Test webhook endpoints
7. **Deploy to Production**: Deploy to Stripe live mode

## Code Examples

### Creating Products Programmatically

```typescript
// scripts/create-stripe-products.ts
import { stripe } from '../services/stripe';

async function createProducts() {
  // Create Pro product
  const proProduct = await stripe.products.create({
    name: 'Pro Subscription',
    description: 'Pro tier subscription',
    metadata: {
      tier: 'pro',
    },
  });

  // Create Pro monthly price
  await stripe.prices.create({
    product: proProduct.id,
    unit_amount: 2900,
    currency: 'usd',
    recurring: {
      interval: 'month',
    },
  });

  // Create Pro annual price
  await stripe.prices.create({
    product: proProduct.id,
    unit_amount: 29000,
    currency: 'usd',
    recurring: {
      interval: 'year',
    },
  });
}
```

### Webhook Handler

```typescript
// routes/webhooks/stripe.ts
import { Request, Response } from 'express';
import { stripe } from '../../services/stripe';
import { handleCheckoutCompleted } from '../../services/stripe/handlers';

export const stripeWebhook = async (req: Request, res: Response) => {
  const sig = req.headers['stripe-signature'] as string;
  const webhookSecret = process.env.STRIPE_WEBHOOK_SECRET!;

  let event;

  try {
    event = stripe.webhooks.constructEvent(req.body, sig, webhookSecret);
  } catch (err) {
    return res.status(400).send(`Webhook Error: ${err.message}`);
  }

  // Handle the event
  switch (event.type) {
    case 'checkout.session.completed':
      await handleCheckoutCompleted(event.data.object);
      break;
    case 'customer.subscription.updated':
      await handleSubscriptionUpdated(event.data.object);
      break;
    // ... other events
  }

  res.json({ received: true });
};
```

## Testing

### Test Mode

Always test in Stripe test mode first:

```typescript
// Use test API keys
const stripe = new Stripe(process.env.STRIPE_TEST_SECRET_KEY);

// Test webhook locally
stripe listen --forward-to localhost:3000/api/webhooks/stripe
```

### Test Cards

Use Stripe test cards:
- Success: `4242 4242 4242 4242`
- Decline: `4000 0000 0000 0002`
- 3D Secure: `4000 0025 0000 3155`

## For AI Agents

When working with Stripe:
- Define all products and prices in YAML files
- Keep Stripe configuration in version control
- Use environment-specific API keys (test/live)
- Test webhook handlers locally using Stripe CLI
- Deploy to test mode before production
- Document all Stripe resource changes
- Use metadata to tag resources with environment/tier
- Implement idempotency for webhook handlers
- Validate webhook signatures
- Handle webhook failures gracefully with retries
- Never commit Stripe API keys to repository
- Use Stripe CLI for local development

