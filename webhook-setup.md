# New Year's FOMO: Stripe Webhook Setup Guide

## Overview
When someone purchases through Stripe, a webhook will trigger the email sequence in your email platform.

## What You Need
1. Stripe account (already set up)
2. Email platform (ConvertKit, Mailchimp, or MailerLite)
3. Webhook endpoint URL from your email platform

---

## Option 1: ConvertKit (Recommended)

### Step 1: Get Your ConvertKit API Key
1. Log into ConvertKit: https://convertkit.com
2. Go to Settings → Advanced
3. Copy your API Key (starts with `ck_`)

### Step 2: Create the Automation
1. Go to Automations → Create Automation
2. Trigger: "Purchases a product"
3. Action: "Add to sequence" → Select/create "New Year's FOMO" sequence
4. Save the automation

### Step 3: Get the Webhook URL
1. In your automation, find the webhook trigger
2. Copy the webhook URL (looks like: `https://api.convertkit.com/v3/automations/hooks/...`)

### Step 4: Add to Stripe
1. Log into Stripe Dashboard: https://dashboard.stripe.com
2. Go to Developers → Webhooks
3. Click "Add endpoint"
4. Paste your ConvertKit webhook URL
5. Select events to listen for:
   - `checkout.session.completed`
   - `payment_intent.succeeded`
6. Save

### Step 5: Test
1. Use Stripe test mode
2. Create a test payment link
3. Complete a test purchase
4. Check ConvertKit for the new subscriber

---

## Option 2: Mailchimp

### Step 1: Get Your Mailchimp API Key
1. Log into Mailchimp: https://mailchimp.com
2. Go to Account → Extras → API Keys
3. Create new key if needed

### Step 2: Create the Customer Journey
1. Go to Automations → Customer Journeys
2. Create new journey
3. Trigger: "API & Integrations" → "Webhook"
4. Action: "Send email series"
5. Save and get the webhook URL

### Step 3: Add to Stripe
(Same as ConvertKit steps 4-5 above)

---

## Option 3: MailerLite

### Step 1: Get Your MailerLite API Key
1. Log into MailerLite: https://mailerlite.com
2. Go to Integrations → Developer API
3. Copy your API key

### Step 2: Create the Automation
1. Go to Automations → Create new
2. Trigger: "Webhook"
3. Action: "Add to group" + "Start email sequence"
4. Save and copy webhook URL

### Step 3: Add to Stripe
(Same as ConvertKit steps 4-5 above)

---

## Webhook Payload Structure

When Stripe sends the webhook, it includes:

```json
{
  "id": "evt_1234567890",
  "object": "event",
  "type": "checkout.session.completed",
  "data": {
    "object": {
      "id": "cs_1234567890",
      "customer_email": "buyer@example.com",
      "customer_details": {
        "email": "buyer@example.com",
        "name": "Buyer Name"
      },
      "amount_total": 999,
      "currency": "cad",
      "payment_status": "paid"
    }
  }
}
```

## Testing the Webhook

### Using Stripe CLI (Command Line)
```bash
# Install Stripe CLI
# https://stripe.com/docs/stripe-cli

# Login
stripe login

# Forward webhooks to local endpoint for testing
stripe listen --forward-to localhost:3000/webhook

# Trigger test event
stripe trigger checkout.session.completed
```

### Using Stripe Dashboard
1. Go to Developers → Webhooks → Your endpoint
2. Click "Send test event"
3. Select `checkout.session.completed`
4. Check your email platform for the test subscriber

## Troubleshooting

### Common Issues

**Webhook not firing:**
- Check that the webhook URL is correct
- Verify the event types are selected
- Check Stripe webhook logs for errors

**Email not sending:**
- Verify the automation is active/published
- Check if the subscriber was added to the correct list/sequence
- Look for spam/filter issues

**Wrong timing:**
- Check automation settings for delay configuration
- Verify timezone settings (should be MST)

## Security Notes

1. **Webhook signing secret:** Stripe signs webhooks for verification
2. **Store secret securely:** Use environment variables, not hardcoded
3. **Verify signatures:** Always verify webhook signatures in production
4. **HTTPS only:** Never use HTTP webhook URLs in production

## Alternative: Zapier Integration

If direct webhook setup is too technical:

1. Create Zapier account: https://zapier.com
2. New Zap: Stripe → Your Email Platform
3. Trigger: "New Charge" or "New Payment"
4. Action: "Add Subscriber to Sequence"
5. Test and activate

**Pros:** Easier setup, no coding
**Cons:** Paid plan required, extra latency

## Current Stripe Details

- **Account:** Noella Chase Designz
- **Product:** New Year's FOMO: The Unresolution
- **Price:** $9.99 CAD
- **Payment Link:** https://buy.stripe.com/8x23cwgyl3NlfmcgApfQI03

## Next Steps

1. Choose your email platform (ConvertKit recommended)
2. Set up the account and create the sequence
3. Get the webhook URL
4. Add webhook to Stripe
5. Test with a purchase
6. Go live

Need help with any specific platform? Let me know which one you choose and I can provide more detailed steps.
