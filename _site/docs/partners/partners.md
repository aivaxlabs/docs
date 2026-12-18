Source: https://docs.aivax.net/docs/partners/partners.html

# Partners

Inference providers interested in offering models through AIVAX should see [Providers](https://docs.aivax.net/docs/partners/providers.md).

## What is a partner?

AIVAX Partners are strategic partners, such as digital marketing agencies, technology consultancies, software resellers, and systems integrators, who register and manage AIVAX accounts for their clients. Partners can review performance, usage, billing, and engagement reports across managed accounts, receive dedicated technical and commercial support, and earn commissions on eligible paid client subscription invoices. Commissions do not change the client's pricing or invoice obligations.

A partner can create a new client account or invite an existing account to link. When a partner creates a new account, the link is active immediately, and AIVAX emails the client their login key along with the partner's identity, permitted actions, and account ownership information. When a partner invites an existing account, the link stays pending until the account owner accepts it in **Account information**; no partner access or integration key is active before approval. The client remains the sole owner of the account and retains normal access while the account is active. In **Account information**, the client can see the linked partner's name, logo, website, and a summary of the partner's permissions. To unlink an account, the client requests removal directly from the partner; unlinking revokes the partner integration key without deleting the account.

### Operational access

From the partner console, partners can review client account status, update display names, manage subscription plans, and view reports and invoices. A partner-initiated purchase of a paid plan or change to a paid plan may charge the client's saved payment method. Partners cannot suspend or reactivate client accounts.

Partners cannot delete the client's account, accept legal documents or change data-collection consent on the client's behalf, change the client's email or login key, manage the client's API keys, authorize OAuth apps, or retain ownership of the account.

### Integration access

Each managed client account has a dedicated partner integration API key for inference, generations, resources, and reporting. The key can access stored conversations through the API. The key cannot be used for account-level management, cannot be deleted by either the client or the partner, and can be rotated by the partner at any time. When you rotate the key, the previous key stops working and the console displays the new key once. Copy it before closing the dialog. Unlinking the client revokes this key.

## Pricing and limits

### Subscription commissions

When a client pays for a subscription or renewal, your commission rate applies to the amount paid before taxes, subject to the plan's limit below. AIVAX uses the rules in effect when it confirms payment, even if the invoice was issued earlier. Changes to these limits do not affect commissions already recorded.

| Client plan | Maximum eligible amount per invoice (USD) |
| --- | --- |
| Coder Lite | No limit |
| Coder Plus | No limit |
| Pro | $10 |
| Max | $40 |
| Ultimate | $100 |

For example, at a 50% commission rate, a $99 Max subscription earns you **$20** ($40 × 50%). If a discount brings the pre-tax amount down to $30, you earn **$15** ($30 × 50%).

In **Commissions received**, check **Eligible amount (USD)** to see the base for each commission. In the API, `commissionBaseUsd` gives you that amount and `invoiceSubtotalUsd` gives you the full pre-tax subtotal.

## How to become a partner

The AIVAX team enables partner status on an existing AIVAX account. The account keeps its normal plan, limits, and features while gaining partner privileges.

Agencies, consultancies, resellers, and integrators can apply through the [contact page](https://aivax.net/contact/) or by emailing [wm@aivax.net](mailto:wm@aivax.net). To help the team review your application, include your organization's name, website, logo, and expected client profile.
