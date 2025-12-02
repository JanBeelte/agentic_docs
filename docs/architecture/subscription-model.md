# Subscription Model

This document describes the subscription and billing architecture using Stripe.

## Subscription Tiers

### Free Tier

- **Features**: 
  - Basic features access
  - Limited API requests (1000/month)
  - Community support
  - 5GB storage
- **Pricing**: $0/month
- **Limits**: 
  - 10 posts per month
  - 100 API requests per day
  - Basic analytics

### Pro Tier

- **Features**:
  - All Free tier features
  - Unlimited API requests
  - Priority support
  - 50GB storage
  - Advanced analytics
  - Custom branding
- **Pricing**: $29/month or $290/year (save 17%)
- **Limits**: 
  - Unlimited posts
  - Unlimited API requests
  - Advanced features access

### Enterprise Tier

- **Features**:
  - All Pro tier features
  - Dedicated support
  - Custom integrations
  - SLA guarantee
  - 500GB+ storage
  - White-label options
- **Pricing**: Custom pricing (contact sales)
- **Limits**: None

## Subscription Lifecycle

### 1. Sign Up

1. User selects subscription tier
2. Frontend redirects to Stripe Checkout
3. User enters payment information
4. Stripe processes payment
5. Stripe webhook notifies backend of successful payment
6. Backend creates subscription record
7. Backend updates user's subscription status
8. User gains access to tier features

### 2. Active

- Subscription status: `active`
- User has full access to tier features
- Billing occurs automatically on renewal date
- Usage tracked against tier limits

### 3. Renewal

- Stripe automatically charges customer on renewal date
- Webhook received: `invoice.payment_succeeded`
- Backend extends subscription end date
- User continues with uninterrupted service

### 4. Cancellation

- User cancels subscription (immediate or end of period)
- Subscription status: `canceled` or `active` (until period end)
- User retains access until period end (if canceled_at_period_end)
- Stripe webhook: `customer.subscription.deleted`

### 5. Expiration

- Subscription period ends
- Backend checks subscription status
- If not renewed: downgrade to Free tier
- User loses premium features
- Data preserved, access limited

## Billing Integration

### Provider: Stripe

- **Integration Points**:
  - Stripe Checkout for payment collection
  - Stripe Customer Portal for subscription management
  - Stripe Webhooks for event handling
  - Stripe API for subscription operations

### Webhook Handling

Stripe sends webhooks for these events:

- `checkout.session.completed` - Payment successful, create subscription
- `customer.subscription.created` - Subscription created
- `customer.subscription.updated` - Subscription modified
- `customer.subscription.deleted` - Subscription canceled
- `invoice.payment_succeeded` - Payment processed successfully
- `invoice.payment_failed` - Payment failed, handle retry

## Subscription Data Model

### Prisma Schema

```prisma
model Subscription {
  id                String            @id @default(cuid())
  userId            String            @unique
  stripeCustomerId  String            @unique
  stripeSubscriptionId String?        @unique
  status            SubscriptionStatus
  tier              SubscriptionTier
  currentPeriodStart DateTime
  currentPeriodEnd   DateTime
  cancelAtPeriodEnd  Boolean          @default(false)
  canceledAt         DateTime?
  createdAt          DateTime         @default(now())
  updatedAt          DateTime         @updatedAt
  
  user               User              @relation(fields: [userId], references: [id], onDelete: Cascade)
}

enum SubscriptionStatus {
  ACTIVE
  CANCELED
  PAST_DUE
  UNPAID
  TRIALING
}

enum SubscriptionTier {
  FREE
  PRO
  ENTERPRISE
}
```

### TypeScript Types

```typescript
type Subscription = {
  id: string;
  userId: string;
  stripeCustomerId: string;
  stripeSubscriptionId: string | null;
  status: SubscriptionStatus;
  tier: SubscriptionTier;
  currentPeriodStart: Date;
  currentPeriodEnd: Date;
  cancelAtPeriodEnd: boolean;
  canceledAt: Date | null;
};
```

## Payment Processing

