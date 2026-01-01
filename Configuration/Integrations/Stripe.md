# Stripe Integration

The ESN Membership Manager uses **Stripe** to process payments for ESNcards. This guide explains how to connect your Stripe account and configure the payment products.

## Prerequisites

*   A verified [Stripe Account](https://dashboard.stripe.com/register).
*   Access to the **Developers** section in the Stripe Dashboard.

## 1. API Keys

1.  Log in to your [Stripe Dashboard](https://dashboard.stripe.com/).
2.  Navigate to **Developers** > **API keys**.
3.  Reveal your **Secret key** (starts with `sk_live_...` or `sk_test_...`).
4.  Copy this key to the module configuration:
    *   **Field**: `Stripe Secret Key`

> [!WARNING]
> Never share your Secret Key. Ensure you are using Test keys for development and Live keys for production.

## 2. Webhook Setup

The module uses webhooks to confirm successful payments.

1.  Navigate to **Developers** > **Webhooks**.
2.  Click **Add endpoint**.
3.  **Endpoint URL**: `https://your-domain.com/stripe/webhook`
    *   *Note*: Replace `your-domain.com` with your actual site domain.
4.  **Events to send**: Select `checkout.session.completed`.
5.  Click **Add endpoint**.
6.  Reveal the **Signing secret** (starts with `whsec_...`).
7.  Copy this secret to the module configuration:
    *   **Field**: `Stripe Webhook Secret`

## 3. Product Configuration

You need to create two specific products in Stripe to handle the membership fee and the processing fee separately.

### Product 1: The ESNcard
1.  Go to **Products** > **Add Product**.
2.  **Name**: "ESNcard" (or similar).
3.  **Pricing Model**: Standard pricing.
4.  **Price**: Enter the cost of the card (e.g., €15.00).
5.  Save the product.
6.  Copy the **Price ID** (starts with `price_...`).
    *   **Field**: `Stripe Price ID for ESNcard`

### Product 2: Processing Fee
To cover module generated expenses, you can add a small processing fee.

1.  Go to **Products** > **Add Product**.
2.  **Name**: "Processing Fee".
3.  **Pricing Model**: Standard pricing.
4.  **Price**: Enter the fee amount (e.g., €0.50).
5.  Save the product.
6.  Copy the **Price ID** (starts with `price_...`).
    *   **Field**: `Stripe Price ID for Processing Fee`

---

Once these three sections are configured, the **Payment** step in the application form will automatically generate a Stripe Checkout session including both line items.