### Payment Methods

- Credit/Debit cards (Visa, Mastercard, Amex, etc.)
- ACH Direct Debit (for Enterprise)
- Bank transfers (for Enterprise)

### Processing Flow

1. **Checkout**:
   ```typescript
   // Create Stripe Checkout Session
   const session = await stripe.checkout.sessions.create({
     customer_email: user.email,
     payment_method_types: ['card'],
     line_items: [{
       price: stripePriceId, // Pro tier price ID
       quantity: 1,
     }],
     mode: 'subscription',
     success_url: `${frontendUrl}/subscription/success`,
     cancel_url: `${frontendUrl}/subscription/cancel`,
     metadata: {
       userId: user.id,
     },
   });
   ```

2. **Webhook Processing**:
   ```typescript
   // Handle Stripe webhook
   app.post('/api/webhooks/stripe', async (req, res) => {
     const event = stripe.webhooks.constructEvent(
       req.body,
       req.headers['stripe-signature'],
       webhookSecret
     );
     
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
   });
   ```

3. **Subscription Management**:
   ```typescript
   // Cancel subscription
   await stripe.subscriptions.update(subscriptionId, {
     cancel_at_period_end: true,
   });
   
   // Reactivate subscription
   await stripe.subscriptions.update(subscriptionId, {
     cancel_at_period_end: false,
   });
   ```

### Error Handling

- **Payment Failed**: 
  - Retry payment automatically (Stripe handles)
  - Notify user via email
  - Set subscription to `past_due` status
  - Grace period before cancellation

- **Card Declined**:
  - Return error to user immediately
  - Allow user to update payment method
  - Don't create subscription until payment succeeds

- **Webhook Failures**:
  - Log all webhook events
  - Implement idempotency checks
  - Retry failed webhook processing
  - Alert on repeated failures

## Feature Access Control

### Backend Middleware

```typescript
export const requireSubscription = (tier: SubscriptionTier) => {
  return async (req: Request, res: Response, next: NextFunction) => {
    const subscription = await getSubscription(req.user.id);
    
    if (!hasAccess(subscription.tier, tier)) {
      return res.status(403).json({
        error: 'Subscription required',
        requiredTier: tier,
        currentTier: subscription.tier,
      });
    }
    
    next();
  };
};

const hasAccess = (userTier: SubscriptionTier, requiredTier: SubscriptionTier): boolean => {
  const tierHierarchy = {
    FREE: 0,
    PRO: 1,
    ENTERPRISE: 2,
  };
  
  return tierHierarchy[userTier] >= tierHierarchy[requiredTier];
};
```

### Frontend Hook

```typescript
export const useSubscription = () => {
  const { user } = useAuth();
  const [subscription, setSubscription] = useState<Subscription | null>(null);
  
  useEffect(() => {
    if (user) {
      fetchSubscription(user.id).then(setSubscription);
    }
  }, [user]);
  
  const hasAccess = (requiredTier: SubscriptionTier): boolean => {
    if (!subscription) return false;
    return hasTierAccess(subscription.tier, requiredTier);
  };
  
  return { subscription, hasAccess };
};
```

## Usage Tracking

Track usage against tier limits:

```typescript
// Track API usage
await usageRepository.increment(userId, 'apiRequests', 1);

// Check limits
const usage = await usageRepository.getCurrentUsage(userId);
const limits = getTierLimits(subscription.tier);

if (usage.apiRequests >= limits.apiRequests) {
  throw new Error('API request limit exceeded');
}
```

## For AI Agents

When working with subscriptions:
- Always check subscription status before granting access to premium features
- Use the subscription middleware for protected routes
- Handle Stripe webhooks with idempotency checks
- Validate webhook signatures to prevent fraud
- Update subscription status based on webhook events
- Implement graceful degradation when subscription expires
- Track usage against tier limits
- Provide clear upgrade prompts when limits are reached
- Handle payment failures gracefully
- Never expose Stripe API keys in frontend code
- Use environment variables for Stripe configuration
- Implement proper error handling for all subscription operations

